# A3. 배포한 주소에서 써 보기

서버가 떴으니 이제 다른 사람처럼 들어가 봅니다. 확인할 것은 세 가지입니다: 주소가 열리는지, 답이 오는지, 키가 브라우저로 새지 않는지.

## 주소 열기 (브라우저)

1. 서비스 화면 위쪽 이름 아래에 있는 `https://<이름>.onrender.com` 주소를 누릅니다. A2 의 로그 끝 `Available at your primary URL` 줄의 주소를 눌러도 됩니다.
2. 13주차에 만든 페이지(Ask Once)가 열립니다. 아래 그림은 예시 앱이 열린 모습입니다. 주소창이 `onrender.com` 인 것만 보면 됩니다.

   <img src="../images/a3_url.png" alt="예시 앱 Umbrella Check 가 umbrella-deploy-test.onrender.com 주소로 크롬에서 열린 화면" width="480">

   질문을 하나 넣고 **Ask** 를 누릅니다.
   - 답이 나오면 됩니다. 노트북에서보다 조금 느릴 수 있습니다.
   - 빨간 글씨로 `Could not get an answer (ask() is not written yet).` 가 나오면 13주차 P3 을 아직 못 끝낸 것입니다. 배포 자체는 성공했습니다. P3 을 마치고 push 하면 그대로 다시 배포됩니다.

## 답을 빠르게 (VS Code, llm.js) — 모두 합니다

이 모델은 답하기 전에 항상 먼저 생각합니다(13주차 P2 의 `reasoning_content`). 기본값은 가장 오래 생각하는 단계라 한 번에 20초를 넘기기도 합니다. 요청에 생각의 양을 줄이라는 값을 넣으면 보통 10초 안팎으로 줄어듭니다.

3. `llm.js` 에서 `fetch` 의 `body` 에 들어가는 객체를 찾아 `reasoning_effort: "low"` 를 한 줄 넣습니다. `ask()`, `chat()`, `analyze()` 모두에 `fetch` 가 있으면 모두에 넣습니다(함수 하나로 뺐다면 그 한 곳).

   ```js
   body: JSON.stringify({
     model: process.env.LLM_MODEL,
     messages: [ ... ],          // 지금 있는 그대로 둡니다
     reasoning_effort: "low",    // 이 한 줄만 추가
   }),
   ```

   위 블록을 통째로 붙여 넣지 말고, 내 코드에 `reasoning_effort` 한 줄만 넣습니다. `messages` 자리는 사람마다 다르게 썼을 것입니다.

   `fetch` 의 옵션(`method`, `headers` 옆)이 아니라 `JSON.stringify({...})` **안**입니다. 이 값은 EXAONE 이 받는 값이라 다른 모델로 바꾸면 빼야 할 수 있습니다.
4. 노트북에서 `npm start` 로 한 번 질문해 보고, 커밋하고 push 합니다.

   ```bash
   git add llm.js
   git commit -m "w14: reasoning_effort low"
   git push
   ```
5. 다시 배포되어 `Your service is live` 가 뜨면 배포 주소에서 질문해 봅니다.

## 다른 사람 자리에서 열기

6. 휴대폰으로 같은 주소를 엽니다(학교 와이파이든 LTE 든 상관없습니다). 옆 사람에게 주소를 보내 열어 보게 합니다. 내 노트북을 꺼도 열립니다.
7. 배포 주소에서 개발자 도구(F12) → **Network** 를 열고 질문을 한 번 합니다. 요청 주소가 `https://<이름>.onrender.com/api/ask` 이고 `api.exaone.ai` 가 아닌지 봅니다. 키는 Render 의 서버 안에만 있고 브라우저로 오지 않습니다. 13주차에 서버를 사이에 둔 이유가 그대로 지켜집니다.

## 알아 둘 것

- 무료 서비스는 15분 동안 아무도 들어오지 않으면 잠듭니다. 잠든 뒤 처음 열면 Render 의 로딩 화면이 나오고 1분 가까이 걸립니다. 고장이 아닙니다. 발표나 시연 직전에는 미리 한 번 열어 둡니다.
- 잠들었다 깨거나 다시 배포되면 서버의 파일에 새로 쓴 내용은 사라집니다. 이 앱은 저장하는 것이 없어 상관없지만, 팀 프로젝트에는 큰 문제입니다. B 에서 다룹니다.
- 이 서비스는 A 를 다 끝낸 뒤 지워도 되고 남겨 둬도 됩니다. 무료 서비스는 한 달 사용 시간이 정해져 있으니(워크스페이스당 750시간) 팀 프로젝트를 올릴 계정이라면 다 쓴 뒤 **Settings → Delete Web Service** 로 지웁니다.

[← A2](A2_start.md) · [B →](B_team_plan.md) · [부록](appendix.md)
