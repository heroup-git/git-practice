# Git Practice
AI와 함께 문서를 만들며 Git을 배우는 연습용 저장소 입니다.


## 저장소 목적

이 저장소는 자기소개 문서를 작성하고 관리하면서 Git 사용법을 익히기 위한 연습용 저장소입니다.  
처음에는 마크다운(Markdown) 문서로 시작하고, 앞으로는 작은 웹 페이지로 발전시켜 나갈 계획입니다.

## 들어 있는 파일

| 파일 | 설명 |
| :--- | :--- |
| [README.md](./README.md) | 저장소 목적, 파일 구성, 내려받는 방법 안내 |
| [profile.md](./profile.md) | 이름, 하는 일, 관심 분야 등 기본 프로필 |
| [hobby.md](./hobby.md) | 여가 시간에 즐기는 취미 소개 |
| [todo.md](./todo.md) | 앞으로 진행할 학습 및 작업 목록 |
| [index.html](./index.html) | 소개 웹페이지. profile.md, hobby.md, todo.md 내용을 담았습니다. |
| [.env.example](./.env.example) | 환경 변수(`.env`) 설정을 위한 예시 파일 |
| [.gitignore](./.gitignore) | `.env`, 임시 파일, 로그 등 Git 추적에서 제외할 파일 규칙 |
| [.env.example](./.env.example) | 환경 변수(`.env`) 설정을 위한 예시 파일 |
| [.gitignore](./.gitignore) | `.env`, 임시 파일, 로그 등 Git 추적에서 제외할 파일 규칙 |

## 내려받는 방법

터미널에서 아래 명령어를 실행해 저장소를 내려받을 수 있습니다.

```bash
git clone https://github.com/heroup-git/git-practice.git
cd git-practice
```

필요한 경우 [.env.example](./.env.example) 파일을 복사해 `.env` 파일을 만든 뒤 값을 채워 사용할 수 있습니다. (`.env` 파일은 [.gitignore](./.gitignore)에 의해 Git에 올라가지 않습니다.)
