# React + motion/react 레시피 (13종)

기준: React 18+, [`motion`](https://motion.dev) v12 이상 (`import { ... } from "motion/react"`). `framer-motion`을 쓰는 프로젝트는 import 경로만 `framer-motion`으로 바꿉니다.
Motion 14.2 미만이면 `x`/`y`/`scale` 단축 속성 대신 `transform` 문자열을 쓰는 편이 하드웨어 가속에 유리합니다.

공통 준비:

```bash
npm i motion
```

```css
:root {
  --ease-out: cubic-bezier(0.23, 1, 0.32, 1);
  --ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);
}
```

모든 레시피는 **기존 컴포넌트의 모양을 유지한 채** 감싸거나 속성만 더하는 방식입니다.

---

## 01 버튼 눌림

누르면 `scale(0.94)`, 떼면 빠른 스프링으로 복귀. 동작 줄이기에서는 크기 변화를 끕니다.

```jsx
import { motion, useReducedMotion } from "motion/react";

export function PressButton({ children, ...props }) {
  const reduce = useReducedMotion();
  return (
    <motion.button
      {...props}
      whileTap={reduce ? undefined : { scale: 0.94 }}
      transition={{ type: "spring", stiffness: 600, damping: 30, mass: 0.6 }}
    >
      {children}
    </motion.button>
  );
}
```

CSS만으로도 충분합니다(라이브러리 없이):

```css
.btn { transition: transform 140ms var(--ease-out); }
.btn:active { transform: scale(0.94); }
@media (prefers-reduced-motion: reduce) { .btn:active { transform: none; } }
```

---

## 02 탭 밑줄

선택된 탭 안에 `layoutId`가 같은 밑줄을 두면, 선택이 바뀔 때 밑줄이 새 위치·너비로 미끄러집니다.

```jsx
import { useState } from "react";
import { motion, useReducedMotion } from "motion/react";

const TABS = ["전체", "진행 중", "완료"];

export function SlidingTabs() {
  const [active, setActive] = useState(0);
  const reduce = useReducedMotion();
  return (
    <div role="tablist" style={{ display: "flex", gap: 4 }}>
      {TABS.map((label, i) => (
        <button
          key={label}
          role="tab"
          aria-selected={active === i}
          onClick={() => setActive(i)}
          style={{ position: "relative", padding: "8px 14px", background: "none", border: 0 }}
        >
          {label}
          {active === i && (
            <motion.span
              layoutId="tab-underline"
              transition={reduce ? { duration: 0 } : { type: "spring", stiffness: 500, damping: 40 }}
              style={{ position: "absolute", left: 8, right: 8, bottom: 0, height: 2, background: "currentColor", borderRadius: 2 }}
            />
          )}
        </button>
      ))}
    </div>
  );
}
```

pill 배경으로 바꾸려면 밑줄 `span`을 `inset: 0`인 배경 레이어로 바꾸고 글자보다 뒤에 둡니다(`z-index: -1`).

---

## 03 숫자 카운트

자리마다 0~9가 세로로 쌓인 띠를 굴립니다. 값이 커지면 위로, 작아지면 아래로 굴러 변화 방향이 보입니다.

```jsx
import { motion, useReducedMotion } from "motion/react";

function Digit({ d, reduce }) {
  return (
    <span style={{ display: "inline-block", height: "1em", overflow: "hidden", lineHeight: 1 }}>
      <motion.span
        style={{ display: "flex", flexDirection: "column" }}
        animate={{ y: `${-d}em` }}
        transition={reduce ? { duration: 0 } : { type: "spring", stiffness: 300, damping: 30 }}
      >
        {Array.from({ length: 10 }, (_, n) => (
          <span key={n} style={{ height: "1em" }}>{n}</span>
        ))}
      </motion.span>
    </span>
  );
}

export function RollingNumber({ value }) {
  const reduce = useReducedMotion();
  const text = Math.round(value).toLocaleString("ko-KR");
  return (
    <span aria-label={text} style={{ display: "inline-flex", fontVariantNumeric: "tabular-nums" }}>
      {text.split("").map((ch, i) =>
        /\d/.test(ch)
          ? <Digit key={text.length - i} d={Number(ch)} reduce={reduce} />
          : <span key={"sep" + (text.length - i)}>{ch}</span>
      )}
    </span>
  );
}
```

`key`를 오른쪽 끝 기준 자리수로 잡아야 자릿수가 늘어도 기존 자리가 튀지 않습니다. 가격이 아니라 단순 카운터라면 `animate(prev, next, { duration: 0.4, onUpdate })`로 숫자 값을 보간해도 됩니다.

---

## 04 카드 펼치기

카드를 누르면 모달이 아니라 **제자리에서** 커집니다. `layoutId`로 카드와 펼친 상태를 연결하면 위치·크기가 이어집니다.

```jsx
import { useState } from "react";
import { AnimatePresence, motion, useReducedMotion } from "motion/react";

export function ExpandableCard({ title, summary, children }) {
  const [open, setOpen] = useState(false);
  const reduce = useReducedMotion();
  const spring = reduce ? { duration: 0.15 } : { type: "spring", stiffness: 380, damping: 34 };
  return (
    <>
      {!open && (
        <motion.button layoutId="card-1" onClick={() => setOpen(true)} transition={spring}
          style={{ textAlign: "left", borderRadius: 16, padding: 16 }}>
          <motion.h3 layout="position">{title}</motion.h3>
          <motion.p layout="position">{summary}</motion.p>
        </motion.button>
      )}
      <AnimatePresence>
        {open && (
          <motion.div layoutId="card-1" transition={spring}
            style={{ borderRadius: 16, padding: 20 }}>
            <motion.h3 layout="position">{title}</motion.h3>
            <motion.p layout="position">{summary}</motion.p>
            <motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }} transition={{ duration: 0.2 }}>
              {children}
            </motion.div>
            <button onClick={() => setOpen(false)}>접기</button>
          </motion.div>
        )}
      </AnimatePresence>
    </>
  );
}
```

- 펼친 카드가 목록 흐름 안에 그대로 있어야 시선이 유지됩니다. 화면 중앙 오버레이로 띄우지 않습니다.
- `layout` 애니메이션은 자식을 늘려 보이게 할 수 있으니 글자에는 `layout="position"`을 줍니다.

---

## 05 자석 버튼

포인터가 버튼 근처에 오면 그쪽으로 살짝 끌려오고, 벗어나면 스프링으로 돌아옵니다. 마우스(`hover: hover` + `pointer: fine`)에서만, 동작 줄이기에서는 끕니다.

```jsx
import { useRef } from "react";
import { motion, useMotionValue, useSpring, useReducedMotion } from "motion/react";

export function MagneticButton({ children, strength = 0.35, ...props }) {
  const ref = useRef(null);
  const reduce = useReducedMotion();
  const x = useSpring(useMotionValue(0), { stiffness: 150, damping: 15, mass: 0.5 });
  const y = useSpring(useMotionValue(0), { stiffness: 150, damping: 15, mass: 0.5 });

  const enabled = () =>
    !reduce && typeof window !== "undefined" &&
    window.matchMedia("(hover: hover) and (pointer: fine)").matches;

  function onMove(e) {
    if (!enabled() || !ref.current) return;
    const r = ref.current.getBoundingClientRect();
    x.set((e.clientX - (r.left + r.width / 2)) * strength);
    y.set((e.clientY - (r.top + r.height / 2)) * strength);
  }
  function reset() { x.set(0); y.set(0); }

  return (
    <motion.button ref={ref} {...props} style={{ x, y }} onPointerMove={onMove} onPointerLeave={reset} onBlur={reset}>
      {children}
    </motion.button>
  );
}
```

이동량은 최대 8~12px 정도로 작게 유지합니다. 감지 범위를 넓히려면 버튼 바깥에 투명 패딩 래퍼를 두고 그 래퍼에서 `onPointerMove`를 받습니다.

---

## 06 마우스 조명

포인터 위치를 CSS 변수로 카드 **자신**에 기록하고 radial-gradient로 비춥니다.

```jsx
export function SpotlightCard({ children, ...props }) {
  function onMove(e) {
    const el = e.currentTarget;
    const r = el.getBoundingClientRect();
    el.style.setProperty("--mx", `${e.clientX - r.left}px`);
    el.style.setProperty("--my", `${e.clientY - r.top}px`);
  }
  return (
    <div {...props} className={"spotlight " + (props.className ?? "")} onPointerMove={onMove}>
      {children}
    </div>
  );
}
```

```css
.spotlight { position: relative; overflow: hidden; }
.spotlight::before {
  content: "";
  position: absolute; inset: 0;
  pointer-events: none;
  opacity: 0;
  transition: opacity 200ms ease;
  background: radial-gradient(240px circle at var(--mx, 50%) var(--my, 50%),
    rgb(255 255 255 / 0.14), transparent 60%);
}
@media (hover: hover) and (pointer: fine) {
  .spotlight:hover::before { opacity: 1; }
}
@media (prefers-reduced-motion: reduce) {
  .spotlight::before { transition: none; }
}
```

조명 위치 자체는 포인터를 그대로 따라가므로 별도 애니메이션이 필요 없고, 켜지고 꺼지는 투명도만 전환합니다.

---

## 07 아이콘 변신

세 줄을 각각 회전·이동시켜 X로 만듭니다. 가운데 줄은 사라집니다.

```jsx
import { motion, useReducedMotion } from "motion/react";

export function MenuToggle({ open, onToggle }) {
  const reduce = useReducedMotion();
  const t = reduce ? { duration: 0 } : { duration: 0.2, ease: [0.77, 0, 0.175, 1] };
  const line = { stroke: "currentColor", strokeWidth: 2, strokeLinecap: "round" };
  return (
    <button onClick={onToggle} aria-expanded={open} aria-label={open ? "메뉴 닫기" : "메뉴 열기"}>
      <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
        <motion.line x1="4" x2="20" y1="7" y2="7" {...line} style={{ originX: "50%", originY: "50%" }}
          animate={open ? { y: 5, rotate: 45 } : { y: 0, rotate: 0 }} transition={t} />
        <motion.line x1="4" x2="20" y1="12" y2="12" {...line}
          animate={open ? { opacity: 0, scaleX: 0.4 } : { opacity: 1, scaleX: 1 }} transition={t} />
        <motion.line x1="4" x2="20" y1="17" y2="17" {...line} style={{ originX: "50%", originY: "50%" }}
          animate={open ? { y: -5, rotate: -45 } : { y: 0, rotate: 0 }} transition={t} />
      </svg>
    </button>
  );
}
```

진행 중 다시 눌러도 `animate`가 현재 값에서 목표를 바꾸므로 끊기지 않습니다.

---

## 08 펼쳐지는 버튼

평소엔 `+`만 보이고, 호버·포커스·클릭 시 라벨이 펼쳐집니다. 라벨 너비는 `grid-template-columns: 0fr → 1fr`로 자연스럽게 늘립니다.

```jsx
import { useState } from "react";

export function ExpandingButton({ label = "새 항목 추가", onClick }) {
  const [pinned, setPinned] = useState(false);
  return (
    <button
      className="expand-btn"
      data-open={pinned || undefined}
      aria-label={label}
      onClick={() => { setPinned(true); onClick?.(); }}
      onBlur={() => setPinned(false)}
    >
      <span aria-hidden className="expand-icon">+</span>
      <span className="expand-label"><span>{label}</span></span>
    </button>
  );
}
```

```css
.expand-btn { display: inline-flex; align-items: center; border-radius: 999px; padding: 10px 12px; }
.expand-label {
  display: grid; grid-template-columns: 0fr; opacity: 0;
  transition: grid-template-columns 220ms var(--ease-out), opacity 160ms ease;
}
.expand-label > span { overflow: hidden; white-space: nowrap; padding-left: 0; }
.expand-btn:focus-visible .expand-label,
.expand-btn[data-open] .expand-label { grid-template-columns: 1fr; opacity: 1; }
.expand-btn:focus-visible .expand-label > span,
.expand-btn[data-open] .expand-label > span { padding-left: 8px; }
@media (hover: hover) and (pointer: fine) {
  .expand-btn:hover .expand-label { grid-template-columns: 1fr; opacity: 1; }
  .expand-btn:hover .expand-label > span { padding-left: 8px; }
}
@media (prefers-reduced-motion: reduce) {
  .expand-label { transition: opacity 120ms ease; }
}
```

너비 변화는 레이아웃 속성이지만 작은 버튼 하나라 비용이 작고, 옆 요소를 밀지 않도록 버튼이 늘어날 공간(왼쪽 정렬 등)을 확보합니다.

---

## 09 넘김 방향

다음 단계는 오른쪽에서, 이전 단계는 왼쪽에서 들어옵니다. `custom`으로 방향을 넘깁니다.

```jsx
import { useState } from "react";
import { AnimatePresence, motion, useReducedMotion } from "motion/react";

const variants = {
  enter: (dir) => ({ x: dir > 0 ? 40 : -40, opacity: 0 }),
  center: { x: 0, opacity: 1 },
  exit: (dir) => ({ x: dir > 0 ? -40 : 40, opacity: 0 }),
};

export function StepPager({ steps }) {
  const [[index, dir], setState] = useState([0, 0]);
  const reduce = useReducedMotion();
  const go = (d) => setState(([i]) => [Math.min(steps.length - 1, Math.max(0, i + d)), d]);
  return (
    <div>
      <div style={{ position: "relative", overflow: "hidden" }}>
        <AnimatePresence mode="popLayout" custom={dir} initial={false}>
          <motion.div
            key={index}
            custom={dir}
            variants={reduce ? undefined : variants}
            initial={reduce ? { opacity: 0 } : "enter"}
            animate={reduce ? { opacity: 1 } : "center"}
            exit={reduce ? { opacity: 0 } : "exit"}
            transition={{ duration: 0.24, ease: [0.23, 1, 0.32, 1] }}
          >
            {steps[index]}
          </motion.div>
        </AnimatePresence>
      </div>
      <button onClick={() => go(-1)} disabled={index === 0}>이전</button>
      <button onClick={() => go(1)} disabled={index === steps.length - 1}>다음</button>
    </div>
  );
}
```

---

## 10 정렬 이동

`motion.li`에 `layout`을 주면 순서가 바뀔 때 이전 위치에서 새 위치로 부드럽게 이동합니다.

```jsx
import { useMemo, useState } from "react";
import { motion, useReducedMotion } from "motion/react";

export function SortableList({ items }) {
  const [sort, setSort] = useState("name");
  const reduce = useReducedMotion();
  const sorted = useMemo(() => {
    const arr = [...items];
    if (sort === "name") arr.sort((a, b) => a.name.localeCompare(b.name, "ko"));
    if (sort === "popular") arr.sort((a, b) => b.likes - a.likes);
    if (sort === "recent") arr.sort((a, b) => b.createdAt - a.createdAt);
    return arr;
  }, [items, sort]);

  return (
    <>
      <div role="group" aria-label="정렬">
        {[["name", "이름순"], ["popular", "인기순"], ["recent", "최신순"]].map(([k, label]) => (
          <button key={k} aria-pressed={sort === k} onClick={() => setSort(k)}>{label}</button>
        ))}
      </div>
      <ul>
        {sorted.map((item) => (
          <motion.li
            key={item.id}
            layout={!reduce}
            transition={{ type: "spring", stiffness: 500, damping: 42 }}
          >
            {item.name}
          </motion.li>
        ))}
      </ul>
    </>
  );
}
```

`key`는 반드시 항목의 고유 `id`여야 합니다. 인덱스를 key로 쓰면 이동이 아니라 내용만 바뀝니다.

---

## 11 드래그 비켜주기

`Reorder`가 드래그 중 주변 항목을 미리 비켜 줍니다. `touch-action: none` 없이도 동작하지만, 터치 스크롤과 겹치면 드래그 핸들에 `touch-action: none`을 줍니다.

```jsx
import { useState } from "react";
import { Reorder, useReducedMotion } from "motion/react";

export function DragList({ initial }) {
  const [items, setItems] = useState(initial);
  const reduce = useReducedMotion();
  return (
    <Reorder.Group axis="y" values={items} onReorder={setItems} style={{ listStyle: "none", padding: 0 }}>
      {items.map((item) => (
        <Reorder.Item
          key={item.id}
          value={item}
          transition={reduce ? { duration: 0 } : { type: "spring", stiffness: 500, damping: 40 }}
          whileDrag={reduce ? undefined : { scale: 1.02, boxShadow: "0 8px 24px rgb(0 0 0 / 0.15)" }}
          style={{ touchAction: "none", cursor: "grab" }}
        >
          {item.name}
        </Reorder.Item>
      ))}
    </Reorder.Group>
  );
}
```

---

## 12 중간에 되돌리기

스프링은 중간에 목표가 바뀌어도 현재 위치·속도를 이어받습니다. `isAnimating` 잠금을 두지 않는 것이 핵심입니다.

```jsx
import { useState } from "react";
import { motion, useReducedMotion } from "motion/react";

export function InterruptibleToggle() {
  const [on, setOn] = useState(false);
  const reduce = useReducedMotion();
  return (
    <button
      role="switch"
      aria-checked={on}
      onClick={() => setOn((v) => !v)}
      style={{ width: 56, height: 32, borderRadius: 999, padding: 3, display: "flex",
               justifyContent: on ? "flex-end" : "flex-start", background: on ? "#222" : "#ccc" }}
    >
      <motion.span
        layout
        transition={reduce ? { duration: 0 } : { type: "spring", stiffness: 260, damping: 26, mass: 1 }}
        style={{ width: 26, height: 26, borderRadius: "50%", background: "#fff" }}
      />
    </button>
  );
}
```

패널 열기/닫기라면 `animate={{ x: open ? 0 : 320 }}`처럼 `animate` 목표값만 바꾸고 `transition`을 스프링으로 둡니다. keyframes나 `setTimeout` 잠금은 쓰지 않습니다.

---

## 13 삭제 되돌리기

삭제하면 항목이 접히고 Undo 토스트가 뜹니다. 되돌리면 원래 인덱스의 제자리로 돌아옵니다.

```jsx
import { useRef, useState } from "react";
import { AnimatePresence, motion, useReducedMotion } from "motion/react";

export function UndoList({ initial }) {
  const [items, setItems] = useState(initial);
  const [removed, setRemoved] = useState(null); // { item, index }
  const timer = useRef();
  const reduce = useReducedMotion();

  function remove(id) {
    const index = items.findIndex((i) => i.id === id);
    setRemoved({ item: items[index], index });
    setItems((prev) => prev.filter((i) => i.id !== id));
    clearTimeout(timer.current);
    timer.current = setTimeout(() => setRemoved(null), 5000);
  }
  function undo() {
    if (!removed) return;
    setItems((prev) => {
      const next = [...prev];
      next.splice(Math.min(removed.index, next.length), 0, removed.item);
      return next;
    });
    setRemoved(null);
    clearTimeout(timer.current);
  }

  return (
    <>
      <ul>
        <AnimatePresence initial={false}>
          {items.map((item) => (
            <motion.li
              key={item.id}
              layout={!reduce}
              initial={{ opacity: 0, height: 0 }}
              animate={{ opacity: 1, height: "auto" }}
              exit={{ opacity: 0, height: 0 }}
              transition={{ duration: 0.22, ease: [0.23, 1, 0.32, 1] }}
              style={{ overflow: "hidden" }}
            >
              {item.name}
              <button onClick={() => remove(item.id)} aria-label={`${item.name} 삭제`}>삭제</button>
            </motion.li>
          ))}
        </AnimatePresence>
      </ul>
      <AnimatePresence>
        {removed && (
          <motion.div
            role="status"
            initial={{ opacity: 0, y: reduce ? 0 : 16 }}
            animate={{ opacity: 1, y: 0 }}
            exit={{ opacity: 0, y: reduce ? 0 : 16 }}
            transition={{ duration: 0.3, ease: "easeOut" }}
            style={{ position: "fixed", bottom: 24, left: "50%", translate: "-50% 0" }}
          >
            '{removed.item.name}' 삭제됨
            <button onClick={undo}>되돌리기</button>
          </motion.div>
        )}
      </AnimatePresence>
    </>
  );
}
```

목록 접힘은 높이 변화가 필요해 `height`를 씁니다(아코디언 예외). 토스트는 400ms 안팎의 `ease`가 자연스럽습니다(Sonner 기준).
