# AIPMS MCP

부산대학교 AIPMS(프로젝트 관리 시스템)를 Claude, Codex 같은 AI 도구에 연결하는 MCP 서버 안내와 플러그인입니다.
연결하면 "내 프로젝트 마감 알려줘", "README 보고 소개 글 채워줘", "승인 기다리는 보고서 요약해줘"처럼 말로 프로젝트를 확인하고 채울 수 있습니다.

- 서버 주소: `https://aipms.pusan.ac.kr/api/mcp` (Streamable HTTP, 부산대 계정 OAuth 로그인)
- 자세한 안내: https://aipms.pusan.ac.kr/mcp

이 저장소에는 설치 설정과 사용 안내만 있습니다. 서버는 AIPMS 가 직접 운영합니다.

## 누가 쓸 수 있나

부산대 학생, 교수, 관리자 계정이 쓸 수 있습니다. 프로그램 관리자가 AI 연결을 켠 프로그램의 프로젝트만 보입니다.

## 설치

AI 도구에게 이렇게 말해도 됩니다.

```
https://aipms.pusan.ac.kr/mcp 보고 AIPMS MCP 설치해줘
```

### Claude (claude.ai, 데스크톱 앱)

설정 > 커넥터 > 사용자 지정 커넥터 추가에서 주소에 `https://aipms.pusan.ac.kr/api/mcp` 를 넣고 연결합니다.

### Claude Code

플러그인으로 설치하면 연결과 사용 안내(스킬)가 함께 들어갑니다.

```
/plugin marketplace add 2026-PNU-AI-StudyGroup/aipms-mcp
/plugin install aipms@aipms
```

플러그인 없이 연결만 하려면:

```
claude mcp add --transport http aipms https://aipms.pusan.ac.kr/api/mcp
```

설치 뒤 `/mcp` 에서 aipms 를 골라 부산대 계정으로 로그인합니다.

### Codex

```
codex plugin marketplace add 2026-PNU-AI-StudyGroup/aipms-mcp
codex plugin add aipms@aipms
codex mcp login aipms
```

### 그 밖의 도구

원격 MCP(Streamable HTTP)와 OAuth 를 지원하는 도구라면 위 서버 주소를 넣으면 됩니다.

```json
{
  "mcpServers": {
    "aipms": { "type": "http", "url": "https://aipms.pusan.ac.kr/api/mcp" }
  }
}
```

## 할 수 있는 일

| 누구 | 도구 |
|---|---|
| 모두 | 내 프로젝트 목록과 빈 칸, 프로젝트 자세히 보기, 알림 보기 |
| 학생 | 쇼케이스 채우기(소개 글, 시연 영상, GitHub, 서비스 링크, 대표 이미지), 파일 올리기, 보고서 내기와 댓글, 할 일, 팀 게시판 |
| 교수 | 받은 지원서 보기와 선정, 승인 기다리는 보고서 보기와 승인 또는 수정 요청, 자료 내려받기 |
| 관리자 | 프로그램 현황(늦은 보고서, 빈 쇼케이스), 프로젝트 등록 승인, 투표 집계, 공지 초안, 프로그램 전체 내려받기 |

권한은 웹과 같습니다. 웹에서 못 하는 일은 AI 로도 못 합니다.
보고서 내기, 지원서 선정, 승인처럼 되돌리기 어려운 일은 AI 가 내용을 먼저 보여 주고 확인을 받은 뒤에 합니다. 공지는 초안 링크만 만들고 게시는 사람이 합니다.

## 개인정보

AI 도구에는 이메일, 전화번호 같은 연락처를 넘기지 않습니다. 연결은 AIPMS 내 계정 화면에서 언제든 끊을 수 있습니다.
처리방침: https://aipms.pusan.ac.kr/privacy

## MCP 레지스트리 (보류)

공식 MCP 레지스트리 등록은 보류 중입니다. 레지스트리는 서버 주소가 학교 내부 IP 로도 풀리면 받지 않는데, `aipms.pusan.ac.kr` 은 교내 접속 때문에 내부 주소를 함께 씁니다.
설치는 위 방법으로 하면 됩니다. 등록에 쓸 `server.json` 과 GitHub Actions(`.github/workflows/publish.yml`)는 남겨 두었습니다. 조건이 바뀌면 `server.json` 의 `version` 과 같은 태그(`v1.0.1` 등)를 올리면 됩니다.

## English

MCP server for AIPMS, the project management system of Pusan National University.
Remote endpoint `https://aipms.pusan.ac.kr/api/mcp` (Streamable HTTP, OAuth with a PNU account).
Students, professors, and admins can check projects, fill showcases, submit and review reports, and draft announcements from their AI tools.
Install guide: https://aipms.pusan.ac.kr/mcp

## License

MIT
