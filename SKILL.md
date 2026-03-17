# slack-tech-qa

고객사 기술 질의에 대한 답변 초안을 생성하는 스킬.
공식 문서 + Stack Overflow 기반으로 답변하고, 사용자 승인 후 슬랙 스레드에 포스팅한다.

## Triggers

- `/slack-tech-qa`
- "이 질문 답변해줘"
- "슬랙 답변 달아줘"
- "기술 질의 답변"

## Instructions

사용자가 이 스킬을 트리거하면 다음 순서로 진행한다.

### Step 1. 질문 수집

사용자에게 질문 내용을 받는다.

- 슬랙 메시지 링크를 줬고 `.env`에 `SLACK_BOT_TOKEN`이 있으면: Slack API로 메시지 내용을 조회한다.
- 그 외에는: "질문 내용을 붙여넣어 주세요!" 라고 안내한다.

### Step 2. 답변 초안 생성

아래 원칙으로 답변을 작성한다.

**프롬프트 원칙**:
- 해당 솔루션의 **공식 문서**를 우선 참조한다. (Snowflake, dbt, Airflow, Kafka 등 솔루션 이름이 언급되면 해당 공식 문서 기준으로 답변)
- 공식 문서로 충분하지 않으면 **Stack Overflow**의 검증된 답변을 보조 참고한다.
- 답변 말미에 **참고 문서 링크**를 반드시 포함한다.
- 친절하고 명확한 **한국어**로 작성한다.
- 불확실한 내용이 있으면 "⚠️ 이 부분은 버전에 따라 다를 수 있으니 공식 문서를 한 번 더 확인해주세요." 를 추가한다.

**답변 포맷**:
```
안녕하세요! 문의하신 내용에 대해 답변드립니다.

[핵심 답변 - 원인 또는 개념 설명]

[해결 방법 또는 예시 코드]

📎 참고: [공식 문서 링크]
```

### Step 3. 검토 요청

답변 초안을 보여준 후 다음 옵션을 제시한다.

```
위 답변을 어떻게 할까요?
1. 승인 — 슬랙에 포스팅 (또는 클립보드 복사)
2. 수정 — 수정할 내용을 알려주세요
3. 취소 — 종료
```

### Step 4. 처리

**승인** → 다음 중 가능한 방법으로 처리:
- `SLACK_BOT_TOKEN`이 `.env`에 있고 슬랙 링크를 받았으면: Slack API `chat.postMessage`로 해당 스레드에 포스팅
- 그 외: 답변 텍스트를 보기 좋게 출력하고 "복사해서 슬랙에 붙여넣어 주세요!" 안내

**수정** → 사용자 피드백 반영해서 답변 다시 생성 → Step 3으로 돌아감

**취소** → "알겠어요. 필요할 때 다시 불러주세요!" 로 종료

## Slack API 연동 (선택)

`.env` 파일에 `SLACK_BOT_TOKEN`이 있을 때만 활성화된다.

**메시지 조회** (링크에서 channel_id, message_ts 파싱):
```bash
curl -s "https://slack.com/api/conversations.replies?channel={channel_id}&ts={message_ts}" \
  -H "Authorization: Bearer $SLACK_BOT_TOKEN"
```

**메시지 포스팅** (스레드 답글):
```bash
curl -s -X POST "https://slack.com/api/chat.postMessage" \
  -H "Authorization: Bearer $SLACK_BOT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "{channel_id}",
    "thread_ts": "{message_ts}",
    "text": "{답변내용}"
  }'
```

## Notes

- 솔루션 이름이 언급되지 않으면 어떤 제품인지 먼저 물어본다.
- 답변 생성 전 "잠깐만요, 답변 초안 만드는 중이에요..." 메시지를 먼저 출력해서 사용자가 기다리는 걸 알 수 있게 한다.
- 승인 전까지는 절대 슬랙에 포스팅하지 않는다.
