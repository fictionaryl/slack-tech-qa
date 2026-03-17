# slack-tech-qa

> Claude Code 스킬 — 슬랙 기술 질의 자동 답변 초안 생성기

솔루션 리셀러 / 기술지원 담당자를 위한 스킬입니다.
슬랙에 올라온 고객사 기술 질의를 붙여넣으면, 공식 문서 + Stack Overflow 기반으로 답변 초안을 생성하고 승인 후 슬랙 스레드에 자동 포스팅합니다.

## 기능

- 공식 문서 우선 참조 (Snowflake, dbt, Airflow, Kafka 등)
- Stack Overflow 보조 참고
- 답변 초안 검토 후 **승인 / 수정 / 취소** 선택
- 승인 시 슬랙 스레드에 자동 포스팅 (Slack Bot Token 설정 시)
- 토큰 없이도 텍스트 출력으로 복붙 가능 (MVP 모드)

## 설치

```bash
# Claude Code 스킬 폴더에 복사
cp -r slack-tech-qa ~/.claude/skills/
```

또는 이 레포를 클론:

```bash
git clone https://github.com/fictionaryl/slack-tech-qa ~/.claude/skills/slack-tech-qa
```

## 사용법

Claude Code에서 아래 중 하나로 트리거:

```
/slack-tech-qa
이 질문 답변해줘: [질문 내용]
슬랙 답변 달아줘
기술 질의 답변
```

### 예시

```
이 질문 답변해줘: Snowflake에서 COPY INTO 명령어로 S3 데이터 로드 시 파일 형식 에러가 발생합니다.
```

## Slack 연동 설정 (선택)

슬랙 스레드 자동 포스팅을 원하면 `.env` 파일에 토큰 설정:

```bash
cp .env.example .env
# .env 파일에 SLACK_BOT_TOKEN 입력
```

Slack Bot Token 발급 방법은 [연동가이드/slack.md](연동가이드/slack.md) 참고.

### 필요한 Bot Token Scopes

| Scope | 용도 |
|-------|------|
| `channels:history` | 슬랙 메시지 조회 |
| `chat:write` | 답변 포스팅 |
| `chat:write.public` | 공개 채널 포스팅 |

## 파일 구조

```
slack-tech-qa/
├── SKILL.md              # 스킬 정의
├── .env.example          # 환경변수 예시
├── .gitignore
├── 연동가이드/
│   └── slack.md          # Slack 봇 설정 가이드
└── README.md
```

## 라이선스

MIT
