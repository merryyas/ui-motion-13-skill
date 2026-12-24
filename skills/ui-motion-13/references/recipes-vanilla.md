# 순수 HTML/CSS/JS 레시피 (13종)

외부 라이브러리 없이 동작합니다. 미리 정해진 움직임은 CSS 트랜지션으로, 중간에 끊기거나 제스처를 따라가는 움직임은 아래 스프링 루프로 처리합니다.

## 공통 유틸

```css
:root {
  --ease-out: cubic-bezier(0.23, 1, 0.32, 1);
  --ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);
}
```

```js
const reduceMotion = () => matchMedia("(prefers-reduced-motion: reduce)").matches;
const canHover = () => matchMedia("(hover: hover) and (pointer: fine)").matches;

// 물리 스프링: 목표(target)를 언제 바꿔도 현재 위치·속도에서 이어집니다.
class Spring {
  constructor(value, { stiffness = 260, damping = 26, mass = 1, onUpdate } = {}) {
    Object.assign(this, { value, target: value, velocity: 0, stiffness, damping, mass, onUpdate });
    this.raf = 0; this.last = 0;
  }
  set(target) { this.target = target; this.start(); }
  jump(value) { this.value = this.target = value; this.velocity = 0; this.onUpdate?.(value); }
  start() {
    if (this.raf) return;
    this.last = performance.now();
    const tick = (now) => {
      let dt = Math.min((now - this.last) / 1000, 1 / 30); this.last = now;
      // 작은 간격으로 나눠 적분 (프레임 흔들림에 안정적)
      while (dt > 0) {
        const h = Math.min(dt, 1 / 240); dt -= h;
        const a = (-this.stiffness * (this.value - this.target) - this.damping * this.velocity) / this.mass;
        this.velocity += a * h;
        this.value += this.velocity * h;
      }
      this.onUpdate?.(this.value);
      if (Math.abs(this.value - this.target) < 0.001 && Math.abs(this.velocity) < 0.001) {
        this.value = this.target; this.onUpdate?.(this.value); this.raf = 0; return;
      }
      this.raf = requestAnimationFrame(tick);
    };
    this.raf = requestAnimationFrame(tick);
  }
}

// FLIP: 바뀌기 전 위치를 기록하고, DOM을 바꾼 뒤, 차이만큼 되돌려 놓고 0으로 보냅니다.
function flip(elements, mutate, { duration = 280, easing = "cubic-bezier(0.23, 1, 0.32, 1)" } = {}) {
  const first = new Map(elements.map((el) => [el, el.getBoundingClientRect()]));
  mutate();
  if (reduceMotion()) return;
  for (const el of elements) {
    const a = first.get(el); const b = el.getBoundingClientRect();
    const dx = a.left - b.left, dy = a.top - b.top;
    if (!dx && !dy) continue;
    el.animate(
      [{ transform: `translate(${dx}px, ${dy}px)` }, { transform: "translate(0, 0)" }],
      { duration, easing }
    );
  }
}
```

---

## 01 버튼 눌림

```css
.btn { transition: transform 140ms var(--ease-out); }
.btn:active { transform: scale(0.94); }
@media (prefers-reduced-motion: reduce) { .btn:active { transform: none; } }
```

트랜지션은 중간에 떼도 현재 크기에서 되돌아가므로 keyframes보다 자연스럽습니다.

---

## 02 탭 밑줄

```html
<div class="tabs" role="tablist">
  <button role="tab" aria-selected="true">전체</button>
  <button role="tab">진행 중</button>
  <button role="tab">완료</button>
  <span class="tabs__indicator" aria-hidden="true"></span>
</div>
```

```css
.tabs { position: relative; display: flex; gap: 4px; }
.tabs__indicator {
  position: absolute; left: 0; bottom: 0; height: 2px; width: 0;
  background: currentColor; border-radius: 2px;
  transform-origin: left center;
  transition: transform 220ms var(--ease-out), width 220ms var(--ease-out);
}
@media (prefers-reduced-motion: reduce) { .tabs__indicator { transition: none; } }
```

```js
const tabs = document.querySelector(".tabs");
const indicator = tabs.querySelector(".tabs__indicator");
function moveIndicator(tab) {
  // 너비는 한 번만 지정하고, 위치·너비 차이는 transform으로 처리해도 되지만
  // 작은 밑줄 하나의 width 전환은 비용이 작아 그대로 써도 무방합니다.
  indicator.style.width = tab.offsetWidth + "px";
  indicator.style.transform = `translateX(${tab.offsetLeft}px)`;
}
tabs.addEventListener("click", (e) => {
  const tab = e.target.closest("[role=tab]");
  if (!tab) return;
  tabs.querySelectorAll("[role=tab]").forEach((t) => t.setAttribute("aria-selected", t === tab));
  moveIndicator(tab);
});
moveIndicator(tabs.querySelector("[aria-selected=true]"));
window.addEventListener("resize", () => moveIndicator(tabs.querySelector("[aria-selected=true]")));
```

---

## 03 숫자 카운트

```css
.roll { display: inline-flex; font-variant-numeric: tabular-nums; }
.roll__digit { display: inline-block; height: 1em; overflow: hidden; line-height: 1; }
.roll__strip { display: flex; flex-direction: column; transition: transform 360ms var(--ease-out); }
.roll__strip > span { height: 1em; }
@media (prefers-reduced-motion: reduce) { .roll__strip { transition: none; } }
```

```js
function renderRolling(el, value) {
  const text = Math.round(value).toLocaleString("ko-KR");
  el.setAttribute("aria-label", text);
  const chars = [...text];
  // 오른쪽 끝 기준 자리로 key를 잡아 기존 자리가 튀지 않게 합니다.
  const keys = chars.map((_, i) => chars.length - i);
  if (el.children.length !== chars.length || [...el.children].some((c, i) => c.dataset.key != keys[i])) {
    el.innerHTML = "";
    chars.forEach((ch, i) => {
      const cell = document.createElement("span");
      cell.dataset.key = keys[i];
      if (/\d/.test(ch)) {
        cell.className = "roll__digit";
        cell.innerHTML = '<span class="roll__strip">' + Array.from({ length: 10 }, (_, n) => `<span>${n}</span>`).join("") + "</span>";
      } else cell.textContent = ch;
      el.appendChild(cell);
    });
  }
  chars.forEach((ch, i) => {
    const strip = el.children[i].querySelector(".roll__strip");
    if (strip) strip.style.transform = `translateY(${-Number(ch)}em)`;
    else el.children[i].textContent = ch;
  });
}
```

---

## 04 카드 펼치기

FLIP으로 접힌 카드의 위치·크기에서 펼친 크기로 이어 줍니다. 크기 변화는 `transform: scale`로 흉내 내고, 글자가 늘어나 보이지 않게 내용은 투명도로 교차합니다.

```js
function toggleExpand(card, expanded) {
  const first = card.getBoundingClientRect();
  card.classList.toggle("is-expanded", expanded);
  card.setAttribute("aria-expanded", expanded);
  if (reduceMotion()) return;
  const last = card.getBoundingClientRect();
  const sx = first.width / last.width, sy = first.height / last.height;
  const dx = first.left - last.left, dy = first.top - last.top;
  card.style.transformOrigin = "top left";
  card.animate(
    [{ transform: `translate(${dx}px, ${dy}px) scale(${sx}, ${sy})` }, { transform: "none" }],
    { duration: 280, easing: "cubic-bezier(0.23, 1, 0.32, 1)" }
  );
  const detail = card.querySelector(".card__detail");
  detail?.animate([{ opacity: 0 }, { opacity: 1 }], { duration: expanded ? 220 : 120, delay: expanded ? 80 : 0 });
}
```

```css
.card__detail { display: none; }
.card.is-expanded .card__detail { display: block; }
```

접을 때는 위 코드를 `expanded = false`로 호출하면 됩니다. 모달 오버레이를 띄우지 않고 목록 흐름 안에서 펼칩니다.

---

## 05 자석 버튼

```js
const btn = document.querySelector(".magnetic");
if (canHover() && !reduceMotion()) {
  const sx = new Spring(0, { stiffness: 150, damping: 15, mass: 0.5, onUpdate: apply });
  const sy = new Spring(0, { stiffness: 150, damping: 15, mass: 0.5, onUpdate: apply });
  function apply() { btn.style.transform = `translate(${sx.value}px, ${sy.value}px)`; }
  const zone = btn.parentElement; // 버튼보다 조금 넓은 감지 영역
  zone.addEventListener("pointermove", (e) => {
    const r = btn.getBoundingClientRect();
    const dx = e.clientX - (r.left + r.width / 2 - sx.value);
    const dy = e.clientY - (r.top + r.height / 2 - sy.value);
    sx.set(Math.max(-12, Math.min(12, dx * 0.35)));
    sy.set(Math.max(-12, Math.min(12, dy * 0.35)));
  });
  zone.addEventListener("pointerleave", () => { sx.set(0); sy.set(0); });
}
```

---

## 06 마우스 조명

```css
.spotlight { position: relative; overflow: hidden; }
.spotlight::before {
  content: ""; position: absolute; inset: 0; pointer-events: none; opacity: 0;
  transition: opacity 200ms ease;
  background: radial-gradient(240px circle at var(--mx, 50%) var(--my, 50%), rgb(255 255 255 / 0.14), transparent 60%);
}
@media (hover: hover) and (pointer: fine) { .spotlight:hover::before { opacity: 1; } }
```

```js
document.querySelectorAll(".spotlight").forEach((card) => {
  card.addEventListener("pointermove", (e) => {
    const r = card.getBoundingClientRect();
    card.style.setProperty("--mx", e.clientX - r.left + "px");
    card.style.setProperty("--my", e.clientY - r.top + "px");
  });
});
```

---

## 07 아이콘 변신

```html
<button class="menu-btn" aria-expanded="false" aria-label="메뉴 열기">
  <span></span><span></span><span></span>
</button>
```

```css
.menu-btn { display: grid; gap: 4px; width: 40px; height: 40px; place-content: center; }
.menu-btn span { display: block; width: 20px; height: 2px; background: currentColor; border-radius: 2px;
  transition: transform 200ms var(--ease-in-out), opacity 160ms ease; }
.menu-btn[aria-expanded="true"] span:nth-child(1) { transform: translateY(6px) rotate(45deg); }
.menu-btn[aria-expanded="true"] span:nth-child(2) { opacity: 0; transform: scaleX(0.4); }
.menu-btn[aria-expanded="true"] span:nth-child(3) { transform: translateY(-6px) rotate(-45deg); }
@media (prefers-reduced-motion: reduce) { .menu-btn span { transition: none; } }
```

```js
document.querySelector(".menu-btn").addEventListener("click", (e) => {
  const b = e.currentTarget;
  const open = b.getAttribute("aria-expanded") !== "true";
  b.setAttribute("aria-expanded", open);
  b.setAttribute("aria-label", open ? "메뉴 닫기" : "메뉴 열기");
});
```

줄 간격 4px + 두께 2px이면 위·아래 줄이 6px씩 움직여 가운데에서 만납니다.

---

## 08 펼쳐지는 버튼

```html
<button class="expand-btn" aria-label="새 항목 추가">
  <span aria-hidden="true">+</span>
  <span class="expand-label"><span>새 항목 추가</span></span>
</button>
```

```css
.expand-btn { display: inline-flex; align-items: center; border-radius: 999px; padding: 10px 12px; }
.expand-label { display: grid; grid-template-columns: 0fr; opacity: 0;
  transition: grid-template-columns 220ms var(--ease-out), opacity 160ms ease; }
.expand-label > span { overflow: hidden; white-space: nowrap; }
.expand-btn:focus-visible .expand-label { grid-template-columns: 1fr; opacity: 1; }
.expand-btn:focus-visible .expand-label > span { padding-left: 8px; }
@media (hover: hover) and (pointer: fine) {
  .expand-btn:hover .expand-label { grid-template-columns: 1fr; opacity: 1; }
  .expand-btn:hover .expand-label > span { padding-left: 8px; }
}
/* 터치 기기: 첫 탭에 펼치고 두 번째 탭에 실행 */
.expand-btn.is-open .expand-label { grid-template-columns: 1fr; opacity: 1; }
.expand-btn.is-open .expand-label > span { padding-left: 8px; }
@media (prefers-reduced-motion: reduce) { .expand-label { transition: opacity 120ms ease; } }
```

```js
const eb = document.querySelector(".expand-btn");
eb.addEventListener("click", () => {
  if (!canHover() && !eb.classList.contains("is-open")) { eb.classList.add("is-open"); return; }
  // 실제 동작 실행
});
eb.addEventListener("blur", () => eb.classList.remove("is-open"));
```

---

## 09 넘김 방향

```css
.pager { position: relative; overflow: hidden; }
.pager__panel { width: 100%; }
```

```js
const pager = document.querySelector(".pager");
let current = 0;
function showStep(next) {
  if (next === current) return;
  const dir = next > current ? 1 : -1;
  const out = pager.querySelector(".pager__panel");
  const incoming = renderStep(next); // 새 패널 요소를 만들어 반환
  incoming.classList.add("pager__panel");
  pager.appendChild(incoming);
  current = next;
  if (reduceMotion()) {
    out?.remove();
    incoming.animate([{ opacity: 0 }, { opacity: 1 }], { duration: 150 });
    return;
  }
  const easing = "cubic-bezier(0.23, 1, 0.32, 1)";
  out?.animate(
    [{ transform: "translateX(0)", opacity: 1 }, { transform: `translateX(${-dir * 40}px)`, opacity: 0 }],
    { duration: 200, easing }
  ).finished.then(() => out.remove());
  incoming.animate(
    [{ transform: `translateX(${dir * 40}px)`, opacity: 0 }, { transform: "translateX(0)", opacity: 1 }],
    { duration: 240, easing }
  );
}
```

나가는 패널은 절대 위치로 겹쳐 두면 레이아웃이 흔들리지 않습니다(`.pager__panel.is-leaving { position: absolute; inset: 0; }`).

---

## 10 정렬 이동

```js
const list = document.querySelector(".sort-list");
function sortBy(compare) {
  const items = [...list.children];
  flip(items, () => {
    items.sort(compare).forEach((el) => list.appendChild(el));
  });
}
document.querySelector("[data-sort=name]").onclick = () =>
  sortBy((a, b) => a.dataset.name.localeCompare(b.dataset.name, "ko"));
document.querySelector("[data-sort=popular]").onclick = () =>
  sortBy((a, b) => Number(b.dataset.likes) - Number(a.dataset.likes));
```

FLIP의 되돌아가는 움직임은 `transform`이라 GPU에서 처리됩니다.

---

## 11 드래그 비켜주기

Pointer Events로 마우스·터치를 함께 처리합니다. 드래그 중 포인터 위치를 기준으로 들어갈 자리를 계산하고, 나머지 항목은 FLIP으로 비켜 줍니다.

```css
.drag-list li { touch-action: none; } /* 터치 스크롤 대신 드래그 */
.drag-list li.is-dragging { position: relative; z-index: 2; transition: none; }
```

```js
const dl = document.querySelector(".drag-list");
let drag = null;

const layoutTop = (el) => { const t = el.style.transform; el.style.transform = "none"; const v = el.getBoundingClientRect().top; el.style.transform = t; return v; };

dl.addEventListener("pointerdown", (e) => {
  const li = e.target.closest("li");
  if (!li) return;
  li.setPointerCapture(e.pointerId);
  drag = { li, grab: e.clientY - li.getBoundingClientRect().top, pointerId: e.pointerId };
  li.classList.add("is-dragging");
});

dl.addEventListener("pointermove", (e) => {
  if (!drag || e.pointerId !== drag.pointerId) return;
  const { li } = drag;
  // 레이아웃 위치 기준으로 계산해야 자리가 바뀐 뒤에도 손가락을 그대로 따라갑니다.
  const visualTop = e.clientY - drag.grab;
  li.style.transform = "translateY(" + (visualTop - layoutTop(li)) + "px)";
  const mid = visualTop + li.offsetHeight / 2;
  const others = [...dl.children].filter((el) => el !== li);
  // 이동 중인 이웃의 transform에 흔들리지 않도록 레이아웃 중앙과 비교
  const before = others.find((el) => mid < layoutTop(el) + el.offsetHeight / 2) ?? null;
  const currentNext = li.nextElementSibling;
  if ((before && currentNext !== before) || (!before && currentNext !== null)) {
    flip(others, () => dl.insertBefore(li, before), { duration: 220 });
    li.style.transform = "translateY(" + (visualTop - layoutTop(li)) + "px)";
  }
});

function endDrag() {
  if (!drag) return;
  const { li } = drag;
  li.classList.remove("is-dragging");
  if (reduceMotion()) li.style.transform = "";
  else li.animate([{ transform: li.style.transform || "none" }, { transform: "none" }],
    { duration: 200, easing: "cubic-bezier(0.23, 1, 0.32, 1)" }).finished.then(() => { li.style.transform = ""; });
  li.style.transform = reduceMotion() ? "" : li.style.transform;
  drag = null;
}
dl.addEventListener("pointerup", endDrag);
dl.addEventListener("pointercancel", endDrag);
```

키보드 사용자도 순서를 바꿀 수 있게 위/아래 이동 버튼이나 `Alt+↑/↓`를 함께 제공합니다.

---

## 12 중간에 되돌리기

```html
<button class="switch" role="switch" aria-checked="false"><span class="switch__thumb"></span></button>
```

```css
.switch { width: 56px; height: 32px; border-radius: 999px; padding: 3px; position: relative; background: #ccc; }
.switch__thumb { display: block; width: 26px; height: 26px; border-radius: 50%; background: #fff; }
```

```js
const sw = document.querySelector(".switch");
const thumb = sw.querySelector(".switch__thumb");
let on = false;
const s = new Spring(0, { stiffness: 260, damping: 26, onUpdate: (v) => { thumb.style.transform = `translateX(${v}px)`; } });
sw.addEventListener("click", () => {
  on = !on;
  sw.setAttribute("aria-checked", on);
  if (reduceMotion()) s.jump(on ? 24 : 0);
  else s.set(on ? 24 : 0); // 진행 중이어도 현재 위치·속도에서 새 목표로
});
```

`isAnimating` 플래그로 클릭을 무시하지 않습니다. CSS로만 하려면 `transition: transform`도 중간에 목표를 바꾸면 현재 위치에서 이어지지만, 속도까지 이어받지는 못합니다.

---

## 13 삭제 되돌리기

```html
<ul class="undo-list"></ul>
<div class="toast" role="status" hidden><span class="toast__text"></span><button class="toast__undo">되돌리기</button></div>
```

```css
.undo-list li { overflow: hidden; transition: height 220ms var(--ease-out), opacity 180ms ease, margin 220ms var(--ease-out); }
.toast { position: fixed; left: 50%; bottom: 24px; transform: translate(-50%, 16px); opacity: 0;
  transition: transform 300ms var(--ease-out), opacity 300ms ease; }
.toast.is-visible { transform: translate(-50%, 0); opacity: 1; }
@media (prefers-reduced-motion: reduce) {
  .toast { transform: translate(-50%, 0); transition: opacity 150ms ease; }
}
```

```js
const ul = document.querySelector(".undo-list");
const toast = document.querySelector(".toast");
let removed = null, timer = 0;

function collapse(li, done) {
  if (reduceMotion()) { li.remove(); done?.(); return; }
  li.style.height = li.offsetHeight + "px";
  requestAnimationFrame(() => { li.style.height = "0px"; li.style.opacity = "0"; });
  li.addEventListener("transitionend", () => { li.remove(); done?.(); }, { once: true });
}
function expand(li) {
  if (reduceMotion()) return;
  const h = li.scrollHeight;
  li.style.height = "0px"; li.style.opacity = "0";
  requestAnimationFrame(() => { li.style.height = h + "px"; li.style.opacity = "1"; });
  li.addEventListener("transitionend", () => { li.style.height = ""; }, { once: true });
}

ul.addEventListener("click", (e) => {
  const btn = e.target.closest("[data-remove]");
  if (!btn) return;
  const li = btn.closest("li");
  const items = [...ul.children];
  removed = { li, index: items.indexOf(li), next: li.nextElementSibling };
  const rest = items.filter((el) => el !== li);
  flip(rest, () => collapse(li), { duration: 220 });
  toast.querySelector(".toast__text").textContent = `'${li.dataset.name}' 삭제됨`;
  toast.hidden = false;
  requestAnimationFrame(() => toast.classList.add("is-visible"));
  clearTimeout(timer);
  timer = setTimeout(hideToast, 5000);
});

toast.querySelector(".toast__undo").addEventListener("click", () => {
  if (!removed) return;
  const { li, index } = removed;
  const rest = [...ul.children];
  flip(rest, () => {
    const ref = ul.children[index] ?? null; // 원래 인덱스의 제자리
    ul.insertBefore(li, ref);
    li.style.height = ""; li.style.opacity = "";
    expand(li);
  }, { duration: 220 });
  removed = null;
  hideToast();
});

function hideToast() {
  toast.classList.remove("is-visible");
  clearTimeout(timer);
  setTimeout(() => { toast.hidden = true; }, 300);
}
```
