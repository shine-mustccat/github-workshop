# 치트시트 — 1시간 안에 반드시 알아야 할 것들

> 이 종이를 노트북 옆에 두고 보세요. 헷갈리면 여기부터 확인.

## 0. GitHub 계정 만들기

1. [github.com/signup](https://github.com/signup) 접속
2. 이메일 → 비밀번호 → 사용자명
3. 이메일 인증 → 완료

> 인증 메일이 안 오면 스팸함 확인. 5분 기다려도 안 오면 다른 이메일로 재시도.

## 1. 레포 초대 수락

- 강사가 보낸 초대 이메일 → **View invitation** 클릭
- **또는** GitHub 로그인 후 우상단 🔔 알림 → **Accept invitation**

## 2. 내 브랜치 만들기

1. [레포 메인 페이지](https://github.com/shine-mustccat/github-workshop) 접속
2. `teams/teamXX/` 폴더 클릭해서 들어가기 (XX는 본인 팀 번호)
3. 페이지 상단 왼쪽 **`main ▾`** 드롭다운 클릭
4. 검색창에 `teamXX-<내이름>` 입력 (예: `team03-jenny`)
5. 파란색 **"Create branch: teamXX-<내이름> from main"** 클릭

## 3. 파일 수정 + 커밋 *(디자이너 역할)*

1. `landing-hero.md` 파일 클릭
2. 우상단 **연필 아이콘 ✏️** 클릭 (Edit this file)
3. 내용 수정 (카피, 비주얼 컨셉 등)
4. 우상단 **Commit changes...** 초록 버튼 클릭
5. 커밋 메시지 한 줄 적기 (예: "첫 시안 수정")
6. **Commit changes** 확인 버튼 클릭

## 4. PR 만들기 *(디자이너 역할)*

1. 레포 상단 **Pull requests** 탭 클릭
2. 초록 **New pull request** 버튼
3. `compare:` 드롭다운에서 본인 브랜치 선택
4. **Create pull request** 클릭
5. 제목에 한 줄 요약 쓰고 다시 **Create pull request** 클릭

## 5. 짝꿍 PR 리뷰 + Approve *(기획자 역할)*

1. 레포 상단 **Pull requests** 탭 → 짝꿍이 만든 PR 클릭
2. **Files changed** 탭 → 뭐가 바뀌었는지 확인
3. 우상단 초록 **Review changes** 버튼
4. 코멘트 한 줄 (선택) + **Approve** 라디오 선택 → **Submit review**

## 6. 머지 *(기획자 역할)*

1. 같은 PR 화면에서 **Conversation** 탭으로 돌아가기
2. 초록 **Merge pull request** 버튼 클릭
3. **Confirm merge** 클릭
4. 완료 — `main` 브랜치에 반영됨

## 막히면

- 10분 이상 혼자 고민 금지
- 손들고 강사/조교 호출
- 짝꿍에게 먼저 물어봐도 좋음
- `docs/troubleshooting.md` 에 자주 발생하는 문제 정리되어 있음
