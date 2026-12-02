# 부록: 흔한 오류

증상으로 찾습니다. 여기 없으면 Render 의 **Logs** 맨 아래 몇 줄을 복사해 손을 듭니다(키가 들어 있지 않은지 먼저 봅니다).

## E1. $7 / month 가 골라져 있다 / 카드를 입력하라고 한다

Compute 기본값이 유료입니다. **Compute** 에서 **$0 / month (Free)** 를 누르고, **Deploy web service** 옆 금액이 $0 인지 본 뒤 누릅니다([A1 의 10번](A1_render.md)). 카드 입력 화면이 나오면 입력하지 말고 뒤로 가서 Compute 를 다시 봅니다. 이미 유료로 만들었으면 서비스 화면 왼쪽 **Compute** 에서 Free 로 바꿉니다.

## E2. Language 가 Docker 로 골라져 있다

저장소에 `Dockerfile` 이 있으면 Render 가 Docker 로 짓습니다. 오늘은 Node 로 바꿉니다. 이미 만들었으면 지우고 다시 만드는 편이 빠릅니다(**Settings → Delete Web Service**).

## E3. 저장소가 목록에 없다

Render 의 GitHub 앱에 그 저장소가 허용되지 않았습니다. 예전에 Render 를 연결할 때 **Only select repositories** 로 다른 저장소만 골랐다면, 그 뒤에 만든 저장소는 자동으로 보이지 않습니다.

1. Render 저장소 목록 오른쪽 **Credentials** → 내 GitHub 아이디 줄 → **Configure in GitHub** 를 누릅니다(아이디 옆 ↗ 아이콘은 GitHub 프로필만 엽니다). GitHub 에서 직접 가려면 **Settings → Applications → Installed GitHub Apps → Render → Configure** 입니다.

   <img src="../images/e3_credentials.png" alt="Render 의 Credentials 메뉴. 계정 목록 아래에 Configure in GitHub 와 Disconnect credential 이 있다" width="520">
2. GitHub 비밀번호를 다시 묻는 화면(Confirm access)이 나오면 입력합니다.
3. **Repository access** 의 **Select repositories** 에서 `oss-week13` 을 골라 목록에 넣고 **Save** 합니다.

   <img src="../images/e3_repo_access.png" alt="GitHub 의 Render 앱 설정. Only select repositories 아래 선택된 저장소 목록에 oss-week13 이 있다" width="520">
4. Render 의 New Web Service 화면을 새로 고치면 목록에 나옵니다.

- 팀 저장소라면 GitHub 앱은 **저장소를 가진 계정**에 설치됩니다. 팀원 개인 계정으로는 안 보일 수 있으니 저장소 주인이 서비스를 만듭니다.

## E4. `node: .env: not found`

A2 에서 고치는 바로 그 오류입니다. `package.json` 의 start 가 `--env-file-if-exists=.env` 인지, 그 커밋이 push 되었는지 GitHub 에서 봅니다.

## E5. `LLM_API_KEY is not set`

(`LLM_BASE_URL`, `LLM_MODEL` 도 같습니다.)

`server.js` 가 시작할 때 세 값을 확인하고 멈춘 것입니다(13주차 P2 의 같은 오류). 메시지에 `Check your .env file` 이라고 나와도 Render 에서는 `.env` 가 아니라 Environment 칸을 봅니다. **`.env` 를 커밋해서 해결하지 않습니다.** Render 의 서비스 화면 왼쪽 **Environment** 에서
- 세 이름(`LLM_BASE_URL`, `LLM_MODEL`, `LLM_API_KEY`)이 다 있는지, 철자가 맞는지,
- 값 앞뒤에 공백이나 따옴표가 없는지 봅니다.

고치고 **Save, rebuild, and deploy** 를 누릅니다.

## E6. 페이지에 `Could not get an answer (ask() is not written yet).`

<img src="../images/e6_not_written.jpg" alt="Ask Once 페이지에서 Ask 를 누른 뒤 빨간 글씨로 Could not get an answer (ask() is not written yet). 가 보인다" width="360">


13주차 P3 이 아직입니다. 배포는 성공했습니다. P3 을 마치고 push 하면 다시 배포됩니다.

## E7. `node: bad option: --env-file-if-exists=.env`

내 노트북의 Node 가 22.9 보다 오래되었습니다. `node -v` 로 보고 https://nodejs.org 에서 LTS 를 새로 설치합니다. 지금 설치가 어렵다면 임시로 실행 명령을 둘로 나눕니다. Render 는 `npm start` 를, 노트북에서는 `npm run dev` 를 씁니다.

```json
"scripts": {
  "start": "node server.js",
  "dev": "node --env-file=.env server.js"
}
```

이렇게 바꿨으면 A2·A3 에서 "노트북에서 `npm start`" 라고 나오는 곳은 `npm run dev` 로 읽습니다.

## E8. 답이 한참 걸리거나 `LLM: HTTP 429`

- 오래 걸림: [A3 의 3번](A3_check.md)의 `reasoning_effort: "low"` 를 넣었는지 봅니다.
- 429: 무료 서비스가 바쁜 것입니다. 13주차와 같습니다. `server.js` 가 알아서 몇 번 다시 부르니 기다렸다가 다시 누릅니다.

## E9. 주소를 열었는데 한참 로딩만 한다

무료 서비스가 잠들었다 깨는 중입니다. 1분 가까이 걸릴 수 있습니다. 그보다 오래 걸리면 **Logs** 에서 마지막 배포가 `Your service is live` 로 끝났는지 봅니다.

## E10. push 했는데 다시 배포되지 않는다

- push 한 브랜치가 `main` 인지 봅니다(A1 의 Branch).
- 서비스를 **Public Git Repository** 주소로 만들었다면 자동 재배포가 없습니다. 서비스 화면의 **Manual Deploy → Deploy latest commit** 을 누르거나, GitHub 로 연결해 다시 만듭니다.
- **Settings → Auto-Deploy** 가 **On Commit** 인지 봅니다.

[← README](../README.md)
