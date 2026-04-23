# GitHub Workshop — 비개발자를 위한 PR 사이클 체험

> 1시간 체험형 워크샵 자료 레포입니다. 기획자 + 디자이너를 대상으로
> `main → branch → PR → approve → merge` 사이클을 2인 1조로 체험합니다.

## 오늘의 목표

세미나가 끝나면 이걸 할 수 있어요:

1. 내 브랜치를 만들고 파일을 커밋할 수 있다
2. PR을 만들고, 짝꿍 PR에 Approve를 남길 수 있다
3. Approve된 PR을 머지할 수 있다

## 오늘의 짝꿍 배정

> 강사가 세미나 당일 채워서 공유합니다.

| 팀 번호 | 역할 | 이름 | GitHub 아이디 |
| --- | --- | --- | --- |
| team01 | 디자이너 |  |  |
|        | 기획자   |  |  |
| team02 | 디자이너 |  |  |
|        | 기획자   |  |  |
| team03 | 디자이너 |  |  |
|        | 기획자   |  |  |
| team04 | 디자이너 |  |  |
|        | 기획자   |  |  |
| team05 | 디자이너 |  |  |
|        | 기획자   |  |  |
| team06 | 디자이너 |  |  |
|        | 기획자   |  |  |
| team07 | 디자이너 |  |  |
|        | 기획자   |  |  |
| team08 | 디자이너 |  |  |
|        | 기획자   |  |  |

## 오늘의 룰

1. **본인 팀 폴더만 건드리기** — `teams/team01/` 에 배정됐으면 그 안에서만 수정. 다른 팀 폴더는 보기만.
2. **브랜치 이름은 `teamXX-<내이름>`** — 예: `team03-jenny`
3. **PR 제목은 자유** — 한 줄로 "뭘 바꿨는지" 요약
4. **머지는 짝꿍 Approve 후에만** — 혼자 Approve + Merge 금지
5. **막히면 손들고 강사 호출** — 10분 혼자 고민 금지

## 오늘의 사이클 (1시간)

### CP1 — 입장 (0:10 – 0:25)

1. [GitHub 계정 만들기](https://github.com/signup)
2. 강사가 보낸 이메일로 레포 **초대 수락**
3. `teams/teamXX/` 폴더에서 본인 브랜치 만들기

### CP2 — 제안 (0:25 – 0:45)

*(디자이너 역할)*

1. 본인 브랜치에서 `landing-hero.md` 파일 열기
2. 파일 안 내용 수정 (카피, 비주얼 컨셉 등)
3. **Commit changes** 버튼 → 커밋 메시지 짧게 작성 → 커밋
4. **Compare & pull request** → PR 제목 적고 Create pull request

### CP3 — 승인 (0:45 – 0:58)

*(기획자 역할)*

1. 레포 상단 **Pull requests** 탭 → 짝꿍 PR 열기
2. **Files changed** 탭에서 뭐가 바뀌었는지 확인
3. **Review changes** → **Approve** → Submit review
4. 다시 **Conversation** 탭 → **Merge pull request** → Confirm merge

## 폴더 구조

- `teams/teamXX/landing-hero.md` — 각 팀이 수정할 랜딩페이지 시안 설명서
- `docs/cheatsheet.md` — 작업 순서 커닝페이퍼 (A4 인쇄해서 옆에 두세요)
- `docs/troubleshooting.md` — 자주 발생하는 문제 해결법

## 세미나 후 숙제

세미나 종료 직전, 종이에 **"이번 주에 옮길 파일 1개"** 적고 책상 위에 두세요. 2주 후 강사가 1:1로 확인합니다.
