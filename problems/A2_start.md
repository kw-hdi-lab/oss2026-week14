# A2. 첫 배포는 왜 실패했나

A1 의 배포는 실패합니다. 내 노트북에서는 잘 되던 앱인데 왜 그럴까요? 답은 로그에 있습니다. 배포가 실패하면 **먼저 로그를 읽는** 습관을 들입니다.

## 로그 읽기 (브라우저, Render)

1. 배포 화면 아래쪽 로그를 봅니다. 화면을 벗어났으면 서비스 화면 왼쪽 **Logs** 를 누릅니다.

   <img src="../images/a2_deploy_failed.jpg" alt="STATUS 가 Deploy failed 이고 로그에 node: .env: not found 와 Exited with status 9 가 보이는 Render 배포 화면" width="600">
2. 아래쪽에서 이 줄을 찾습니다.

   ```
   ==> Running 'npm start'
   > oss-week13@1.0.0 start
   > node --env-file=.env server.js
   node: .env: not found
   ==> Exited with status 9
   ```

   그 아래 `Instance ... restarted` 뒤로 같은 줄이 한 번 더 나옵니다. Render 가 다시 실행해 본 것이고, 결과는 같습니다.

   - 위쪽의 `npm ci` 부분(설치)은 성공했습니다. 실패한 것은 **실행**입니다.
   - `npm start` 는 `package.json` 의 `node --env-file=.env server.js` 를 실행합니다. 이 명령은 `.env` 파일이 **없으면 멈추게** 되어 있습니다.
   - `.env` 는 `.gitignore` 에 들어 있어 GitHub 에 올라가지 않았습니다(13주차 P1). Render 는 GitHub 에 있는 것만 받으니 `.env` 가 없습니다. 키는 A1 에서 **Environment Variables** 칸에 따로 넣었습니다.

   정리하면, 비밀값은 그대로 저장소 밖에 두고, 실행 명령만 "`.env` 가 있으면 읽고, 없으면 그냥 넘어가라" 로 바꾸면 됩니다.

## 실행 명령 고치기 (VS Code, 내 oss-week13)

3. `package.json` 의 `scripts.start` 를 고칩니다.

   ```diff
   - "start": "node --env-file=.env server.js"
   + "start": "node --env-file-if-exists=.env server.js"
   ```

   `--env-file-if-exists` 는 `.env` 가 있으면 읽고, 없으면 `.env not found. Continuing without it.` 한 줄만 찍고 실행을 이어 갑니다. 그러면 노트북에서는 `.env` 에서, Render 에서는 Environment Variables 에서 같은 이름의 값을 받습니다. 코드(`process.env.LLM_API_KEY`)는 어디서 왔는지 모릅니다.
4. 터미널에서 노트북에서도 여전히 되는지 확인합니다.

   ```bash
   npm start
   ```

   `Listening on http://localhost:3000` 이 나오면 됩니다(맨 위에 `.env not found` 가 없어야 합니다. 노트북에는 `.env` 가 있으니까요). `node: bad option: --env-file-if-exists=.env` 가 나오면 Node 가 22.9 보다 오래된 것입니다 → [부록 E7](appendix.md#e7-node-bad-option---env-file-if-existsenv). `Ctrl+C` 로 서버를 끕니다.

## push 하면 다시 배포된다 (터미널)

5. 커밋하고 push 합니다. `.env` 가 커밋에 들어가지 않는지 `git status` 로 먼저 봅니다.

   ```bash
   git status
   git add package.json
   git commit -m "w14: start without .env"
   git push
   ```
6. Render 의 서비스 화면으로 돌아갑니다. 따로 누르지 않아도 새 배포가 시작됩니다. A1 에서 GitHub 로 연결했기 때문에(**Auto-Deploy: On Commit**) `main` 에 push 가 들어오면 Render 가 알아서 받아 다시 설치하고 실행합니다.

## 확인

7. 로그 끝에 아래 두 가지가 보이면 성공입니다.
   - `Listening on http://localhost:10000`: 서버가 떴습니다. 3000 이 아니라 10000 인 이유는 `server.js` 가 `process.env.PORT` 를 먼저 쓰고, Render 가 `PORT=10000` 을 넣어 주기 때문입니다. `localhost` 는 Render 컴퓨터 안에서의 주소이니 이 주소로 들어가지 않습니다.
   - `Your service is live 🎉`

   <img src="../images/a2_log_live.jpg" alt="Render Logs 화면. 아래쪽에 Listening on http://localhost:10000 과 Your service is live 줄이 보인다" width="640">

   그림은 예시 앱이라 `> umbrella-advice@1.0.0 start` 로 보이지만, 여러분은 `> oss-week13@1.0.0 start` 입니다.

   여기서 `LLM_API_KEY is not set` 으로 멈추면 [부록 E5](appendix.md#e5-llm_api_key-is-not-set).

[← A1](A1_render.md) · [A3 →](A3_check.md) · [부록](appendix.md)
