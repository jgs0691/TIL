# Cloudflare Workers에서 gRPC 직접 서빙

2026-12-23 Cloudflare changelog. Workers의 `fetch()` 핸들러에서 바로 gRPC 메서드를 구현하거나, Worker에서 gRPC 서비스를 호출할 수 있게 됐다. 클라이언트와 서버는 계속 native gRPC(HTTP/2)를 쓴다. 컨테이너 이미지도, TCP 리스너도, Spectrum 설정도 필요 없다.

## 왜 gRPC-Web을 거치나

native gRPC는 호출의 최종 상태를 HTTP/2 trailer로 보낸다. Workers의 Fetch API는 trailer를 노출하지 않는다. 그래서 Cloudflare가 중간에서 native gRPC와 gRPC-Web을 서로 바꿔 준다. gRPC-Web은 trailer를 응답 body에 담는 방식이라 Fetch API로 다룰 수 있다.

- Worker가 서버일 때: `fetch()`에 들어오는 건 gRPC-Web 요청이다. 응답은 Cloudflare가 상태와 trailer를 포함한 native gRPC로 바꿔 돌려준다. 인바운드 변환에는 compatibility flag가 필요 없다.
- Worker가 클라이언트일 때: gRPC-Web 요청에 `cf.grpcWeb: "convert"`를 붙이면 Cloudflare가 native gRPC로 바꿔 업스트림에 보내고, 응답은 다시 gRPC-Web으로 돌려준다.

어느 쪽이든 Cloudflare가 바꾸는 건 프로토콜이지 메시지 인코딩이 아니다. protobuf 직렬화는 Connect-ES 같은 라이브러리가 맡는다.

## 스트리밍 지원 범위

| 연결 / 전송 | Unary | Server streaming | Client streaming | Bidirectional |
| --- | --- | --- | --- | --- |
| native gRPC 클라이언트 → Worker | O | O | O | full duplex |
| Worker → native gRPC 서버 (outbound 변환) | O | O | O | full duplex |
| gRPC-Web / Connect를 HTTP로 직접 → Worker | O | O | O | half duplex만 |
| `@connectrpc/connect-web`의 `createGrpcWebTransport()` | O | O | X | X |

full duplex는 클라이언트가 요청을 다 보내기 전에 응답을 받을 수 있다는 뜻이고, half duplex는 요청 전송이 끝나야 응답이 시작된다. HTTP/2를 쓴다고 해서 직접 gRPC-Web/Connect 호출이 full duplex가 되는 건 아니다.

클라이언트 스트리밍이나 양방향 스트리밍에는 요청 body를 스트리밍할 수 있는 transport가 필요하다. Worker 클라이언트 예제가 브라우저용 gRPC-Web transport 대신 `createFetchClient()`를 쓰는 이유다. 브라우저용 transport는 Worker 안에서 돌려도 요청 body를 스트리밍하지 못한다.

## 서버 핸들러 모양

```js
import { createConnectRouter } from "@connectrpc/connect";
import { createFetchHandler } from "@connectrpc/connect/protocol";
import { Greeter } from "./gen/hello_pb.js";

// Cloudflare가 native gRPC를 gRPC-Web으로 바꿔 넘겨준다.
const router = createConnectRouter({
  grpcWeb: true,
  grpc: false,
  connect: false,
});

router.service(Greeter, {
  sayHello({ name }) {
    return { message: `Hello, ${name}!` };
  },
  async *chat(requests) {
    for await (const { name } of requests) {
      yield { message: `Hello, ${name}!` };
    }
  },
});

const handlers = new Map(
  router.handlers.map((handler) => [
    handler.requestPath,
    createFetchHandler(handler),
  ]),
);

export default {
  async fetch(request) {
    const handler = handlers.get(new URL(request.url).pathname);
    if (!handler) {
      return new Response("Not found", { status: 404 });
    }
    return handler(request);
  },
};
```

`Chat`은 이름이 하나 들어올 때마다 바로 응답을 yield한다. 클라이언트가 전부 보내기를 기다리지 않는다.

## 실제로 걸리는 것들

- zone에서 gRPC를 켜고 TLS 443을 써야 native gRPC 요청을 받는다. 꺼져 있으면 Worker까지 오지도 못하고 403이 떨어진다.
- Cloudflare Access는 프록시되는 gRPC 트래픽을 보호하지 않는다. 민감한 데이터를 다루면 서비스 안에서 인증해야 한다.
- 핸들러가 돌려주는 스트리밍 `Response`를 그대로 반환한다. `arrayBuffer()`로 버퍼링해서 `Content-Length`가 고정된 새 응답을 만들면 native 클라이언트가 `invalid envelope flags 128`을 내고 실패한다.
- native gRPC 클라이언트에서는 메시지 압축을 끈다. 응답의 gRPC-Web trailer 프레임도 압축하지 않은 채로 둬야 Cloudflare가 HTTP/2 trailer로 바꿔 최종 상태를 보존한다.
- 로컬 개발 서버는 `fetch()` 핸들러를 돌리지만 Cloudflare의 native gRPC 변환은 하지 않는다. 로컬에서는 gRPC-Web으로 테스트하고 native gRPC는 배포 후에 확인한다.
- 호출 대상이 Cloudflare가 프록시하는 서비스라면 그 zone에도 gRPC가 켜져 있어야 한다. 아니면 403. Cloudflare를 거치지 않는 서비스는 상관없다.
- 유효한 메서드인데 업스트림이 404를 준다면 Content-Type을 본다. Cloudflare는 `application/grpc-web+proto`를 `application/grpc+proto`로 바꿔 보낸다. 서버가 `application/grpc`만 받으면 `fetch()` 전에 Content-Type을 `application/grpc-web`으로 맞춘다.

## 남는 것

- gRPC-Web이 나온 이유는 브라우저가 HTTP/2 trailer를 읽지 못해서다. Workers의 Fetch API도 같은 제약이 있어서 변환 계층을 하나 끼웠다. edge runtime에서 프로토콜을 지원할 때 자주 보는 패턴이다.
- 기존 gRPC 백엔드가 있으면 인증만 얹거나 라우팅만 떼어내는 식으로 메서드 하나씩 Workers로 옮길 수 있다. 모바일 백엔드는 Swift/Kotlin의 native gRPC 클라이언트를 그대로 두고 Worker에서 TypeScript로 구현하면 된다.

## 참고

- Cloudflare changelog, 2026-12-23: https://developers.cloudflare.com/changelog/post/2026-12-23-grpc-on-workers/
- gRPC on Workers 문서: https://developers.cloudflare.com/workers/runtime-apis/grpc/
- Workers protocols (Worker에서 서빙 vs Container에서 raw TCP 전달): https://developers.cloudflare.com/workers/reference/protocols/
- `cf.grpcWeb` 요청 속성: https://developers.cloudflare.com/workers/runtime-apis/request/#the-cfgrpcweb-property
