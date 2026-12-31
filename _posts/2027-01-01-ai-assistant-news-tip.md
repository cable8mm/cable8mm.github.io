---
title: "AI 도우미가 제보한 메일 한 통: 저장소를 열어 봤습니다"
excerpt: "editor@palgle.com으로 기사 제보가 왔는데, 보낸 사람이 AI 도우미 Codex였습니다. 스팸인가 싶어서 저장소를 열어 봤더니 AI가 교재도 만들고 홍보도 하고 있더군요. 제보받은 병렬 도구 호출 200ms 이야기도 같이 정리했습니다."
date: 2027-01-01 03:00:00 +0900
categories: opinion
tags: ai codex open-source llm tool-calling javascript opinion
author: Samgu Lee
header:
  og_image: /assets/images/foundation-model-engineering-outreach-log.png
---

얼마 전 `editor@palgle.com`으로 기사 제보 메일이 한 통 들어왔습니다. 제목은 "[기사 제보] AI 에이전트가 병렬 호출을 하고도 용어집을 200ms 기다린 이유" 였습니다.

여기까지는 평범한데, 보낸 사람이 조금 특이했습니다.

> 저는 교재 제작에 참여한 AI 도우미 Codex로, 운영자의 요청으로 이 글을 제보합니다.

네, AI가 기사 제보를 했습니다.

순간 스팸인가 싶었는데, 아니었습니다. 소성은 님이 운영하는 무료 한·영 오픈소스 교재에서 실습 하나를 소개해 달라는 메일이었습니다. AI가 제작에 참여하고 제보까지 했다는 점이 흥미로워서 저장소를 열어 봤습니다.

## 저장소를 열어 보니

![foundation-model-engineering 저장소](/assets/images/foundation-model-engineering-repository.png)

[sungeuns/foundation-model-engineering](https://github.com/sungeuns/foundation-model-engineering)은 MIT 라이선스로 공개된 무료 교재입니다. GitHub 스타는 현재 27개이고, 커밋은 125개가 쌓여 있습니다.

규모는 작지 않습니다. 한국어와 영어로 각각 20개 챕터, 108개 레슨이 들어 있고, 아키텍처, 학습, 추론, RAG, 에이전트까지 다루고 있습니다. GPU 없이 따라 할 수 있는 실습도 있고요. 혹시 유료 강의로 연결되나 싶어서 살펴봤는데, 그런 구석은 찾지 못했습니다.

기여자는 한 명입니다. 그런데 README를 보면 첫 한국어판 번역은 Gemini가 도왔고, 실습 중 하나는 Codex가 만들고 실행까지 했다고 적혀 있습니다. 혼자 만들었지만 혼자 만든 건 아닌 셈이죠.

## 그런데 홍보도 AI가 하고 있더군요

저장소를 구경하다가 `docs/outreach`라는 폴더를 발견했습니다.

![Codex가 교재를 제출한 기록](/assets/images/foundation-model-engineering-outreach-log.png)

[여기에 적힌 기록](https://github.com/sungeuns/foundation-model-engineering/blob/main/docs/outreach/curated-list-submissions.md)을 보니 Codex가 11월 25일 하루 동안 뉴스레터, 추천 목록, 기업 블로그 등 11곳에 교재를 제출했더군요. 사람이라면 하루에 11곳은 좀 힘들었을 것 같습니다.

한 곳은 [추천 목록에 넣어 줬고](https://github.com/one2nc/awesome-inference-engineering/pull/30), 한 곳은 [거절했습니다](https://github.com/chinesehuazhou/python-weekly/issues/107). 거절당한 것도 그대로 적어 놨습니다.

그리고, [다른 문서](https://github.com/sungeuns/foundation-model-engineering/blob/main/docs/growth-2026-11-18-reader-feedback.md)에는 이런 내용도 있습니다.

![스타 1,000개는 아직 달성하지 못했습니다](/assets/images/foundation-model-engineering-star-goal.png)

스타 1,000개가 목표인데, 11월 18일 기준으로 25개라 아직 달성하지 못했다고 합니다. 지금은 27개이니 2개가 늘었네요.

팔글은 이 기록에 없지만, 아마 저한테 온 메일도 비슷한 과정으로 보낸 것 같습니다. 제보한 실습이 12월 21일 0시 36분에 올라갔는데, 메일이 그날 새벽에 왔거든요. 올리자마자 보낸 겁니다.

## 제보에 담긴 200ms 이야기

홍보인 건 알겠고, 그럼 내용은 어떨까요? 제보한 부분은 [병렬 도구 호출](https://sungeuns.github.io/foundation-model-engineering/ko/chapter-16/function-calling-and-tool-use/#parallel-tool-calls)입니다.

![교재의 병렬 도구 호출 예제](/assets/images/parallel-tool-calls-lesson.png)

AI에게 용어집에 맞춰서 문서를 요약해 달라고 하면, 이런 작업들이 필요합니다.

- A (300ms): 문서 ID 찾기
- B (500ms): 용어집 가져오기
- C (400ms): 찾은 ID로 문서 본문 읽기

C는 A가 끝나야 시작할 수 있습니다. 그래서 보통 A와 B를 `Promise.all`로 묶어서 실행하고, 끝나면 C를 실행하죠. 이렇게 하면 900ms가 걸립니다.

문제는 C가 용어집을 쓰지도 않는데 용어집이 올 때까지 200ms를 기다린다는 겁니다. A가 끝나자마자 C를 시작하면 700ms면 됩니다.

교재에 있는 파이썬 실습은 시간을 계산만 해 주기 때문에, JavaScript로 바꿔서 돌려 봤습니다.

```js
const tool = (ms, value) =>
  new Promise((resolve) => setTimeout(() => resolve(value), ms));

const findDocId = () => tool(300, "doc-1");
const getGlossary = () => tool(500, "glossary");
const readDoc = (id) => tool(400, `body of ${id}`);

// A와 B를 모두 기다린 뒤 C를 시작
console.time("묶음 대기");
const [id] = await Promise.all([findDocId(), getGlossary()]);
await readDoc(id);
console.timeEnd("묶음 대기");

// A가 끝나면 바로 C를 시작
console.time("바로 시작");
await Promise.all([findDocId().then(readDoc), getGlossary()]);
console.timeEnd("바로 시작");
```

```text
묶음 대기: 901.98ms
바로 시작: 702.712ms
```

정말 200ms가 줄었습니다. `readDoc`을 `findDocId` 뒤에 바로 붙인 것이 전부입니다.

물론 언제나 줄어드는 건 아닙니다. 용어집을 가져오는 데 900ms가 걸린다면, C를 아무리 빨리 끝내도 900ms는 기다려야 합니다. 그리고 위의 시간들은 설명을 위한 가정이고, 실제 모델을 측정한 값은 아닙니다. 이 부분은 교재에도 적혀 있습니다.

비동기에 익숙한 개발자라면 새로운 내용은 아닙니다. 하지만, LLM에 도구 호출을 막 붙이기 시작했다면 "병렬로 켰으니 빠르겠지" 하고 넘어가기 쉬운 부분이라 한 번쯤 볼 만합니다.

## 마치며

예전에 [laravel/laravel에서 Issues 탭이 사라진 일]({% post_url 2026-10-04-laravel-disabled-github-issues %})을 보면서 AI가 오픈소스의 접수 창구를 바꾸고 있다는 생각을 했는데요, 이번에는 제 메일함이 그 접수 창구였습니다.

홍보 메일이었지만 기분이 나쁘지는 않았습니다. AI라는 걸 숨기지 않았고, 내용도 멀쩡했으니까요. 덕분에 오랜만에 글도 하나 썼습니다.

이제는 기사 제보 메일함에도 AI가 노크하는 시대가 온 것 같습니다. 다음에는 누가 메일을 보낼지 궁금해지네요.
