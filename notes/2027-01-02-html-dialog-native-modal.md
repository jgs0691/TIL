# HTML dialog와 네이티브 모달: div 오버레이와 뭐가 다른가

모달을 만들 때 흔히 쓰는 방식은 `position: fixed`인 `div`를 화면에 덮고 `z-index`를 아무리 높게 잡아도 그보다 더 높은 헤더가 위로 올라오는 걸 `9999`로 누르는 식이다. 브라우저에는 이걸 대신 해 주는 `<dialog>` 요소가 있고, `showModal()`로 열면 문서의 나머지 부분이 자동으로 비활성화(inert)되면서 최상단 레이어(top layer)에 올라간다. 직접 만들던 배경 차단, 포커스 가둠, Esc 닫기를 브라우저가 처리한다는 차이가 크다.

## showModal(), show(), open 속성

`<dialog>`를 여는 방법은 세 가지인데 동작이 다르다.

| 여는 방법 | 모달 여부 | top layer | 배경 inert | Esc 닫기 | ::backdrop |
| --- | --- | --- | --- | --- | --- |
| `dialog.showModal()` | 모달 | 올라감 | 문서 전체 | 됨 | 표시 |
| `dialog.show()` | 비모달 | 안 올라감 | 안 됨 | 기본은 안 됨 | 없음 |
| `<dialog open>` 속성 | 비모달 | 안 올라감 | 안 됨 | 기본은 안 됨 | 없음 |

- `open`은 `display: none`이던 `<dialog>`를 그냥 보여 주는 상태 표시다. HTML만으로 처음부터 열려 있는 비모달 다이얼로그를 만들 때 쓴다. MDN은 `open`을 직접 토글하기보다 `show()` / `showModal()`을 쓰라고 권한다.
- 이미 열려 있는 상태에서 잘못된 메서드를 부르면 `InvalidStateError` DOMException이 난다. `show()`로 열린 다이얼로그에 `showModal()`을 부르거나, `showModal()`로 열린 다이얼로그에 `show()`를 부르는 경우다.
- 모달로 열면 문서의 나머지 요소는 `inert` 속성을 지정한 것처럼 클릭, 포커스, 텍스트 선택, 브라우저 페이지 내 검색, 보조기술 접근성 트리에서 빠진다. 단, iframe 안의 `<dialog>`라면 그 문서만 막히고 페이지의 나머지 부분은 계속 조작할 수 있다.
- `showModal()`로 연 모달은 조상에 `inert`가 걸려 있어도 그걸 상속하지 않는다. 모달 자체는 자식 요소에서 빠져나오는 유일한 예외다.

## top layer와 ::backdrop

`z-index` 싸움에서 해방되는 이유가 top layer다. top layer는 뷰포트 전체를 덮는, 문서의 모든 레이어 위에 있는 브라우저 내부 레이어이고 코드에서 직접 조작할 수는 없다. 요소를 top layer에 올리는 방법은 정해져 있다.

- `Element.requestFullscreen()`으로 전체 화면이 된 요소
- `showModal()`로 모달 표시한 `<dialog>`
- `showPopover()`로 표시한 popover
- 커스터마이즈 가능한 `<select>`의 드롭다운 (열렸을 때)

top layer에 올라간 요소는 부모의 `overflow: hidden`이나 `transform`이 만든 쌓임 맥락에도 잘리지 않고, 자체적으로 새 쌓임 맥락을 만든다. 문서 순서와 상관없이 나중에 올라간 요소가 위에 쌓이는 LIFO 스택이다. 모달을 두 겹으로 열면 나중에 연 쪽이 위에 있다.

`::backdrop`은 top layer에 있는 요소 바로 아래에 그려지는 뷰포트 크기의 가상 요소다. `div` 오버레이 시절의 반투명 배경 `div`가 여기 해당한다. `dialog::backdrop`으로 접근하고, 배경색이나 블러를 줄 수 있다. 다른 요소에서 스타일을 상속하지도, 상속받지도 않는다. top layer 요소가 여러 개면 각각 자기 `::backdrop`을 가진다. `show()`나 `open`으로 연 다이얼로그에는 `::backdrop`이 생기지 않는다.

```css
dialog::backdrop {
  background: rgb(0 0 0 / 40%);
  backdrop-filter: blur(2px);
}
```

`<dialog>`는 닫혀 있을 때 `display: none`, 열려 있을 때 `display: block`이다. 그래서 열고 닫는 애니메이션을 CSS transition으로 걸려면 `display`와 `overlay`를 `transition-behavior: allow-discrete`로 전환 목록에 넣고 `@starting-style`로 시작값을 지정해야 한다. 상태에 따른 선택자는 `dialog[open]`, `:open`, `:modal`을 쓴다.

## form method="dialog"와 returnValue

다이얼로그 안의 폼에 `method="dialog"`를 걸면 제출할 때 페이지를 이동시키지 않고 다이얼로그를 닫는다. 이때 폼 컨트롤의 상태는 저장되지만 서버로 전송되지는 않고, 눌린 버튼의 `value`가 `dialog.returnValue`에 들어간다.

```html
<dialog id="confirm" aria-labelledby="confirm-title">
  <form method="dialog">
    <h2 id="confirm-title">정말 삭제할까요?</h2>
    <p>되돌릴 수 없습니다.</p>
    <button value="cancel" autofocus>취소</button>
    <button value="delete">삭제</button>
  </form>
</dialog>
```

`value`가 없는 버튼을 누르면 빈 문자열이 된다. Esc로 닫은 경우에는 `returnValue`가 자동으로 바뀌지 않아서 지난번 값이 남아 있을 수 있다. 열기 전에 `dialog.returnValue = ""`로 초기화하는 게 안전하다. `close()`나 `requestClose()`에 문자열을 넘기면 그 값이 `returnValue`가 된다.

폼 안에 `required` 입력이 있으면 검증을 통과해야 폼 제출이 되므로 다이얼로그가 닫히지 않는다. 닫기 버튼만 검증 없이 동작시키려면 그 버튼에 `formnovalidate`를 붙이거나 버튼 핸들러에서 `dialog.close()`를 직접 부른다.

## close, cancel, closedby

닫힘과 관련된 이벤트와 속성을 섞으면 헷갈리기 쉽다.

- `close` 이벤트는 다이얼로그가 실제로 닫힌 뒤에 발생한다. 취소할 수 없고 버블링하지 않는다. `close()`, `requestClose()`, `method="dialog"` 제출, Esc 모두에서 발생한다.
- `cancel` 이벤트는 닫기 요청이 들어왔을 때, 즉 Esc, 모바일 뒤로 가기, `requestClose()` 호출에서 발생한다. `event.preventDefault()`로 닫기를 막을 수 있고, 막지 않으면 이어서 `close`가 발생한다. `close()`나 `method="dialog"`로 직접 닫을 때는 `cancel`이 발생하지 않는다.
- `cancel`이 항상 취소 가능한 건 아니다. MDN 기준으로 `requestClose()`가 발생시킨 `cancel`은 취소 가능하지만, Esc 같은 플랫폼 닫기 요청은 사용자 활성화(user activation)가 허용할 때만 취소 가능하다. 취소된 뒤 사용자 입력 없이 다시 닫기 요청이 오면 취소 불가능한 `cancel`이 먼저 발생하고 닫힐 수 있다. 저장 안 된 변경을 지키는 용도로 Esc를 계속 막아 두는 설계는 믿기 어렵다는 뜻이다.
- `requestClose()`는 `cancel` → (막지 않으면) `close` 순서로 이벤트를 발생시키는 메서드다. `close()`와 달리 취소가 가능하다. MDN 기준 Baseline 2025, 즉 최신 브라우저에서는 2025년 5월부터 지원된다.

`dialog`는 `showModal()`로 열면 기본적으로 Esc로 닫히지만 **바깥(백드롭) 클릭으로는 닫히지 않는다**. 백드롭 클릭으로 닫기(light dismiss)는 `closedby` 속성으로 지정한다.

| closedby 값 | 열기 버튼/`close()` | Esc 등 플랫폼 닫기 요청 | 바깥 클릭 |
| --- | --- | --- | --- |
| `none` | 됨 | 안 됨 | 안 됨 |
| `closerequest` | 됨 | 됨 | 안 됨 |
| `any` | 됨 | 됨 | 됨 |

`closedby` 속성이 없거나 잘못된 값이면, `showModal()`로 연 다이얼로그는 `closerequest`처럼, 그 외에는 `none`처럼 동작한다. 이 속성은 비교적 최근에 들어왔다. MDN 브라우저 호환성 데이터 기준으로 Chrome 134, Firefox 141, Safari 27.3부터 지원이고, 그 전 브라우저에는 `closedby="any"`를 무시한다. 같은 데이터에 Chrome 154 이전과 Firefox에는 `closedby="any"` 상태에서 백드롭을 터치했을 때 이벤트가 뒤쪽 요소로 전달되는 버그가 남아 있다고 적혀 있다. 구형 브라우저까지 맞춰야 하면 바깥 클릭 처리를 직접 하는 편이 낫다.

```js
const dialog = document.querySelector("#confirm");

// Esc로 닫을 때 결과를 비워 두면 returnValue ""가 취소로 읽힌다.
dialog.addEventListener("cancel", (event) => {
  if (event.cancelable) {
    dialog.returnValue = "cancel";
  }
});

dialog.addEventListener("close", () => {
  if (dialog.returnValue === "delete") {
    // 여기서 실제 삭제 요청을 보낸다.
  }
});
```

## 접근성과 div 모달 비교

`<dialog>`는 암묵적으로 `role="dialog"`를 가진다. `showModal()`로 열면 `aria-modal="true"`로 노출되고, `show()`나 `open`으로 열면 `aria-modal="false"`로 노출된다. `role="dialog"`와 `aria-modal`을 직접 붙이고 `inert`를 수동으로 계산하던 코드가 필요 없어진다.

- 열 때 포커스는 `autofocus`가 붙은 요소로 간다. 없으면 포커스받을 수 있는 첫 자식, 그것도 없으면 다이얼로그에 간다. 그래서 열자마자 누를 버튼이나 가장 먼저 상호작용할 입력에 `autofocus`를 다는 게 좋다.
- `<dialog>` 자체에 `tabindex`를 붙이지 말라고 MDN은 경고한다. 다이얼로그는 상호작용 대상이 아니라서 포커스를 받지 않는다.
- 닫을 때 포커스는 열기 직전에 포커스가 있던 요소로 돌아간다. HTML 표준의 닫기 알고리즘이 이전에 포커스된 요소(previously focused element)를 기억해 두고 `close()` 시점에 되돌린다. `div` 모달에서는 이 복귀를 직접 저장하고 `focus()`로 불러야 한다.
- 열려 있을 때 포커스는 다이얼로그 내용과 브라우저 크롬(주소창 등) 안에 머문다. W3C의 WCAG 기법 H102도 이 포커스 가둠을 브라우저가 처리하는 장점으로 꼽는다.
- 키보드 없는 기기를 위해 닫을 버튼을 명시적으로 두는 게 안전하다. Esc만 믿고 닫기 경로를 만들면 터치 기기에서 빠져나갈 길이 없다. 여러 모달이 겹쳐 있을 때 Esc는 가장 마지막에 열린 모달 하나만 닫는다.
- `<dialog>`가 항상 답은 아니다. 폼 없이 화면 구석에 띄우는 비모달 패널, 셀렉트 메뉴 같은 건 popover가 더 맞다. `<dialog popover>`처럼 두 속성을 같이 쓰면 popover 문법(`popovertarget` 등)으로 비모달 다이얼로그를 열 수 있다.

| 항목 | div 오버레이 | `<dialog>` + `showModal()` |
| --- | --- | --- |
| 배경 차단 | 오버레이 `div`로 클릭을 막고 `inert`를 직접 관리 | 문서 나머지 자동 inert |
| 층위 | `z-index`와 쌓임 맥락 싸움 | top layer라 `z-index` 무관 |
| 배경 스타일 | 별도 `div` | `::backdrop` |
| Esc 닫기 | 키 핸들러 직접 작성 | 기본 제공 |
| 포커스 가둠·복귀 | 직접 계산 | 브라우저가 처리 |
| 접근성 | `role="dialog"`, `aria-modal` 수동 | 암묵적 role, `aria-modal` 자동 노출 |
| 바깥 클릭 닫기 | 직접 구현 | 기본 아님 (`closedby="any"`, 최신 브라우저) |

## 최소 예시

```html
<button id="open">삭제</button>

<dialog id="confirm">
  <form method="dialog">
    <h2>정말 삭제할까요?</h2>
    <button value="cancel" autofocus>취소</button>
    <button value="delete">삭제</button>
  </form>
</dialog>
```

```js
const dialog = document.querySelector("#confirm");
const openBtn = document.querySelector("#open");

openBtn.addEventListener("click", () => {
  // 지난번 returnValue가 남아 있으면 이번 결과와 섞인다.
  dialog.returnValue = "";
  dialog.showModal();
});

dialog.addEventListener("close", () => {
  // form으로 닫으면 누른 버튼의 value가, Esc로 닫으면 초기화한 빈 문자열이 들어온다.
  if (dialog.returnValue === "delete") {
    deleteSelected();
  }
});

function deleteSelected() {
  // 실제 삭제 처리
}
```

## 참고

- MDN, `<dialog>`: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog
- MDN, HTMLDialogElement: https://developer.mozilla.org/en-US/docs/Web/API/HTMLDialogElement
- MDN, HTMLDialogElement: showModal() method: https://developer.mozilla.org/en-US/docs/Web/API/HTMLDialogElement/showModal
- MDN, HTMLDialogElement: show() method: https://developer.mozilla.org/en-US/docs/Web/API/HTMLDialogElement/show
- MDN, HTMLDialogElement: close() method: https://developer.mozilla.org/en-US/docs/Web/API/HTMLDialogElement/close
- MDN, HTMLDialogElement: requestClose() method: https://developer.mozilla.org/en-US/docs/Web/API/HTMLDialogElement/requestClose
- MDN, HTMLDialogElement: returnValue property: https://developer.mozilla.org/en-US/docs/Web/API/HTMLDialogElement/returnValue
- MDN, HTMLDialogElement: cancel event: https://developer.mozilla.org/en-US/docs/Web/API/HTMLDialogElement/cancel_event
- MDN, HTMLDialogElement: close event: https://developer.mozilla.org/en-US/docs/Web/API/HTMLDialogElement/close_event
- MDN, ::backdrop CSS pseudo-element: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::backdrop
- MDN, Top layer: https://developer.mozilla.org/en-US/docs/Glossary/Top_layer
- MDN, inert HTML global attribute: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/inert
- WHATWG HTML Living Standard, 4.11.4 The dialog element: https://html.spec.whatwg.org/multipage/interactive-elements.html#the-dialog-element
- WHATWG HTML Living Standard, 4.11.5 Dialog light dismiss: https://html.spec.whatwg.org/multipage/interactive-elements.html#dialog-light-dismiss
- W3C WAI WCAG 2.1 Technique H102, Creating modal dialogs with the HTML dialog element: https://www.w3.org/WAI/WCAG21/Techniques/html/H102
- MDN browser-compat-data, html/elements/dialog: https://github.com/mdn/browser-compat-data/blob/main/html/elements/dialog.json
