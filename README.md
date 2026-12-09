# 아이모두 컨설팅 길잡이

컨설팅 강의안(길잡이)과 참여 활동 두 가지를 한 사이트에서 운영합니다.

| 파일 | 역할 |
|---|---|
| `index.html` | 길잡이 본편. 공통 강의안 + '활동' 탭(진행자 화면을 페이지 안에서 열기) |
| `scene.html` | 활동 1 「우리 교실의 한 장면」 |
| `tools.html` | 활동 2 「내 수업에 맞는 도구 찾기」 |
| `config.js` | Firebase 연결 설정값 (세 페이지가 함께 씀) |
| `qr.js` | QR 코드 생성 (qrcode-generator 1.4.4, MIT License, Kazuhiko Arase) |
| `firestore.rules` | Firestore 보안 규칙 (콘솔에 붙여 넣는 용도) |

**`schools.json`(학교별 설문 분석)은 저장소에 올리지 마세요.** 공개 저장소에 올리면 누구나 볼 수 있습니다. `.gitignore`에 넣어 두었습니다.

## 주소

- 길잡이: `https://ssophiee-915.github.io/aimodoo/`
- 활동 1 참여: `scene.html?s=<차시 코드>` · 진행자 화면은 끝에 `#host`
- 활동 2 참여: `tools.html?s=<차시 코드>&t=jnegpt,padlet,quizn,canva` · 진행자 화면은 끝에 `#host`
- 첫 화면 '오늘 연수를 통해 기대하는 점' 참여: `index.html?s=<차시 코드>#expect` (길잡이의 'QR과 함께 크게 띄우기'에 QR이 나와요)
- 차시 코드를 비워 두면 오늘 날짜로 자동으로 정해져요(예: `open-1209`). 학교별로 나누고 싶으면 '활동' 탭에서 직접 적어 주세요. 예: `jayeon-1209`
- 두 활동에 **같은 차시 코드**를 쓰면, 활동 2의 1단계에서 활동 1에서 고른 '받고 싶은 도움'이 이어서 보입니다(같은 기기·같은 브라우저 기준).
- 길잡이 '활동' 탭에서 차시 코드를 넣고 '진행자 화면'을 누르면 페이지 안에서 열립니다. QR은 진행자 화면 첫 탭에 나옵니다.

## 1. Firebase 준비

1. https://console.firebase.google.com 에서 **프로젝트 추가** (애널리틱스는 꺼도 됩니다).
2. **Firestore Database → 데이터베이스 만들기** → 위치 `asia-northeast3 (서울)` → **프로덕션 모드**.
3. **Authentication → 로그인 방법**에서 **익명**과 **Google**을 사용 설정.
4. **Authentication → 설정 → 승인된 도메인**에 `ssophiee-915.github.io` 추가.
5. **프로젝트 설정 → 내 앱 → 웹(</>)** 으로 앱 등록 → 나오는 값 중 `apiKey`, `authDomain`, `projectId`, `appId` 를 `config.js` 에 붙여 넣기.
6. **Firestore → 규칙** 탭에 `firestore.rules` 내용을 붙여 넣고, `ADMIN_EMAIL@example.com` 을 관리자 Google 계정 주소로 바꾼 뒤 **게시**.
   - 관리자 주소는 **콘솔에서만** 바꾸고, 저장소의 `firestore.rules` 파일은 그대로 두세요.

`config.js` 값은 웹페이지에 공개되어도 되는 값입니다. 데이터는 보안 규칙이 지킵니다.

## 2. GitHub Pages로 올리기

1. 새 저장소에 `index.html`, `scene.html`, `tools.html`, `config.js`, `qr.js`, `firestore.rules`, `README.md`, `.gitignore` 를 올립니다.
2. **Settings → Pages → Branch: main / (root) → Save**.
3. 잠시 뒤 `https://ssophiee-915.github.io/aimodoo/` 에서 열립니다.

## 3. 학교별 자료 불러오기 (관리자 한 번만)

1. 길잡이 맨 아래 **관리자** 버튼 → Google 로그인 (규칙에 넣은 계정).
2. 관리자 막대의 **학교 자료 불러오기** → `schools.json` 선택.
3. 이후로는 관리자로 로그인했을 때만 학교 탭이 보입니다. 로그인하지 않은 사람에게는 공통 강의안과 활동만 보입니다.
4. 관리자 모드에서 고친 글(오타 수정 등)은 **저장**을 누르면 모든 방문자에게 반영됩니다.

## 4. 응답 정리

- 응답은 이름 없이 `sessions/<차시 코드>/responses`(활동)와 `sessions/<차시 코드>/expects`(기대하는 점)에 쌓입니다. 한 사람(기기)당 한 문서이며, 다시 고르면 덮어씁니다.
- 페이지에서는 지울 수 없게 막아 두었습니다. 지난 차시 응답은 Firebase 콘솔 → Firestore 에서 차시 코드 문서를 지우면 됩니다.

## 도구 카드 고치기

`tools.html` 안의 `LIB` 에 도구 10개(JNE GPT, 패들렛, 퀴즈앤, 캔바, 미리캔버스, 띵커벨, Gemini, NotebookLM, 구글 클래스룸, 네이버 웍스)가 있습니다. 도구마다 이름, 도움받을 수 있는 일, 2~3분 탐색 미션, 10분 공통 미션(할 일·순서·확인할 결과), 여는 곳이 들어 있습니다. 차시마다 쓸 도구는 진행자 화면 **도구 정하기** 탭에서 2~4개 고르면 QR 주소에 반영됩니다.

## 설정값이 비어 있을 때

`config.js` 가 비어 있거나 Firebase에 연결하지 못하면 **미리보기 모드**로 동작합니다. 응답은 그 기기 브라우저에만 저장되고, 진행자 화면의 '예시 응답 넣어 보기'로 집계 화면을 미리 볼 수 있습니다. 관리자 로그인과 학교 탭은 Firebase 연결 뒤에만 쓸 수 있습니다.

---
copyright 쏘피T
