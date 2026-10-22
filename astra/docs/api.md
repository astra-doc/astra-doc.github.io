# 🚀 Astra API
나만의 자동매매 환경을 구축하고 싶지만, 복잡한 HTS 제어 로직을 바닥부터 구현하는 과정은 너무나도 고단합니다.
ASTRA API는 검증된 HTS 제어 엔진을 제공하여 개발 시간을 획기적으로 줄여주며, 개발자가 핵심 매매 전략에만 집중할 수 있도록 최적의 개발 경험을 선사합니다.

## ✨ 핵심 특징
* **검증된 안정성**: 실사용자 400+명의 피드백이 반영된 견고한 제어 로직을 제공합니다.
* **파이썬 최적화**: 수백 줄의 저수준 코드를 단 몇 줄의 직관적인 파이썬 코드로 압축했습니다.
* **AI 친화적 설계**: [API 문서](https://github.com/astra-doc/astra-api/)를 AI에 제공하면 AI가 당신의 전략을 완벽한 코드로 구현해 줍니다.
* **구글 시트 연동**: 시트매매에서 사용하던 구글 시트 주문표를 API에서도 그대로 사용할 수 있습니다.

## 📋 사용 환경
| 항목 | 내용 |
|---|---|
| 운영체제 | Windows (64비트) |
| 파이썬 | Python 3.10 이상 (64비트) |
| 증권사 | 메리츠증권 (기본값), 유진투자증권 |
| 시장 | 미국장, 국내장 (티커로 자동 판별) |

증권사별 HTS 설정은 아래 페이지를 먼저 확인하세요.

- [메리츠증권](meritz.md) / [메리츠증권 국장](meritz_korea.md)
- [유진투자증권](eugene.md)

## 💻 설치 방법
본 라이브러리는 소스 코드 보호를 위해 바이너리(`.whl`) 형태로 제공됩니다.

1. [API 다운로드](download_api.md) 페이지에서 최신 버전의 `.whl` 파일을 다운로드합니다.
2. 명령 프롬프트에서 아래 명령어를 실행하여 설치합니다.

```bash
# 다운로드 경로에서 실행
pip install astra_api-0.3.0-cp310-abi3-win_amd64.whl
```

## 📚 API 문서
Astra API의 모든 메서드와 상세 사양은 아래 공식 문서 저장소에서 확인하실 수 있습니다.
[https://github.com/astra-doc/astra-api](https://github.com/astra-doc/astra-api)

### 주요 기능
| 구분 | 메서드 | 설명 |
|---|---|---|
| 접속 | `connect()` | HTS 실행 및 자동 로그인 |
| 조회 | `get_price()` | 현재가 |
| 조회 | `get_yesterday_close_price()` | 전일 종가 |
| 조회 | `get_extra_prices()` | 시가, 고가, 저가 |
| 조회 | `get_close_price_history()` | 일별 종가 이력 |
| 조회 | `get_balance()` | 보유 수량 |
| 조회 | `get_average_cost()` | 평균 매수 단가 |
| 조회 | `get_deposit()` | 주문 가능 금액 |
| 주문 | `buy(qty, price, order_type)` | 매수 |
| 주문 | `sell(qty, price, order_type)` | 매도 |
| 주문 | `cancel()` | 미체결 주문 일괄 취소 |
| 시트 | `sheet_order(sheet_id, sheet_name)` | 구글 시트 주문표대로 주문 |
| 제어 | `kill()` | HTS 종료 |

### 주문 유형
| 주문 유형 | 매수 | 매도 | 비고 |
|---|:---:|:---:|---|
| 지정가, 시장가 | ✅ | ✅ | |
| LOO, LOC | ✅ | ✅ | 미국장 |
| MOO, MOC | | ✅ | 미국장 |
| VWAP, TWAP | | ✅ | 미국장 |
| LIMIT VWAP, LIMIT TWAP | ✅ | ✅ | 미국장 |
| 장전 시간외종가, 장후 시간외종가 | ✅ | ✅ | 국내장 |

## 🛠️ 사용 방법
ChatGPT, Claude, Gemini 같은 AI에게 ASTRA API 문서 주소를 알려주고, 원하는 매매 방법을 설명하면 바로 실행할 수 있는 파이썬 코드를 받을 수 있습니다.

### 요청 예시
아래 문장을 복사해서 종목, 금액, 조건만 바꿔 AI에게 요청해 보세요.

!!! example "예시 1. 하락 시 분할 매수"
    ASTRA API (https://github.com/astra-doc/astra-api)를 사용해서 아래 매매 방법을 파이썬 코드로 구현해 주세요.

    - 증권사: 메리츠증권, 종목: QQQ
    - 전일 종가보다 낮게 마감하면 $1,000 만큼 LOC 매수
    - 평균 매수가보다 5% 이상 높게 마감하면 보유 수량 전량 LOC 매도
    - 주문 전에 기존 미체결 주문은 모두 취소
    - 매일 오전 4시에 작업 스케줄러로 실행할 예정

!!! example "예시 2. 정액 적립식 매수"
    ASTRA API (https://github.com/astra-doc/astra-api)를 사용해서 아래 매매 방법을 파이썬 코드로 구현해 주세요.

    - 증권사: 유진투자증권, 종목: QQQ
    - 실행할 때마다 $500 이내에서 살 수 있는 최대 수량을 LOC 매수 (가격은 전일 종가의 1.05배)
    - 주문가능금액이 부족하면 주문하지 않고 메시지만 출력

!!! example "예시 3. 이동평균 돌파"
    ASTRA API (https://github.com/astra-doc/astra-api)를 사용해서 아래 매매 방법을 파이썬 코드로 구현해 주세요.

    - 증권사: 메리츠증권, 종목: QQQ
    - 일별 종가 이력으로 20일 이동평균을 계산
    - 보유 수량이 없고 전일 종가가 20일 이동평균보다 높으면 투자금 $3,000 만큼 지정가 매수
    - 보유 중이고 전일 종가가 20일 이동평균보다 낮으면 전량 MOC 매도

### 요청할 때 팁
- **증권사와 종목**을 꼭 적어주세요. 유진투자증권은 `broker="유진투자증권"` 이 필요합니다.
- **언제, 얼마나, 어떤 주문 유형(LOC, 지정가, MOC 등)으로** 주문할지 구체적으로 적을수록 정확한 코드가 나옵니다.
- 받은 코드는 바로 실전에 쓰지 말고, 주문 부분을 `print()` 로 바꿔 어떤 주문이 나가는지 먼저 확인해 보세요.

### 기본 흐름
1. `Astra(...)` 로 인증서, 계좌, 종목, 증권사를 지정합니다.
2. `connect()` 로 HTS를 실행하고 로그인합니다.
3. 조회 함수로 가격, 잔고, 예수금을 확인합니다.
4. 매매 조건에 따라 `buy()` / `sell()` 로 주문합니다. 필요하면 먼저 `cancel()` 로 기존 주문을 취소합니다.
5. 작업이 끝나면 `kill()` 로 HTS를 종료합니다.

### 매일 자동 실행
작성한 스크립트를 Windows 작업 스케줄러에 등록하면 매일 정해진 시간에 자동으로 실행할 수 있습니다. 미국장 LOC/MOC 주문이라면 장 마감 전 시간으로 등록합니다.

- 프로그램/스크립트: `python.exe` 경로 (예: `C:\Python310\python.exe`)
- 인수 추가: 스크립트 파일 경로 (예: `C:\astra\my_strategy.py`)
- 시작 위치: 스크립트가 있는 폴더 (예: `C:\astra`)

!!! warning "주의사항"
    - 스크립트가 실행되는 동안에는 HTS 창을 조작하지 마세요. 마우스/키보드 입력이 겹치면 오동작할 수 있습니다.
    - 처음에는 소액으로 테스트해 보고 문제가 없을 때 금액을 늘리세요.
    - 유진투자증권은 같은 종목에 매수와 매도 주문을 동시에 넣으면 자전거래로 거부될 수 있습니다. ([자세히](eugene.md))

## 📊 시트 주문
[시트매매](sheet.md)에서 사용하던 구글 시트 주문표를 API에서도 그대로 사용할 수 있습니다. 매매 로직은 구글 시트에서 계산하고, API는 시트에 현재 상태를 기록한 뒤 주문표에 적힌 주문을 넣습니다.

### 준비
1. 구글 시트를 생성하고 URL(또는 시트 ID)을 복사합니다. ([시트매매 1~2단계](sheet.md))
2. 오른쪽 상단의 공유 버튼을 눌러 `astra-sheet@astra-sheet.iam.gserviceaccount.com` 계정에 **편집자** 권한을 부여합니다.
3. `sheet_order()` 를 처음 실행하면 `sheet_name` 이름의 시트(탭)가 없을 경우 자동으로 생성됩니다.

### 시트 구성
| 위치 | 내용 |
|---|---|
| B4:B6 | 인증서, 계좌, 종목 (API가 기록) |
| B11:B19 | 업데이트시간, 전일종가, 현재가, 보유수량, 주문가능금액, 평균매수가, 시가, 고가, 저가 (상태 확인 시 API가 기록) |
| B21 | 상태 확인 (체크하면 위 상태값을 업데이트) |
| B22 | 대기시간 (초) - 상태 기록 후 주문 전까지 대기 |
| B23 | 텔레그램 메시지 - API에서는 로그로만 출력 |
| B24 | 기존 주문 취소 |
| B25 | 일별 종가 확인 (`ASTRA일별종가` 시트에 기록) |
| B26 | 스탠바이 (HH:MM:SS) - 지정한 시각까지 기다렸다가 주문 |
| B27 | 빠른 상태 확인 |
| B28 | 체결 내역 확인 (`ASTRA체결내역` 시트에 기록) |
| L4:O103 | 주문표 - 구분(매수/매도), 거래방법, 가격, 수량 |

### 진행 순서
1. (기존 주문 취소 체크 시) 미체결 주문 취소
2. (상태 확인 체크 시) 상태값을 시트에 기록
3. (일별 종가 / 체결 내역 확인 체크 시) 해당 시트에 기록
4. 대기시간, 스탠바이 시각까지 대기
5. 주문표를 위에서부터 읽어서 주문
6. 접수한 주문 목록을 반환

!!! tip
    상태값이 시트에 기록되면 시트 수식이 다시 계산되고, 그 결과로 만들어진 주문표를 읽어서 주문합니다. 따라서 시트 수식에서 B12(전일종가), B14(보유수량) 같은 셀을 참조해서 주문표를 만들면 됩니다.

!!! note "실시간 감시"
    `sheet_order()` 는 한 번 호출할 때 주문을 한 번만 실행합니다. 시트의 실시간 감시 설정(B31~B34)은 API에서 사용하지 않으므로, 반복 실행이 필요하면 아래 예시처럼 직접 반복문을 작성합니다.

## 🐍 Python 코드 예시

### 기본 사용법
```python
from astra_api import Astra

cert_idx = 1            # 인증서 순서
cert_pw = "passw0rd"    # 인증서 비밀번호
account_idx = 1         # 계좌번호 순서
account_pw = "1234"     # 계좌번호 비밀번호
ticker = "QQQ"          # 종목

# 1. API 초기화 및 로그인
astra = Astra(
    cert_idx=cert_idx,
    cert_pw=cert_pw,
    account_idx=account_idx,
    account_pw=account_pw,
    ticker=ticker,
)
astra.connect()

# 2. 조회
price = astra.get_price()
close = astra.get_yesterday_close_price()
open_, high, low = astra.get_extra_prices()
balance = astra.get_balance()
deposit = astra.get_deposit()
print(f"현재가: {price}, 전일종가: {close}, 보유수량: {balance}, 주문가능금액: {deposit}")

# 3. 주문
# 예: $500에 10주 지정가 매수
astra.buy(qty=10, price=500, order_type="지정가")

# 4. HTS 종료
astra.kill()
```

### 유진투자증권
`broker="유진투자증권"` 만 추가하면 나머지 사용법은 동일합니다.

```python
from astra_api import Astra

astra = Astra(
    cert_idx=1,
    cert_pw="passw0rd",
    account_idx=1,
    account_pw="1234",
    ticker="QQQ",
    broker="유진투자증권",
)
astra.connect()
print(f"보유수량: {astra.get_balance()}")
astra.kill()
```

### 간단한 전략 예시 (LOC 매수 / 매도)
전일 종가보다 낮게 마감하면 매수하고, 평단보다 5% 이상 오른 가격에 마감하면 전량 매도하는 예시입니다. 실제 매매에 사용하기 전에 충분히 검토하세요.

```python
from astra_api import Astra

astra = Astra(cert_idx=1, cert_pw="passw0rd", account_idx=1, account_pw="1234", ticker="QQQ")
astra.connect()

close = astra.get_yesterday_close_price()
balance = astra.get_balance()
deposit = astra.get_deposit()

# 기존 미체결 주문 정리
astra.cancel()

# 매수: 전일 종가 이하로 마감하면 체결 (1회 매수 금액 $1,000)
buy_price = round(close, 2)
buy_qty = int(min(1000, deposit) // buy_price)
if buy_qty > 0:
    astra.buy(qty=buy_qty, price=buy_price, order_type="LOC")

# 매도: 평단 대비 +5% 이상으로 마감하면 전량 체결
if balance > 0:
    sell_price = round(astra.get_average_cost() * 1.05, 2)
    astra.sell(qty=balance, price=sell_price, order_type="LOC")

astra.kill()
```

### 시트 주문
```python
from astra_api import Astra

astra = Astra(cert_idx=1, cert_pw="passw0rd", account_idx=1, account_pw="1234", ticker="QQQ")
astra.connect()

# 구글 시트 URL 또는 시트 ID, 주문표가 있는 시트(탭) 이름
sheet_id = "https://docs.google.com/spreadsheets/d/xxxxxxxxxxxxxxxx/edit"
sheet_name = "ASTRA"

orders = astra.sheet_order(sheet_id, sheet_name)

# 접수한 주문 확인: [구분, 거래방법, 가격, 수량, 종목명]
for side, method, price, qty, name in orders:
    print(f"{name} {side} {method} {price} x {qty}")

astra.kill()
```

### 시트 주문 반복 실행
장중에 일정 간격으로 시트 주문표를 확인해서 주문하는 예시입니다.

```python
import datetime
import time
from astra_api import Astra

astra = Astra(cert_idx=1, cert_pw="passw0rd", account_idx=1, account_pw="1234", ticker="QQQ")
astra.connect()

end_time = datetime.datetime.now().replace(hour=5, minute=0, second=0)
if end_time < datetime.datetime.now():
    end_time += datetime.timedelta(days=1)  # 자정을 넘기는 미국장 대응

while datetime.datetime.now() < end_time:
    orders = astra.sheet_order("시트 URL", "ASTRA")
    print(f"{datetime.datetime.now():%H:%M:%S} 주문 {len(orders)}건")
    time.sleep(5 * 60)  # 5분 간격

astra.kill()
```
