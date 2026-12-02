# 14주차 실습 — 배포와 데모 계획

13주차에 만든 `oss-week13` 을 **누구나 열 수 있는 주소**에 올립니다. 내 노트북을 꺼도, 다른 사람 휴대폰에서도 열리는 주소입니다. 그다음 팀별로 팀 프로젝트를 어떤 구조로 배포하고, 평가하는 사람이 몇 분 안에 무엇을 체험하게 할지 정합니다.

이 저장소는 **읽기만** 합니다. 템플릿으로 만들거나 clone 할 필요가 없습니다. 작업은 내 `oss-week13` 저장소와 팀 프로젝트 저장소에서 합니다.

## 오늘 하는 일 한눈에

```
내 oss-week13 (GitHub)  →  Render 가 새 컴퓨터에서 받아 설치·실행  →  https://<이름>.onrender.com
                              ↑ 저장소에 있는 것만 받는다. .env 는 없다.
```

| # | 내용 | 끝나면 보이는 것 |
|---|---|---|
| [A1](problems/A1_render.md) | Render 에 웹 서비스 만들기 | 첫 배포가 시작된다 |
| [A2](problems/A2_start.md) | 첫 배포의 실패를 로그에서 찾아 고치기 | 로그에 `Listening on` 이 찍힌다 |
| [A3](problems/A3_check.md) | 배포한 주소에서 질문하고 답 받기 | 휴대폰에서도 답이 나온다 |
| [B](problems/B_team_plan.md) | 팀 프로젝트의 배포 구조와 데모 계획 정하기 | 팀 저장소에 계획 이슈가 올라간다 |

막히면 [부록: 흔한 오류](problems/appendix.md) 를 봅니다.

## 규칙

- **API 키는 Render 의 Environment Variables 칸에만 넣습니다.** 코드, 커밋, 스크린샷, 이슈에 넣지 않습니다.
- 저장소와 이슈 어디에도 **이름·학번을 적지 않습니다.**
- Render 는 **무료(Free) 플랜만** 씁니다. 결제 수단을 입력하라는 화면이 나오면 진행하지 말고 [부록 E1](problems/appendix.md#e1-7--month-가-골라져-있다--카드를-입력하라고-한다) 을 봅니다.
- 노트북의 Node 가 **22.9 이상**이어야 합니다(`node -v`). 13주차보다 높습니다. 낮으면 [부록 E7](problems/appendix.md#e7-node-bad-option---env-file-if-existsenv).
- 이 문서의 Render 화면 캡처는 예시 저장소(`umbrella-deploy-test`)로 찍었습니다. 여러분 화면에는 `oss-week13` 이 보입니다.
