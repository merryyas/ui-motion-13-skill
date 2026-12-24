# UI 모션 13종 스킬

디자인은 그대로 두고 **움직임만** 바꿔서, 밋밋하던 화면을 누르는 맛이 있게 만드는 한국어 Agent Skill입니다.
이모기(@leem0gi) 인스타그램 릴스 「밤티 UI/UX 개선하기 #26」의 13가지 움직임 이름에 Emil Kowalski의 [emilkowalski/skills](https://github.com/emilkowalski/skills) 디자인 엔지니어링 원칙(타이밍·커브·스프링·접근성)을 결합했습니다.

**▶ 라이브 데모:** 저장소를 받은 뒤 `demo/index.html`을 브라우저로 열면 됩니다. (GitHub Pages를 켜면 웹에서도 바로 열립니다.)

## 13종 한눈에 보기

| 번호 | 이름 | 움직임 | 권장 값 |
| --- | --- | --- | --- |
| 01 | 버튼 눌림 | 누르면 `scale(0.94)`로 눌렸다가 빠른 스프링으로 복귀 | 100~160ms |
| 02 | 탭 밑줄 | 밑줄이 새 탭의 위치·너비로 미끄러져 이동 | 240ms ease-out |
| 03 | 숫자 카운트 | 각 자리가 새 값까지 굴러서 전환 | 380ms ease-out |
| 04 | 카드 펼치기 | 모달 대신 제자리에서 부드럽게 확장·축소 | FLIP 300ms |
| 05 | 자석 버튼 | 마우스가 가까우면 포인터 쪽으로 끌려오고 스프링 복귀 | 스프링 150/15, 마우스 한정 |
| 06 | 마우스 조명 | 포인터를 따라 은은한 radial spotlight | 투명도 200ms, 마우스 한정 |
| 07 | 아이콘 변신 | 햄버거 3줄이 X로 모핑 후 복귀 | 220ms ease-in-out |
| 08 | 펼쳐지는 버튼 | `+` 버튼에서 호버·포커스·탭 시 라벨이 펼쳐짐 | 240ms ease-out |
| 09 | 넘김 방향 | 다음은 오른쪽에서, 이전은 왼쪽에서 슬라이드 | 240ms ease-out |
| 10 | 정렬 이동 | 정렬 기준 변경 시 항목이 새 자리로 이동 | FLIP 320ms |
| 11 | 드래그 비켜주기 | 드래그 중 주변 항목이 미리 자리를 비켜줌 | FLIP 220ms, 마우스·터치 |
| 12 | 중간에 되돌리기 | 진행 중 다시 눌러도 현재 위치·속도에서 즉시 반전 | 인터럽트 가능 스프링 |
| 13 | 삭제 되돌리기 | 삭제 시 접히고 Undo 토스트, 되돌리면 원래 자리로 복귀 | 220~300ms |

ease-out은 `cubic-bezier(0.23, 1, 0.32, 1)`, ease-in-out은 `cubic-bezier(0.77, 0, 0.175, 1)`입니다.

## 라이브 데모 실행 방법

```bash
git clone <이 저장소 URL>
cd ui-motion-13-skill
# 파일을 더블클릭하거나
open demo/index.html        # macOS
xdg-open demo/index.html    # Linux
start demo/index.html       # Windows
```

외부 CDN이나 빌드 과정 없이 파일 하나로 동작합니다.

데모에서 할 수 있는 것:

- 13종마다 **그냥 (정적)** 과 **움직임 추가** 를 나란히 놓고 직접 눌러 비교
- 상단 **동작 줄이기 시뮬레이션** 토글: 이동·확대 대신 즉시 전환·투명도 변화로 바뀌는 모습 확인 (OS의 `prefers-reduced-motion` 설정도 자동 반영)
- **모션 속도 1x / 0.35x 슬로우모션** 토글: 움직임을 느리게 보며 차이 확인
- 카드마다 **요청 문장 복사** 버튼: 바이브코딩할 때 AI에게 그대로 붙여 넣기

## 설치 방법

### Claude Code

```bash
git clone <이 저장소 URL>
mkdir -p ~/.claude/skills
cp -r ui-motion-13-skill/skills/ui-motion-13 ~/.claude/skills/
```

프로젝트에만 쓰려면 `.claude/skills/ui-motion-13`에 복사합니다.

### Cursor

```bash
mkdir -p .cursor/skills
cp -r ui-motion-13-skill/skills/ui-motion-13 .cursor/skills/
```

개인 전역으로 쓰려면 `~/.cursor/skills/`에 복사합니다.

### npx skills

[skills CLI](https://github.com/vercel-labs/skills)를 쓰는 경우:

```bash
npx skills add <GitHub 사용자명>/ui-motion-13-skill
```

설치 후 "탭 밑줄 넣어줘", "버튼 눌림 추가해줘"처럼 이름을 말하면 스킬이 해당 레시피를 적용합니다.

## 바이브코딩 요청 예시

릴스 캡션의 사용법을 그대로 따릅니다.

1. 먼저 "지금 화면은 그대로 두고 움직임만 추가해줘"라고 말합니다.
2. 영상 속 이름을 그대로 씁니다.
3. 한 번에 하나씩 넣고 직접 눌러 확인합니다.

```text
지금 화면은 그대로 두고, 탭을 전환하면 밑줄이 새 탭 위치와 너비로 부드럽게 미끄러져 이동하는 '탭 밑줄'만 추가해줘.
```

```text
지금 화면은 그대로 두고, 버튼을 누르면 scale(0.94)로 살짝 눌렸다가 빠른 스프링으로 돌아오는 '버튼 눌림'만 추가해줘.
```

```text
지금 화면은 그대로 두고, 애니메이션이 진행 중일 때 다시 토글해도 끝날 때까지 기다리지 않고 즉시 방향이 바뀌는 '중간에 되돌리기'를 넣어줘.
```

함께 챙길 점(릴스 캡션 기준):

- 가만히 있는데 혼자 움직이지 않게, 사용자가 뭔가 했을 때만 움직이게 하기
- 한 화면에 다 넣지 말고 자주 누르는 곳부터 하나씩 넣기
- 동작 줄이기를 켠 사용자를 위해 움직임을 줄이는 처리를 기본으로 넣기

## 저장소 구조

```text
ui-motion-13-skill/
├── README.md
├── LICENSE
├── index.html                         # demo/index.html로 이동 (GitHub Pages용)
├── demo/
│   └── index.html                     # 13종 비교 데모 (외부 의존성 없음)
├── demo-preview.png
└── skills/
    └── ui-motion-13/
        ├── SKILL.md                   # 스킬 본문: 트리거 이름, 작업 절차, 체크리스트
        └── references/
            ├── principles.md          # 타이밍·커브·스프링 수치표, 성능, 접근성
            ├── recipes-react.md       # React + motion/react 13종 레시피
            └── recipes-vanilla.md     # 순수 HTML/CSS/JS 13종 레시피
```

## 출처와 크레딧

- 13가지 움직임의 이름과 사용 시 주의점: 이모기 [@leem0gi](https://www.instagram.com/leem0gi/) 인스타그램 릴스 「밤티 UI/UX 개선하기 #26 — 디자인은 그대로 두고 움직임만 바꾸기」
- 모션 원칙과 수치: Emil Kowalski [emilkowalski/skills](https://github.com/emilkowalski/skills) (`emil-design-eng`, `animate`)

두 자료의 아이디어를 바탕으로 새로 작성한 스킬이며, 원저작자의 공식 배포물이 아닙니다.

## 라이선스

[MIT](LICENSE)
