# 🧊 K-Refriger — 스마트 냉장고 재고 관리 & AI 레시피 추천

> 창공설 1조 팀 프로젝트 소개 (담당: 팀원 D — 알림 & PM, 마흐디에)
>
> 팀 저장소: https://github.com/rlaalsdb07/k_refrigerator  
> 홈페이지: https://mhdiih.github.io/k-refriger-team-project/

---

## 1. 프로젝트 소개

### 만들게 된 이유
- 집에 있는 재료만 보고는 무엇을 만들지 계획하기 어렵습니다.
- 유통기한을 놓쳐 버려지는 식재료(음식물 쓰레기)가 많습니다.
- 그래서 **영수증 사진 한 장으로 재고를 자동 등록**하고, **남은 재료로 레시피를 추천**하며, **유통기한이 임박하면 알려 주는** 시스템을 만들었습니다.

### 핵심 기능

| 기능 | 설명 |
| :--- | :--- |
| 영수증 자동 입고 | Gemini Vision이 영수증 사진에서 품목·수량·구매일을 읽어 `inventory.json`에 등록 |
| 요리 시 자동 차감 | 요리를 실행하면 사용한 재료를 재고에서 차감 (기본 양념은 제외) |
| 유통기한 임박 알림 | 매일 아침 D-3 이내 품목을 텔레그램으로 전송, 레시피 카드도 함께 전송 |
| AI 레시피 추천 | 남은 재고(임박 재료 우선)로 맞춤형 레시피 생성, `cuisine` 옵션(한식/양식/중식/일식 등) 지원 |
| 웹 대시보드 | Streamlit 화면에서 재고 확인, 영수증 업로드, 레시피 추천 |

### 동작 흐름

```text
영수증 사진 → [OCR: Gemini Vision] → [재고 DB: inventory.json] → [AI 레시피 엔진] → [텔레그램 알림]
                                           ↑ 요리 실행 시 자동 차감
GitHub Actions (매일 08:00 KST Cron / 수동 workflow_dispatch) 가 전체를 구동
```

### 기술 스택

| 구분 | 기술 |
| :--- | :--- |
| 자동화 | GitHub Actions (Cron, `workflow_dispatch`) |
| 영수증 OCR | Gemini Vision API |
| 재고 DB | Python (`json`, `datetime`) — `inventory.json` |
| AI 식단 엔진 | Gemini SDK (`google-genai`), Pydantic 스키마 |
| 알림 | Telegram Bot API |
| UI | Streamlit |
| 테스트 | pytest |

### 서버리스 전략
- 별도의 웹 서버 없이 GitHub Actions만 사용합니다.
- Actions 실행 환경(Runner)은 작업이 끝나면 초기화되므로, 변경된 `inventory.json`을 **자동 commit & push**해서 보존합니다.
- Actions 탭의 `workflow_dispatch` 입력창에 요리 이름을 넣어 웹 서버 없이 재고 차감을 실행할 수 있습니다.

### 팀원 역할

| 팀원 | 역할 |
| :--- | :--- |
| 김민유 (팀장) | 전체 통합, GitHub Actions CI/CD 파이프라인 (`main_A.py`) |
| 전민성 | 영수증 OCR, 재고 DB, 유통기한 계산·차감 로직 (`src/ocr`, `src/db`) |
| 김민재 | AI 식단 엔진, 프롬프트 설계, cuisine 확장 (`src/recipe`) |
| 마흐디에 | 텔레그램 알림, D-3 알림, 일정 관리·발표 준비 (`src/notify`) |

---

## 2. 실행 방법

환경: Python 3.12 (GitHub Actions 기준), Git

### 설치
```bash
git clone https://github.com/rlaalsdb07/k_refrigerator.git
cd k_refrigerator
pip install -r requirements.txt
```

### 환경 변수 설정
프로젝트 루트에 `.env` 파일을 만듭니다. (`.gitignore`에 포함되어 저장소에는 올라가지 않습니다.)
```text
GEMINI_API_KEY=발급받은_키        # 선택: 없으면 내장 Mock 레시피 엔진 사용
TELEGRAM_BOT_TOKEN=봇_토큰       # 텔레그램 전송 시 필요
TELEGRAM_CHAT_ID=채팅_ID          # 알림 받을 채팅
```
- 테스트용 로그인(id/pass)은 없습니다. 이 프로젝트에는 로그인 기능이 없습니다.
- API 키 없이도 아래 데모와 `--dry-run`으로 전체 흐름을 확인할 수 있습니다.

### 실행 순서 (키 없이 바로 확인 가능)
```bash
python src/main_b.py --demo                 # 영수증 입고 → 유통기한 산출 → D-3 감지 → 요리 차감
python src/main_c.py --demo                 # 재고 기반 AI 레시피 추천
python src/main_d.py --test --dry-run       # 텔레그램 연결 테스트 (전송 없이 화면 출력)
python src/main_d.py --expiry --dry-run     # D-3 유통기한 알림 미리보기
streamlit run app.py                        # 웹 대시보드
pytest tests/                               # 단위 테스트 (25개)
```

### 텔레그램 실제 전송 설정
1. 텔레그램에서 **@BotFather** → `/newbot` → 봇 토큰 발급
2. `.env`에 `TELEGRAM_BOT_TOKEN` 입력
3. 만든 봇에게 아무 메시지나 보낸 뒤 `python src/main_d.py --chat-id` 로 채팅 ID 확인
4. `.env`에 `TELEGRAM_CHAT_ID` 입력
5. 전송: `python src/main_d.py --expiry`

### GitHub Actions 자동 실행
- GitHub 저장소 → Settings → Secrets and variables → Actions 에 `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`(필요 시 `GEMINI_API_KEY`) 등록
- `.github/workflows/d3-alert.yml` 이 매일 **08:00 KST**(= 23:00 UTC)에 자동 실행됩니다.
- Actions 탭 → **Run workflow** 로 수동 실행도 가능합니다.

---

## 3. 내가 맡은 부분 설명 — 텔레그램 알림 시스템 (`src/notify/`)

| 파일 | 역할 |
| :--- | :--- |
| `src/notify/telegram.py` | Telegram Bot API 클라이언트 (메시지 전송, 채팅 ID 조회, 메시지 분할) |
| `src/notify/messages.py` | 알림·레시피 카드·입고/차감 결과 메시지 만들기 |
| `src/notify/__init__.py` | 다른 팀원이 호출하는 함수 `notify_expiry`, `notify_recipes`, `notify_receipt`, `notify_cooked` |
| `src/main_d.py` | 명령줄(CLI) 실행 도구 (`--test`, `--chat-id`, `--expiry`, `--dry-run` 등) |
| `.github/workflows/d3-alert.yml` | 매일 아침 자동 실행 설정 |
| `tests/test_notify.py` | 단위 테스트 (실제 전송 없이 mock으로 검증) |

### 중요하게 생각하는 부분

**① 한국 시간(KST) 기준 날짜 계산**
GitHub Actions 서버는 UTC 기준이라, 그대로 쓰면 한국 날짜와 하루 가까이 어긋날 수 있습니다. 그래서 날짜를 직접 KST로 계산합니다.
```python
KST = timezone(timedelta(hours=9))

def today_kst() -> str:
    return datetime.now(KST).strftime("%Y-%m-%d")
```
Cron도 `0 23 * * *`(UTC)로 설정해서 한국 시간 매일 오전 8시에 실행되게 했습니다.

**② 의존성 없는 텔레그램 전송 + 오류 처리**
`urllib` 표준 라이브러리만 사용해 설치할 패키지가 없고 실행이 빠릅니다. HTTP 오류, 네트워크 오류, API가 `ok=false`를 돌려준 경우를 모두 `TelegramError`로 바꿔서 알리고, 오류 메시지에 토큰이 노출되지 않도록 처리했습니다.

**③ 4096자 초과 메시지 자동 분할**
텔레그램은 메시지 하나가 4096자를 넘으면 전송되지 않습니다. `split_message()`가 줄 단위로 나눠서 여러 번에 걸쳐 보내고, 한 줄이 너무 길면 강제로 자릅니다.

**④ 임박·만료 품목 알림 로직 (`notify_expiry`)**
- 팀원 B의 `get_expiring_items(days=3)`와 `get_expired_items()`를 호출해 품목을 조회합니다.
- 기본 양념(간장, 소금 등)은 알림에서 제외합니다.
- 임박 품목이 있고 레시피가 있으면 레시피 카드를 두 번째 메시지로 함께 보냅니다.
- `--only-if-any` 옵션을 쓰면 알릴 품목이 없는 날은 메시지를 보내지 않습니다.

**⑤ HTML 이스케이프**
메시지를 HTML 모드로 보내기 때문에 품목 이름에 `<`, `&` 같은 문자가 있어도 깨지지 않도록 `html.escape`를 적용했습니다.

**⑥ 토큰 보안**
봇 토큰은 코드에 쓰지 않고 `.env`(로컬)와 GitHub Secrets(Actions)로만 관리합니다.

### 알림 메시지 예시 (테스트 데이터)
```text
🧊 K-Refriger 유통기한 알림
📅 2026-11-16

⚠️ 유통기한 임박 (D-3 이내)
🔴 우유 (1개) — D-1 (2026-11-17)
🟠 두부 (1개) — D-3 (2026-11-19)

🗑 유통기한 지남 (폐기 확인)
⚫ 대파 (1개) — 만료 2일 지남

👉 임박 재료로 만들 수 있는 레시피를 확인해 보세요!
```

### 테스트
`tests/test_notify.py`는 실제로 텔레그램에 보내지 않고 mock으로 검증합니다. 전체 테스트(`pytest tests/`) 25개가 모두 통과합니다.

---

## 4. 느낀 점 & 향후 수정할 부분

### 느낀 점
이번 프로젝트에서 GitHub로 branch를 나눠 협업하는 방법과 텔레그램 봇 API를 직접 다뤄 보는 경험을 했습니다. 토큰과 API 키는 코드에 직접 쓰지 않고 GitHub Secrets로 관리해야 한다는 보안의 중요성도 배웠습니다. 특히 GitHub Actions를 통해 별도의 서버 없이도 정해진 시간에 자동으로 실행되는 시스템을 만들 수 있다는 점이 인상 깊었습니다. 실행이 끝나면 환경이 초기화되기 때문에 변경된 파일은 저장소에 commit해서 보존해야 한다는 점도 알게 되었습니다. 한국어가 아직 서툴러 소통이 쉽지 않았지만, 팀원들 덕분에 무사히 마무리할 수 있었습니다.

### 향후 수정할 부분
- **AI 패키지 통일**: `main_A.py`는 `google.generativeai`를, 다른 모듈과 `requirements.txt`는 `google-genai`를 사용합니다. 하나로 통일해야 합니다.
- **빈 워크플로 파일 정리**: `.github/workflows/a3-alert.yml`이 비어 있습니다. 완성하거나 삭제해야 합니다.
- **`.env.example` 추가**: README에는 언급되어 있지만 저장소에 파일이 없습니다. 템플릿을 추가해야 합니다.
- **재고 데이터 정리**: `data/inventory.json`에 2017~2018년 유통기한 품목이 있어, 매일 알림에 오래전에 만료된 품목이 많이 포함됩니다.
- **알림 오류 테스트 보강**: 토큰·chat id 누락, 네트워크 오류, API 오류에 대한 테스트를 추가하고 싶습니다.
- **양방향 봇**: 지금은 알림만 보내지만, 텔레그램 명령어로 재고 조회나 요리 등록까지 할 수 있게 확장할 수 있습니다.
- Discord 연동은 범위에서 제외하고 텔레그램만 구현했습니다.

---

## 5. 기타

- 팀 저장소: https://github.com/rlaalsdb07/k_refrigerator
