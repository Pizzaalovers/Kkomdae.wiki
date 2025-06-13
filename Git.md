# Git Commit Message Convention

[Conventional Commits](https://www.conventionalcommits.org/ko/v1.0.0/#%ea%b7%9c%ea%b2%a9)

## 🖤 커밋 메시지 컨벤션

<aside>
✅

### 1. 커밋 유형 지정

- 커밋 유형은 영어 소문자로 작성하기
    
    
    | 커밋 유형 | 의미 |
    | --- | --- |
    | `feat:`   | 새로운 기능 추가 |
    | `fix:`  | 버그 수정 |
    | `docs:`  | 문서 수정 |
    | `style:`  | 코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우 |
    | `refactor:`  | 코드 리팩토링 |
    | `test:`  | 테스트 코드, 리팩토링 테스트 코드 추가 |
    | `chore:`  | 패키지 매니저 수정, 그 외 기타 수정 ex) .gitignore |
    | `design:`  | CSS 등 사용자 UI 디자인 변경 |
    | `comment:`  | 필요한 주석 추가 및 변경 |
    | `rename:`  | 파일 또는 폴더 명을 수정하거나 옮기는 작업만인 경우 |
    | `remove:`  | 파일을 삭제하는 작업만 수행한 경우 |
    | `!BREAKING CHANGE` | 커다란 API 변경의 경우 |
    | `!HOTFIX` | 급하게 치명적인 버그를 고쳐야 하는 경우 |
    | `merge` | 브랜치 병합 |

### 2. 제목과 본문을 빈 행으로 분리

- 커밋 유형 이후 제목과 본문은 한글로 작성하여 내용이 잘 전달될 수 있도록 할 것
- 본문에는 변경한 내용과 이유 설명 (어떻게보다는 무엇 & 왜를 설명)

### 3. 제목 첫 글자는 대문자로, 끝에는 `.` 금지

### 4. 제목은 영문 기준 50자 이내로 할 것

### 5. 자신의 코드가 직관적으로 바로 파악할 수 있다고 생각하지 말자

### 6. 여러가지 항목이 있다면 글머리 기호를 통해 가독성 높이기

```
- 변경 내용 1
- 변경 내용 2
- 변경 내용 3
```

</aside>

### 🖤 규칙에 맞는 좋은 커밋메시지를 작성해야 하는 이유

- 팀원과의 소통
- 편리하게 과거 추적 가능
- 나중에 실무에서 익숙해지기 위해

<aside>

☝ 안지킨 사례

<img src="uploads/4c11b30350f3f238b17c6719cb69f688/Untitled.png" width="300" height="300">

</aside>

<aside>

☝ 지킨 사례

<img src="uploads/366ba617af250b4a7d4abbebbc53d3bd/Untitled_1.png" width="300" height="300">

</aside>

### 🖤 한 커밋에는 한 가지 문제만!

- 추적 가능하게 유지해주기
- 너무 많은 문제를 한 커밋에 담으면 추적하기 어렵다.

### 🖤 CLI에서 커밋 메시지 여러 줄로 작성하는 방법

<aside>
✅ **쌍따옴표를 닫지 말고 개행하며 작성 → 다 작성한 후에 쌍따옴표를 닫으면 작성 완료**

```bash
git commit -m "feat: 회원가입 기능 추가
(빈 행)
- 회원가입 기능 추가
(빈 행)
<Jira 이슈 키> <명령어> <메시지>"
```

</aside>

- 마지막 줄: Jira Smart Commit을 이용해서 Jira와 연동 → [Jira Smart Commit 규칙](https://www.notion.so/Jira-Smart-Commit-1a4c2f3f4a7781b9a8bdfeb0357ba0b9?pvs=21)

---

### Frontend Git 과정…

- ~~맨 처음 최초 패키지 업로드 할 때 과정~~ : cmd 창에서 edit 여는법 궁금하면 여기참고!
    
    `최초 커밋`
    
    ```bash
    # 최신 데이터 가져오기
    git pull
    
    # 모든 프로젝트를 다운받으면, frontend 폴더 경로에서
    # 브랜치 이동 : develop
    
    (front 라는 패키지 안에서)
    git checkout develop
    
    --
    
    # 올릴 때
    git add .
    
    git commit --edit
    # 편집기가 열리면 문자 'i'  :  편집시작
    # 컨벤션에 따라 내용 작성
    # 편집 종료 esc   ->     :wq   작성  후, 엔터
    
    # 마스터에 합칠 때만 !!!
    git push origin master
    ```
    
- 개발 환경이 바뀌는 경우 ex)  SSAFY 노트북 → 집 노트북
    
    <aside>
    💡
    
    </aside>
    
    ```bash
    git add .
    
    git commit --edit
    
    # 컨벤션에 맞게 내용 작성
    
    # origin 뒤에 본인이 push 할 브랜치 이름을 입력
    git push origin **feature/fe/home**
    
    # 이후 새로 작업할 컴퓨터에서
    git pull
    git chekcout feature/fe/home
    ```
    

`특정 브랜치의 정보만 pull 받아오고 싶을 때`

```bash
git pull origin **feature/fe/home**
```

`각자 기능 만들고 합칠 때`

<aside>
💡

**feature/fe/***

* 에 각자 기능 or 페이지 명으로 작업 하면 될 것 같습니다 !

</aside>

```bash
# 브랜치 지우고 싶을 때 (우선 다른 브랜치로 이동하고 명령어 실행
# ex) git branch -d feature/home
git branch -d *

# 브랜치 만들고 바로 이동하는 명령어
git checkout -b feature/fe/*

# 기능 완성 후 develop 에 합치기
git merge feature/fe/*
```