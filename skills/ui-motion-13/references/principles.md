# 모션 원칙과 수치표

Emil Kowalski의 공개 스킬 [emilkowalski/skills](https://github.com/emilkowalski/skills) (`emil-design-eng`, `animate`)의 원칙을 한국어로 정리하고, 이모기(@leem0gi) 릴스의 사용 시 주의점을 더했습니다.
프로젝트에 이미 모션 토큰이 있으면 그 값을 우선합니다.

## 1. 기본 토큰

```css
:root {
  --ease-out: cubic-bezier(0.23, 1, 0.32, 1);      /* UI 기본: 강한 ease-out */
  --ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);  /* 화면 안에서 이동·변형 */
  --ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);   /* iOS 느낌 드로어 (Ionic) */

  --dur-press: 140ms;   /* 버튼 눌림 100~160ms */
  --dur-fast: 160ms;    /* 아이콘 변신, 작은 상태 변화 */
  --dur-ui: 200ms;      /* 탭 밑줄, 숫자, 일반 UI */
  --dur-panel: 280ms;   /* 카드 펼치기, 단계 이동 */
}
```

## 2. 이징 선택

| 상황 | 커브 |
| --- | --- |
| 등장하거나 사라질 때 | `ease-out` (`--ease-out`) |
| 화면 안에서 이동·변형할 때 | `ease-in-out` (`--ease-in-out`) |
| 호버·색 변화 | `ease` |
| 기본값 | `ease-out` |

- **UI에 `ease-in`은 쓰지 않습니다.** 느리게 시작해서 사용자가 가장 주목하는 순간이 늦어집니다. 같은 200ms라도 `ease-out`이 더 빠르게 느껴집니다.
- 브라우저 기본 `ease-out`보다 위의 커스텀 커브가 더 또렷합니다.

## 3. 시간

| 요소 | 시간 |
| --- | --- |
| 버튼 눌림 피드백 | 100~160ms |
| 툴팁, 작은 팝오버 | 125~200ms |
| 드롭다운, 셀렉트 | 150~250ms |
| 모달, 드로어 | 200~500ms |

- **UI 애니메이션은 300ms 이하.** 모달·드로어·시트·토스트만 예외입니다.
- 퇴장은 등장보다 빠르게 (예: 등장 250ms, 퇴장 200ms).
- 여러 항목이 차례로 들어올 때는 30~80ms 간격.

## 4. 스프링

시간 기반 애니메이션과 달리 스프링은 물리 값으로 정착합니다. 중간에 방향이 바뀌어도 **속도를 이어받기** 때문에 제스처·토글·드래그에 적합합니다. CSS keyframes는 처음부터 다시 시작합니다.

| 용도 | 설정 (motion/react) |
| --- | --- |
| Apple 스타일, 이해하기 쉬움 | `{ type: "spring", duration: 0.5, bounce: 0.2 }` |
| 물리 값 직접 지정 | `{ type: "spring", mass: 1, stiffness: 100, damping: 10 }` |
| 마우스 추적 보간 (자석 버튼 예시 기준) | `useSpring(value, { stiffness: 100, damping: 10 })` |

이 스킬의 13종에서 쓰는 권장값 (위 원칙 범위 안에서 용도별로 정한 값):

| 움직임 | stiffness | damping | mass | 느낌 |
| --- | --- | --- | --- | --- |
| 01 버튼 눌림 복귀 | 600 | 30 | 0.6 | 빠르고 살짝 탄력 |
| 05 자석 버튼 | 150 | 15 | 0.5 | 부드럽게 따라오고 복귀 |
| 11 드래그 비켜주기 | 500 | 40 | 1 | 빠르게 자리 비켜줌, 튀지 않음 |
| 12 중간에 되돌리기 | 260 | 26 | 1 | 인터럽트 시 자연스러운 반전 |

- 스프링을 쓰는 때: 관성 있는 드래그, 살아 있는 느낌, 중간에 끊거나 되돌릴 수 있는 제스처, 마우스를 따라가는 장식 효과.
- 마우스 위치를 그대로 반영하면 인공적으로 보입니다. 스프링으로 보간합니다.

## 5. 성능 (GPU)

- **`transform`과 `opacity`만** 애니메이션합니다. 레이아웃·페인트를 건너뛰고 GPU(컴포지터)에서 처리됩니다. `width`/`height`/`margin`/`padding`/`top`/`left`는 레이아웃을 다시 계산합니다. (`clip-path`는 허용, 아코디언의 `height`는 대체 수단이 없어 허용)
- `scale(0)`에서 시작하지 않습니다. `scale(0.9~0.97)` + `opacity: 0`에서 시작합니다.
- 팝오버·드롭다운은 트리거 위치에서 커지게 `transform-origin`을 맞춥니다. 모달은 중앙 유지.
- 미리 정해진 움직임은 CSS 트랜지션/애니메이션이 페이지 로딩 중에도 부드럽습니다. 동적이고 중간에 끊길 수 있는 움직임은 JS(스프링)를 씁니다.
- Motion은 14.2부터 `x`/`y`/`scale`/`rotate` 단축 속성을 하드웨어 가속합니다. 이전 버전에서는 `transform: "translateX(100px)"` 전체 문자열을 씁니다. `layout`/`layoutId` 애니메이션은 모든 버전에서 메인 스레드에서 실행되므로, 페이지 로딩과 겹치는 무거운 화면에서는 CSS를 고려합니다.
- 부모의 CSS 변수로 자식의 transform을 움직이지 않습니다(모든 자식 스타일 재계산). 요소에 직접 transform을 지정합니다.

## 6. 접근성

### 동작 줄이기

동작 줄이기는 **없애는 것이 아니라 더 적고 부드럽게** 하는 것입니다. 이해에 도움이 되는 투명도·색 전환은 남기고, 이동·확대·회전은 뺍니다.

```css
@media (prefers-reduced-motion: reduce) {
  .panel { animation-name: fade; } /* 같은 시간, opacity만 */
  .press:active { transform: none; }
}
@keyframes fade { from { opacity: 0; } }
```

```jsx
import { useReducedMotion } from "motion/react";
const reduce = useReducedMotion();
```

### 호버 게이팅

터치 기기는 탭할 때 호버가 잘못 발생합니다. 호버 움직임은 아래 조건 안에만 둡니다.

```css
@media (hover: hover) and (pointer: fine) {
  .card:hover { /* 마우스 조명 등 */ }
}
```

```js
const canHover = matchMedia("(hover: hover) and (pointer: fine)").matches;
```

## 7. 사용 시 주의 (릴스 캡션 기준)

- 가만히 있는데 혼자 움직이지 않게, **사용자가 뭔가 했을 때만** 움직이게 합니다.
- 한 화면에 다 넣지 말고 **자주 누르는 곳부터 하나씩** 넣습니다.
- 휴대폰·PC 설정에서 동작 줄이기를 켠 사용자를 위해 움직임을 줄이는 처리를 기본으로 넣습니다.

## 8. 자주 하는 실수

| 문제 | 고치는 법 |
| --- | --- |
| `transition: all` | 속성 명시: `transition: transform 200ms var(--ease-out)` |
| `scale(0)` 등장 | `scale(0.95)` + `opacity: 0` |
| UI에 `ease-in` | `ease-out` 또는 커스텀 커브 |
| UI 300ms 초과 (모달·드로어·토스트 제외) | 150~250ms로 |
| 미디어쿼리 없는 호버 애니메이션 | `@media (hover: hover) and (pointer: fine)` |
| 자주 트리거되는 요소에 keyframes | 인터럽트 가능한 트랜지션·스프링 |
| `prefers-reduced-motion` 누락 | 더 부드러운 대체 동작 |
| 애니메이션 끝날 때까지 입력 잠금 | 현재 값에서 다시 목표를 바꾸는 스프링·트랜지션 |
