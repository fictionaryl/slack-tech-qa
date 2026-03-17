> 📚 **참고 문서**: https://api.slack.com/docs
>
> ⚠️ **안내**: 이 가이드는 AI가 공식 문서를 참고하여 작성했으며, 정확하지 않을 수 있습니다.
> 설정하다가 막히면 Claude Code에게 "이 부분이 안 돼요"라고 물어보면서 진행하세요!
> Claude Code가 최신 문서를 다시 찾아서 도와드릴 거예요 😊

# Slack 연동 가이드

**복잡도**: 중간 (OAuth 앱 등록 필요)
**예상 시간**: 20~30분
**필요한 것**: Slack 워크스페이스 관리자 권한 (또는 앱 설치 권한)

---

## Step 1. Slack App 만들기

1. https://api.slack.com/apps 접속
2. **"Create New App"** 클릭
3. **"From scratch"** 선택
4. App Name 입력 (예: `Tech QA Bot`)
5. 사용할 워크스페이스 선택 후 **"Create App"** 클릭

---

## Step 2. 권한(Scopes) 설정

1. 왼쪽 메뉴에서 **"OAuth & Permissions"** 클릭
2. **"Bot Token Scopes"** 섹션으로 스크롤
3. **"Add an OAuth Scope"** 클릭 후 다음 권한 추가:

| Scope | 용도 |
|-------|------|
| `channels:history` | 채널 메시지 읽기 (링크로 메시지 조회) |
| `chat:write` | 메시지 보내기 |
| `chat:write.public` | 봇이 없는 채널에도 메시지 보내기 |

---

## Step 3. 워크스페이스에 설치

1. **"OAuth & Permissions"** 페이지 상단으로 스크롤
2. **"Install to Workspace"** 클릭
3. 권한 확인 후 **"허용"** 클릭

---

## Step 4. Bot Token 복사

1. 설치 완료 후 **"Bot User OAuth Token"** 확인
2. `xoxb-`로 시작하는 토큰 복사

---

## Step 5. 환경변수 설정

Claude Code에게 이렇게 말하세요:

```
슬랙 토큰은 xoxb-xxxxxxxxxxxx-xxxxxxxxxxxx-xxxxxxxxxxxxxxxxxxxxxxxx 야
```

자동으로 `.env` 파일에 저장해줄 거예요!

또는 직접 `.env` 파일을 만들어서:

```bash
SLACK_BOT_TOKEN=xoxb-xxxxxxxxxxxx-xxxxxxxxxxxx-xxxxxxxxxxxxxxxxxxxxxxxx
```

---

## Step 6. 봇을 채널에 초대하기

슬랙 메시지 링크로 조회하려면, 해당 채널에 봇을 초대해야 해요.

1. 답변을 포스팅할 채널로 이동
2. 채널 이름 클릭 → **"멤버"** 탭
3. **"앱 추가"** → 방금 만든 앱 검색 후 추가

또는 채널 채팅창에서:
```
/invite @Tech QA Bot
```

---

## 확인 방법

설정이 완료됐는지 확인하려면 Claude Code에게:

```
슬랙 연동 테스트해줘
```

라고 말하면 테스트 메시지를 보내서 확인해줄 거예요!

---

## 자주 묻는 문제

**Q. "missing_scope" 에러가 나요**
→ Step 2에서 필요한 Scope을 모두 추가했는지 확인하세요. Scope 추가 후 워크스페이스에 재설치가 필요해요.

**Q. 봇이 채널에서 메시지를 못 읽어요**
→ 해당 채널에 봇이 초대되어 있는지 확인하세요 (Step 6).

**Q. 토큰이 `xoxb-`가 아니라 `xoxp-`로 시작해요**
→ User Token이에요. Bot Token을 사용해야 해요. "Bot User OAuth Token"을 복사해주세요.
