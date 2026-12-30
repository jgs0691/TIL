# 이벤트 위임: jQuery .on()에서 바닐라 JS까지

버튼이나 리스트 항목을 클릭하면 그 요소에서 시작한 이벤트가 부모, 그 부모를 타고 위로 올라간다(이벤트 버블링). 이 성질을 이용해 자식마다 리스너를 붙이지 않고 부모 하나에만 리스너를 달아 자식 클릭을 한 곳에서 처리하는 게 이벤트 위임이다. 목록이 100개든 1000개든 리스너는 1개다.

## 버블링, e.target과 e.currentTarget

```html
<ul id="list">
  <li>item 1</li>
</ul>
```

```js
const list = document.querySelector('#list');

// 리스너는 ul에 달았지만 클릭은 li에서 시작한다.
list.addEventListener('click', (e) => {
  console.log(e.target.tagName);        // LI (이벤트가 실제로 시작된 요소)
  console.log(e.currentTarget.tagName); // UL (리스너가 붙어 있는 요소)
});
```

- `e.target`은 이벤트가 실제로 발생한 가장 안쪽 요소다. 버블링 중에 바뀌지 않는다.
- `e.currentTarget`은 지금 실행 중인 핸들러가 붙어 있는 요소다. 핸들러 밖에서는 `null`이고, 같은 이벤트라도 어느 요소의 핸들러에서 보느냐에 따라 달라진다.
- 위임에서는 `e.target`으로 "무엇을 눌렀는지"를 보고, 기준 컨테이너는 `e.currentTarget`(또는 클로저의 변수)으로 잡는다.

## jQuery의 `$('#list').on('click', 'li', handler)`

`.on()`에 selector를 넘기면 delegated handler가 된다. 내부 동작은 대략 이렇다.

1. 리스너는 selector에 해당하는 li가 아니라 바인딩한 `#list` 한 곳에만 붙는다.
2. 클릭이 들어오면 jQuery는 `event.target`에서 시작해 바인딩한 요소까지 부모를 타고 올라가며, selector와 맞는 요소가 있으면 그 요소를 `this`로 핸들러를 호출한다.
3. 이 selector 검사는 이벤트가 날 때마다 일어나므로, 나중에 DOM에 추가된 li도 자동으로 걸린다.

selector를 빼면 direct handler가 되어 `#list` 자신을 포함해 올라오는 이벤트마다 바로 실행된다. 위임 핸들러는 1000행짜리 테이블이어도 리스너를 1000개 붙이지 않아 오버헤드가 낮고, 행을 추가·삭제할 때 리스너를 다시 붙이거나 떼지 않아도 된다. 다만 jQuery 문서에 적힌 대로 delegated handler는 SVG에서는 동작하지 않는다.

## 바닐라 JS에서는 `closest()`로 자식을 찾는다

```html
<ul id="list">
  <li><span>item 1</span><button>삭제</button></li>
</ul>
```

```js
const list = document.querySelector('#list');

list.addEventListener('click', (e) => {
  // li 안의 span이나 button을 눌러도 e.target은 그 자식이므로 li까지 끌어올린다.
  const li = e.target.closest('li');

  // li 바깥(ul 여백)을 눌렀거나, list가 다른 li 안에 중첩된 경우를 걸러낸다.
  if (!li || !list.contains(li)) return;

  li.remove();
});
```

`e.target.tagName === 'LI'`나 `e.target.parentElement`로 검사하면 `<li><span>삭제</span></li>`처럼 내부 자식을 눌렀을 때 깨진다. `closest()`는 자기 자신부터 시작해 조상 쪽으로 올라가며 selector에 맞는 첫 요소를 돌려주고 없으면 `null`을 돌려준다. `list.contains(li)`까지 보는 이유는 `closest('li')`가 `list` 바깥의 조상 li를 찾아올 수 있어서다.

삭제 버튼처럼 특정 자식에서만 동작해야 하면 두 번 끌어올린다.

```js
const btn = e.target.closest('button[data-action="delete"]');
if (!btn || !list.contains(btn)) return;
btn.closest('li').remove();
```

## 자주 겪는 실수

**`stopPropagation()` 남용.** `stopPropagation()`은 버블링을 끊어 위쪽 요소(문서 레벨의 드롭다운 닫기, 모달 바깥 클릭 감지, 클릭 로그 수집 등)의 리스너까지 못 돌게 만든다. `preventDefault()`와 이름이 비슷하지만 링크 이동·기본 동작을 막지도 않는다. 위임 핸들러 안에서 `e.target.closest(...)` 결과가 없으면 그냥 `return`하는 편이 낫고, stopPropagation은 정말 필요한 자리에서만 쓴다. 같은 요소에 붙은 다른 핸들러도 막아야 하면 `stopImmediatePropagation()`이 필요하다.

**버블링하지 않는 이벤트를 위임하려는 경우.** `focus`와 `blur`는 버블링이 없다. 대신 버블링하는 `focusin` / `focusout`을 쓴다. 폼 안의 input에 포커스가 들어오는 걸 폼 하나에 위임해 감시할 때 흔히 쓰는 교체다.

**컨테이너 자신의 클릭을 거르지 않는 경우.** `closest()`가 `null`을 돌려주거나 정작 리스트 바깥 요소가 잡히면 이상하게 동작한다. `if (!li) return`을 빼먹으면 여백 클릭 때 `TypeError`로 죽는다.

## 위임이 나은 때 vs 직접 붙이는 게 나은 때

| 상황 | 선택 |
| --- | --- |
| 반복되는 항목이 많은 목록·테이블·그리드 | 위임 |
| 항목이 나중에 추가·삭제되거나 다시 렌더링됨 | 위임 |
| 단일 버튼/폼처럼 요소가 하나고 고정 | 직접 |
| `focus`/`blur`, `mouseenter`처럼 버블링 안 되는 이벤트 | 직접 (또는 `focusin`/`focusout`) |
| 캡처 단계(`{ capture: true }`)에서 잡아야 함 | 직접 |

위임 리스너는 가능하면 items에 가까운 컨테이너에 단다. `document`에 걸면 모든 클릭이 핸들러 필터를 통과해야 하고, 상위의 다른 위임 핸들러와 서로 간섭하기 쉽다. 요소가 몇 개 안 되는 화면에서는 직접 붙여도 성능 차이가 없으니 코드가 단순한 쪽을 고르면 된다.

## 참고

- MDN, Event bubbling: https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Event_bubbling
- MDN, Event: target: https://developer.mozilla.org/en-US/docs/Web/API/Event/target
- MDN, Event: currentTarget: https://developer.mozilla.org/en-US/docs/Web/API/Event/currentTarget
- MDN, Element: closest(): https://developer.mozilla.org/en-US/docs/Web/API/Element/closest
- MDN, Element: focusin event: https://developer.mozilla.org/en-US/docs/Web/API/Element/focusin_event
- MDN, Event: stopPropagation(): https://developer.mozilla.org/en-US/docs/Web/API/Event/stopPropagation
- jQuery API, .on(): https://api.jquery.com/on/
