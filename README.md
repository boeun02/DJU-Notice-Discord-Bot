# discordBot — 대전대학교 소식 디스코드 봇

대전대학교 홈페이지의 공지사항과 통학버스 정보를 웹 크롤링해서 디스코드 채널로 바로 보여주는 봇입니다.
학교 사이트에 들어가지 않고도 디스코드에서 명령어 하나로 최신 공지를 확인할 수 있게 만드는 것이 목표였습니다. (2024.11 개발)

## 주요 기능

- **공지사항 조회**: 학사 / 장학 / 행사 / 컴퓨터공학과 게시판의 최신 공지 목록을 가져옵니다.
- **통학버스 정보 조회**: 통학버스 시간표, 노선, 시내버스 안내를 가져옵니다.
- **서버 입장 시 사용법 안내**: 봇을 서버에 초대하면 `봇 사용법` 채널을 자동으로 만들고 사용법을 게시합니다.

## 명령어

| 명령어 | 설명 |
|---|---|
| `/대전대소식` | 공지 카테고리 선택 안내 |
| `/학사` `/장학` `/행사` `/컴공` | 해당 게시판 공지 목록 조회 |
| `/통학버스` | 통학버스 정보 선택 안내 |
| `/시간표` `/노선` `/시내버스` | 해당 통학버스 정보 조회 |

## 기술 스택

- Python 3.11+
- [discord.py](https://github.com/Rapptz/discord.py): 봇 클라이언트, 이벤트 처리
- requests + BeautifulSoup4: 학교 홈페이지 HTML 파싱

## 프로젝트 구조

```
discord_bot/
├── discordbot.py   # 봇 실행, 이벤트/명령어 처리
└── webcrawling.py  # 공지사항·통학버스 크롤링 함수
```

## 실행 방법

1. 패키지 설치

   ```bash
   pip install discord.py requests beautifulsoup4
   ```

2. [Discord Developer Portal](https://discord.com/developers/applications)에서 봇을 만들고 **Message Content Intent**를 켭니다.

3. 봇 토큰을 환경변수로 설정한 뒤 실행합니다. 토큰은 코드나 레포에 넣지 않습니다.

   ```powershell
   # Windows PowerShell
   $env:DISCORD_TOKEN="your-bot-token"
   python discord_bot/discordbot.py
   ```

   ```bash
   # macOS / Linux
   export DISCORD_TOKEN="your-bot-token"
   python discord_bot/discordbot.py
   ```

## 동작 방식

1. 사용자가 채널에 명령어를 입력하면 `on_message` 이벤트에서 카테고리를 판별합니다.
2. 카테고리별 게시판 파라미터(`mi`, `bbsId` / `cntntsId`)로 학교 홈페이지에 요청을 보냅니다.
3. 응답 HTML에서 `tbody > tr`의 행을 파싱해 번호를 붙인 목록으로 정리합니다.
4. 정리한 결과와 원문 링크를 채널에 전송합니다.
