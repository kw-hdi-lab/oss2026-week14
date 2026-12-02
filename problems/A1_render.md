# A1. Render 에 웹 서비스 만들기

지금까지 `oss-week13` 은 내 노트북의 `localhost:3000` 에서만 열렸습니다. 이번에는 Render 라는 호스팅 서비스에 맡깁니다. Render 는 처음 보는 컴퓨터에 **GitHub 저장소만** 받아서 설치하고 실행합니다. 우리가 알려 줄 것은 네 가지입니다: 어느 저장소, 어떻게 설치(빌드), 어떻게 실행(시작), 어떤 비밀값(환경변수).

시작하기 전에 확인합니다.
- 내 GitHub 에 `oss-week13` 저장소가 있고, 마지막 작업이 push 되어 있다.
- 엑사원 API 키를 알고 있다(13주차 `.env` 의 `LLM_API_KEY` 값).

## 가입과 GitHub 연결 (브라우저)

1. https://render.com 을 열고 **Get Started** 를 누릅니다.
2. **GitHub** 로 가입합니다. 이미 계정이 있으면 로그인합니다. 메일 인증을 요구하면 메일함에서 링크를 누릅니다.
3. 대시보드 오른쪽 위 **+ New** 를 누르고 **Web Service** 를 고릅니다. 처음 들어가면 아래처럼 서비스 종류를 고르는 화면이 나올 수 있습니다. 이때는 **Web Services** 칸의 **New Web Service** 를 누릅니다. **Static Sites 가 아닙니다.** Static Site 는 HTML 파일만 내주므로 우리 Express 서버가 돌지 않습니다.

   <img src="../images/a1_new_service.jpg" alt="Create a new Service 화면. Static Sites, Web Services, Private Services 등 카드가 있고 Web Services 칸에 New Web Service 링크가 있다" width="560">
4. **Source Code** 에서 **Git Provider** 탭의 **GitHub** 버튼을 누릅니다(GitHub 로 가입했으면 저장소 목록이 바로 보일 수 있습니다. 그러면 5번으로). GitHub 화면으로 넘어가면 Render 앱 설치를 묻습니다.
   - **Only select repositories** 를 고르고 `oss-week13` 을 선택한 뒤 **Install** 을 누릅니다. 내 저장소 전부가 아니라 필요한 저장소만 허용하는 것입니다.
5. Render 로 돌아오면 저장소 목록이 보입니다. **`oss-week13`** 을 누릅니다. 목록에 없으면 [부록 E3](appendix.md#e3-저장소가-목록에-없다) 을 봅니다. 예전에 다른 수업에서 Render 를 GitHub 에 연결해 둔 사람에게 자주 생깁니다.

   <img src="../images/a1_pick_repo.jpg" alt="New Web Service 화면의 Git Provider 탭. 저장소 목록에 dh-shin / umbrella-deploy-test 가 보인다" width="560">

   **Public Git Repository** 탭에 주소를 붙여 넣는 방법도 있지만 쓰지 않습니다. 그렇게 만들면 push 해도 자동으로 다시 배포되지 않습니다(A2 에서 이 자동 재배포를 씁니다).

## 칸 채우기 (브라우저, 설정 화면)

저장소를 고르면 설정 화면이 나옵니다. Render 가 몇 칸을 미리 채워 두는데, **두 칸은 꼭 바꿔야 합니다**(7번, 10번).

6. **Name**: 그대로 둡니다(`oss-week13`). 이 이름이 주소 `https://<Name>.onrender.com` 의 앞부분이 됩니다. 이미 누가 쓰고 있으면 Render 가 뒤에 글자를 붙입니다.
7. **Language**: **Node** 인지 봅니다. `oss-week13` 에는 `Dockerfile` 이 없으니 보통 Node 로 나옵니다. 저장소에 `Dockerfile` 이 있으면 아래 그림처럼 Render 가 **Docker** 를 골라 두는데, 그때는 Node 로 바꿉니다.

   <img src="../images/a1_language_docker.png" alt="Language 칸에 Docker 가 골라져 있는 화면" width="560">
8. **Branch** 는 `main`, **Region** 과 **Root Directory** 는 그대로 둡니다.
9. **Build Command** 를 `npm ci` 로, **Start Command** 를 `npm start` 로 고칩니다. 칸에 무엇이 미리 들어 있든 지우고 이 값을 넣습니다.
   - `npm ci` = `package-lock.json` 에 적힌 버전 그대로 설치. 내 노트북과 같은 버전이 깔립니다.
   - `npm start` = `package.json` 의 `scripts.start` 를 실행. 노트북에서 쓰던 그 명령입니다.

   <img src="../images/a1_build_start.jpg" alt="Build Command 칸에 npm ci, Start Command 칸에 npm start 가 들어간 화면" width="560">

   그림 아래쪽 금액이 $0 인 것은 10번까지 마친 뒤 찍었기 때문입니다.
10. **Compute**: 처음에는 **$7 / month** 가 골라져 있습니다. 맨 위 **$0 / month (Free)** 를 누릅니다.

    <img src="../images/a1_compute_paid.png" alt="Compute 칸. Selected: $7 / month 로 표시되고 $7 줄에 동그라미가 찍혀 있다" width="560">

    누르면 아래처럼 바뀝니다. "Free instances spin down after periods of inactivity" = 무료는 한동안 아무도 안 들어오면 잠든다는 안내입니다.

    <img src="../images/a1_compute_free.png" alt="$0 / month 줄이 선택되고 Free instances spin down 안내가 보이는 화면" width="560">
11. **Environment Variables**: **Add Environment Variable** 을 눌러 줄을 늘리면서 세 개를 넣습니다. 13주차 `.env` 의 세 줄과 이름이 같습니다.

    | KEY | VALUE |
    |---|---|
    | `LLM_BASE_URL` | `https://api.exaone.ai/v1` |
    | `LLM_MODEL` | `k-exaone_v2.5` |
    | `LLM_API_KEY` | 내 엑사원 키 |

    <img src="../images/a1_env_vars.png" alt="Environment Variables 칸. LLM_BASE_URL, LLM_MODEL 등 KEY 와 VALUE 가 들어간 화면. 마지막 줄 LLM_API_KEY 의 VALUE 는 비어 있다" width="560">

    - `PORT` 는 넣지 않습니다. Render 가 정해서 넣어 줍니다.
    - 값 앞뒤에 따옴표나 공백을 붙이지 않습니다.
    - `LLM_API_KEY` 옆의 **Generate** 는 누르지 않습니다. 아무 값이나 만들어 넣는 버튼이라 키가 틀려집니다.
    - **Add from .env** 도 쓰지 않습니다. 세 줄은 손으로 넣는 편이 무엇을 넣는지 보입니다.
12. 화면 맨 아래 **Deploy web service** 버튼 옆 금액이 **$0 / month** 인지 봅니다. 맞으면 누릅니다.

## 확인

13. 배포 화면으로 바뀌고 로그가 한 줄씩 올라옵니다. 위쪽 **STATUS** 가 **Building...** 이면 배포가 시작된 것입니다. 1분쯤 뒤 빨간 **Deploy failed** 로 바뀌고 NOTICES 에 `Exited with status 9 while running your code.` 가 나옵니다. **이번 배포는 실패하는 것이 정상입니다.** 왜 실패하는지는 A2 에서 봅니다.

[← README](../README.md) · [A2 →](A2_start.md) · [부록](appendix.md)
