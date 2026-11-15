# 11주차 실습 보고서: 네트워크와 웹 제어 (REST API와 대시보드)

## 1. 실습 개요 및 환경 구축

### 1.1 실습 목표
* 로컬 장치(Raspberry Pi) 내부에서만 실행되던 센서 측정 및 장치 제어 기능을 네트워크 서비스로 공개하여, 브라우저를 통해 원격에서 상태를 관찰하고 제어한다.
* 백엔드 웹 프레임워크인 Flask를 이용하여 상태를 조회하는 REST API와 브라우저 대시보드를 구현한다.
* 원격 제어 명령에 대한 유효성 검증, Queue 처리, 모드 정책(AUTO/MANUAL)을 적용하여 안전한 제어 흐름과 예외(실패) 처리 구조를 이해한다.

### 1.2 실습 장비 및 하드웨어 회로 구성
* **제어 보드:** Raspberry Pi
* **클라이언트 기기:** 라즈베리파이와 동일한 로컬 네트워크(Wi-Fi 또는 LAN)에 연결된 노트북(또는 스마트폰)
* **센서 및 액추에이터:**
  * DHT22 온습도 센서 (데이터 수집용)
  * 원격 제어용 LED
* **데이터베이스:** 10주차 실습에서 구성한 SQLite DB 재사용

<img width="1137" height="709" alt="image" src="https://github.com/user-attachments/assets/66b8a9c7-f7a3-4d7f-8807-9f160ccf1eba" />
[1: 회로 구성]

| 부품명 (모듈) | 라즈베리파이 핀 위치 | 빵판(브레드보드) 위치 | 연결 상세 및 비고 |
| --- | --- | --- | --- |
| 공통 GND 라인 | 오른쪽 3번째 줄 | g10 → g23 | 23번 가로줄을 공통 GND로 활용 |
| DHT22 센서 | 왼쪽 9번째 줄 (3.3V) | h20 | 센서 VCC (+) 전원 |
| | 왼쪽 4번째 줄 (GPIO4) | h21 | 센서 DATA (온습도 데이터 수신) |
| | 점퍼선 추가 | g22 → f23 | 센서 GND (-)를 공통 GND에 연결 |
| LED 액추에이터 | 왼쪽 6번째 줄 (GPIO17) | h25 | LED 제어 신호선 |
| | LED 긴 다리 (+) | i25 | 제어 신호와 연결 |
| | LED 짧은 다리 (-) | i26 | 저항과 연결 |
| | 330Ω 저항 | h26 → h23 | LED (-)를 공통 GND에 연결 |
| OLED 디스플레이 | 오른쪽 3번째 줄 | g10 | 디스플레이 선 1 |
| | 오른쪽 1번째 줄 | g11 | 디스플레이 선 2 |
| | 오른쪽 2번째 줄 | g12 | 디스플레이 선 3 |
| | 오른쪽 3번째 줄 | g13 | 디스플레이 선 4 |


### 1.3 개발 환경 및 디렉토리 구조
웹 프레임워크인 Flask를 사용하여 서버를 구축하며, Flask의 렌더링 규칙에 맞춰 정해진 이름의 디렉토리를 생성하고 파일을 배치한다. 

<img width="223" height="143" alt="image" src="https://github.com/user-attachments/assets/75c0d965-0dd4-4bab-84ff-99ee7ee307d9" />

```text
프로젝트 폴더/
├── app.py                 # (서버 메인 코드) 파이썬 메인 스크립트 및 라우팅 로직
├── device_worker.py       # 장치 제어 및 센서 읽기를 담당하는 백그라운드 스레드 (기존 코드 활용)
├── templates/             # (반드시 이 이름이어야 함) HTML 파일 보관소
│   └── index.html         # 브라우저에 제공할 대시보드 화면(뼈대)
└── static/                # (반드시 이 이름이어야 함) 정적 파일(CSS, JS) 보관소
    ├── style.css          # 대시보드 화면 디자인 요소
    └── dashboard.js       # 브라우저 내부에서 동작하며 API 호출(fetch)을 담당하는 자바스크립트
```

* **실행 위치 구분:** `app.py`와 `device_worker.py`는 라즈베리파이 기기 내부(백엔드)에서 실행된다. 반면 `templates/`와 `static/` 디렉토리 안의 3개 파일(HTML, CSS, JS)은 클라이언트가 접속할 때 브라우저로 다운로드되어 사용자 기기 측(프론트엔드)에서 실행된다.


## 2. 핵심 이론 정리 (네트워크와 웹 프레임워크)

### 2.1 전체 시스템 구조 (클라이언트·서버·프로토콜)
* **클라이언트 (Client):** 브라우저나 `curl` 프로그램처럼 통신 요청을 시작하는 주체다.
* **서버 (Server):** Flask 등과 같이 클라이언트의 요청을 기다리고, 요청에 따른 처리 후 응답을 생성하여 반환하는 프로그램이다.
* **프로토콜 (Protocol):** HTTP처럼 클라이언트와 서버 간에 메시지 형식과 통신 순서를 정한 약속이다.
* **전체 구조:** 라즈베리파이 내부의 센서가 데이터를 수집해 공유 상태(DB 및 메모리)에 저장하면, Flask 웹 서버가 이를 읽어 HTTP 네트워크 서비스로 공개하고, 원격 브라우저가 이를 요청해 화면에 표시하는 형태로 역할을 분담한다.

```mermaid
flowchart TD
    A["클라이언트<br/>노트북 / 스마트폰"]
    B["웹 브라우저 및 대시보드"]
    A --> B

    subgraph PI["Raspberry Pi"]
        C["Flask 웹 서버<br/>app.py"]
        D["공유 상태<br/>system_state"]
        E[("SQLite DB")]
        F["명령 대기열<br/>Queue"]
        G["장치 제어 워커<br/>device_worker.py"]
        H["DHT22 온습도 센서"]
        I["LED / GPIO17"]

        C -->|상태 조회| D
        C -->|기록 조회| E
        C -->|명령 등록| F
        F --> G
        G -->|하드웨어 제어| I
        G -->|LED 상태 갱신| D
        H -.->|측정 데이터| D
        H -.->|측정 기록| E
    end

    B -->|HTTP 요청| C
    C -->|HTML / JSON 응답| B
```

> 전체 시스템 아키텍처 및 데이터 전달 구조

### 2.2 네트워크 주소 체계 (IP·포트·URL)
* **IP 주소:** 네트워크 상에서 장치(컴퓨터나 라즈베리파이 등)의 위치를 식별한다. (`192.168.x.x` 등)
  * `127.0.0.1` (localhost): 자기 자신을 가리키는 내부 루프백 주소다.
  * `0.0.0.0`: 기기가 가진 모든 네트워크 인터페이스(IP)에서의 접속을 허용한다는 의미다.
* **포트 (Port):** 기기 내부에서 실행 중인 특정 프로그램이나 서비스를 식별한다. 실습에서는 웹 서버 프로세스를 5000번 포트에 할당한다.
* **URL:** 서버의 위치와 요청할 자원을 한 문자열로 표현한 것이다. 스킴(`http://`), 호스트와 포트(`192.168.0.25:5000`), 경로와 쿼리(`/api/readings?limit=20`)로 구성된다.

### 2.3 HTTP 요청/응답 구조 및 REST API 설계 규칙
* **HTTP 동작 방식:** 클라이언트의 요청 한 번과 서버의 응답 한 번을 기본 단위로 동작한다.
* **HTTP 메서드:**
  * `GET`: 자원이나 상태를 조회할 때 사용하며 서버의 상태를 변경하지 않는다.
  * `POST`: 새로운 제어 명령이나 레코드를 서버에 제출(실행)할 때 사용한다. (권장: `GET` 요청으로 상태 변경 작업을 수행해서는 안 된다.)
* **응답 상태 코드:** 서버가 요청을 어떻게 처리했는지 통보하는 결과 번호다.
  * `200`: 성공 / `202`: 접수 완료 (비동기 처리 대기)
  * `400`: 잘못된 입력 / `404`: 등록되지 않은 경로 / `409`: 상태 충돌(모드 제한 등)
  * `500`: 서버 내부 예외 및 오류 / `503`: 서버 과부하 또는 자원 부족 (Queue 가득 참 등)
* **REST API 설계:** 자원 이름을 명사 중심으로 구성(`api/status`, `api/led`)하고, 응답 JSON 데이터의 필드 및 오류 규격을 일관성 있게 유지하여 예측 가능한 API를 설계해야 한다.

### 2.4 프론트엔드 구성 요소 (HTML·CSS·JavaScript 비동기 통신)
* **HTML:** 대시보드 화면의 의미와 뼈대(제목, 수치, 버튼 위치 등)를 정의한다.
* **CSS:** 화면의 색상, 간격, 배치 등 시각적 표현을 담당한다.
* **JavaScript:** `fetch` API를 호출하여 서버와 통신하고, DOM을 역동적으로 갱신한다.
* **비동기 통신과 폴링(Polling):** 서버에서 데이터를 받아오는 동안 웹 화면이 멈추지(렉) 않도록 비동기(`async/await`) 방식을 사용한다. 2초 주기로 서버에 새로운 상태가 있는지 묻고 갱신하는 '폴링' 기법을 사용한다.

### 2.5 원격 제어 아비트레이션 (AUTO/MANUAL 모드 정책)
* 웹 요청 처리 스레드와 라즈베리파이 내부 자동 제어 스레드가 GPIO(LED)에 동시 접근하면 경쟁 상태(Race Condition)와 예측 불가능한 동작이 발생할 수 있다.
* 이를 방지하기 위해 장치 제어는 '단일 장치 제어 워커' 하나가 독점 처리하도록 하고, 외부 명령은 'Queue(대기열)'를 통해 전달한다.
* **모드 정책(Lock 보호):** 
  * **AUTO 모드:** 설정된 온도 임계값 등 자동 규칙에 의해서만 LED가 결정되며, 브라우저의 원격 제어 명령은 거부된다.
  * **MANUAL 모드:** 자동 제어 규칙은 일시 중지되며, 브라우저의 버튼 명령을 처리한다.

### 2.6 임베디드 웹 서비스의 3대 안전 설계 (보안·실패·복구)
* **보안 방어:** 개발 서버(Flask `app.run`의 `0.0.0.0` 바인딩)는 공인 인터넷에 그대로 노출되면 위험하므로 사설 네트워크(LAN) 환경 내부에서만 접근하도록 통제한다. 또한, 사용자의 입력값(JSON 상태값, DB 쿼리 limit 범위)에 대해 화이트리스트 기반의 유효성 검증을 필수로 수행해야 한다.
* **실패 및 예외 처리:** 브라우저 fetch 오류, 서버 내부 에러, 장치 Queue 포화 등의 장애 상황을 세분화하여 처리한다. 과도한 제어 요청이 오면 뻗지 않고 `503`이나 `409` 상태 코드 등으로 요청을 즉각 거절(방어)한다.
* **자동 복구:** 통신 장애가 언제든 일어날 수 있음을 전제로, 네트워크 연결이 끊기거나 서버가 잠시 중단되더라도 클라이언트의 주기적인 폴링 재시도를 통해 서버 복구 시 화면도 스스로 정상화되도록 설계한다.

## 3. [1차시 실습] 웹 서버와 REST API 구축

### 3.1 네트워크 IP 및 대기 포트(5000) 확인
* 라즈베리파이의 터미널에서 네트워크 연결 상태와 할당된 IP 주소를 확인한다.
  * `hostname -I` 및 `ip addr show wlan0` 명령어를 사용하여 무선 LAN(또는 유선) IP 주소를 파악한다.
* `ss -ltnp | grep 5000` 명령어로 5000번 포트의 대기(LISTEN) 상태를 확인한다. 서버 실행 전에는 대기 상태가 표시되지 않는다.
* 같은 네트워크에 연결된 노트북 등 다른 기기에서 `ping 192.168.x.x`로 네트워크 도달 여부를 점검하고, `curl` 명령어를 통해 HTTP 통신 가능 여부를 사전 점검한다.

<img width="257" height="20" alt="image" src="https://github.com/user-attachments/assets/668ff736-6ed6-4d2b-a367-42a56cfb54b3" />

> 터미널 IP 확인 및 접속 점검 화면

<img width="787" height="221" alt="image" src="https://github.com/user-attachments/assets/d9857852-9519-4040-8b3c-2d8c1296ec92" />

> 라즈베리파이 IP 확인 명령어 실행 결과 및 노트북 터미널에서 ping, curl을 날려본 결과 화면

---

### 3.2 미션 1: `/health`, `/api/status` 구현 및 localhost 테스트

* **/health 라우팅:** 가장 기본적인 Flask 앱을 생성하고, `GET /health` 요청 시 `{"status": "ok", "service": "embedded-web"}` 형태의 JSON 데이터와 상태 코드 200을 반환하도록 구현한다.
* **/api/status 구현:** 라즈베리파이 장치의 현재 센서 및 LED 상태(`system_state`)를 반환한다. 센서 수집 스레드 등과 자원을 공유하므로 동시성 문제를 방지하기 위해 `threading.Lock`(`state_lock`)을 사용한다. `with state_lock:` 구문 안에서 공유 딕셔너리의 사본(snapshot)을 안전하게 만든 뒤 `jsonify`로 반환한다.
* 구현 완료 후 라즈베리파이 내부 터미널에서 `curl [http://127.0.0.1:5000/api/status](http://127.0.0.1:5000/api/status)`를 호출하여 정상 응답을 확인한다.

```python
# [미션 1] 서버 연결 확인용 API
@app.get("/health")
def health():
    return jsonify(status="ok", service="embedded-web"), 200

# [미션 1] 센서 스냅샷 조회 API
@app.get("/api/status")
def api_status():
    with state_lock:
        snapshot = system_state.copy()
    return jsonify(snapshot), 200

```

<img width="636" height="214" alt="image" src="https://github.com/user-attachments/assets/0b81277f-e3dd-4022-a4a3-5bc5e73f5be3" />


### 3.3 미션 2: 외부 기기(노트북 브라우저/curl) 접속 테스트

* 기본적으로 Flask 개발 서버는 로컬(127.0.0.1) 접속만 허용한다. 외부 기기에서 접속할 수 있도록 메인 실행부에서 `app.run(host="0.0.0.0", port=5000, debug=False)`로 설정하여 모든 인터페이스에서의 수신을 허용한다.
* 같은 Wi-Fi에 연결된 노트북 브라우저 또는 터미널(curl)에서 `http://[라즈베리파이IP]:5000/api/status`로 접속하여 외부 통신이 정상적으로 이루어짐을 확인한다.

```python
if __name__ == "__main__":
    # 0.0.0.0으로 바인딩하여 노트북/스마트폰 등 외부 접속 허용
    app.run(host="0.0.0.0", port=5000, debug=False)

```
<img width="614" height="208" alt="image" src="https://github.com/user-attachments/assets/1457e3a8-67c4-403d-b755-9024c1d68045" />


### 3.4 미션 3: `/api/readings` API 응답과 SQLite 최신 기록 비교

* **DB 조회 API 구현:** `GET /api/readings`를 구현하여 SQLite 데이터베이스에 저장된 센서 최신 기록을 JSON 배열 형식으로 반환한다.
* 트랜잭션 관리를 위해 `with sqlite3.connect("sensors.db")` 구문을 사용하고, 열 이름으로 값을 읽기 위해 `conn.row_factory = sqlite3.Row`를 설정한다.
* `request.args.get("limit")`으로 조회 행 수를 받되, 서버 보호를 위해 `min()` 함수를 사용해 한 번에 최대 100행까지만 반환하도록 상한을 강제한다.
* SQL 인젝션을 막기 위해 매개변수 바인딩(`LIMIT ?`, `(limit,)`) 방식으로 쿼리를 실행한다.


* **비교 검증:** 노트북 터미널에서 `curl -s http://[라즈베리파이IP]:5000/api/readings?limit=5 | python -m json.tool` 명령어를 사용해 응답받은 JSON 데이터를 들여쓰기 형태로 출력한다. 이 결과가 DB 브라우저 프로그램 등으로 직접 조회한 SQLite 최신 5행 레코드와 정확히 일치하는지 교차 확인한다.

```python
# [미션 3] SQLite DB 최근 기록 조회 API
@app.get("/api/readings")
def api_readings():
    # 조회 상한선을 최대 100으로 제한 (기본값 20)
    limit = min(request.args.get("limit", 20, type=int), 100)

    with sqlite3.connect("sensors.db") as conn:
        conn.row_factory = sqlite3.Row
        rows = conn.execute("""
            SELECT timestamp, temperature, humidity, status
            FROM readings
            ORDER BY timestamp DESC
            LIMIT ?
        """, (limit,)).fetchall()
        
    return jsonify([dict(row) for row in rows])

```

<img width="627" height="64" alt="image" src="https://github.com/user-attachments/assets/cde426bb-6ec1-4cab-8ba5-c10a4d2d3b93" />

<img width="565" height="169" alt="image" src="https://github.com/user-attachments/assets/724c3126-9893-4308-a9e7-053f905060d7" />

---

### 4.1 대시보드 화면(GET /) 반환 및 상태 폴링(Polling) 구현

* Flask 코드(`app.py`)에 `@app.get("/")` 라우트를 추가하여 클라이언트가 루트 주소 접속 시 `render_template("index.html")`을 통해 대시보드 화면을 반환하도록 설정한다.
* `index.html`에는 온도, 습도, 센서 상태, 갱신 시각을 표시할 태그와 `id` 속성을 정의하고, 제어를 위한 LED 버튼(`data-state`)을 배치한다.
* 프론트엔드 동작을 위해 `dashboard.js`에서 비동기 함수인 `async/await` 문법과 `fetch("/api/status")`를 사용하여 서버의 상태 데이터를 가져온 뒤, `querySelector`를 통해 화면(DOM)의 텍스트 값을 역동적으로 갱신한다.
* 다수의 웹 요청이 중복되어 쌓이지 않도록, 이전 조회가 완전히 끝난 후 `window.setTimeout`을 활용해 2초마다 다음 조회를 시작하는 고정 주기 폴링(Polling) 구조로 구현한다.

```python
# app.py (라우팅 코드)
@app.get("/")
def dashboard():
    return render_template("index.html")

```

```html
<!-- templates/index.html (대시보드 뼈대) -->
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <title>Raspberry Pi 환경 모니터</title>
</head>
<body>
    <main>
        <h1>Raspberry Pi 환경 모니터</h1>
        <p>온도: <strong id="temperature">--</strong> °C</p>
        <p>습도: <strong id="humidity">--</strong> %</p>
        <p>센서: <span id="sensor-status">INIT</span></p>
        <p>갱신: <time id="updated-at">--</time></p>
        <button data-state="on">LED ON</button>
        <button data-state="off">LED OFF</button>
        <p id="message" aria-live="polite"></p>
    </main>
    <script src="/static/dashboard.js"></script>
</body>
</html>

```

```javascript
// static/dashboard.js (상태 갱신 및 폴링 코드)
function showMessage(msg) {
    document.querySelector("#message").textContent = msg;
}

// 서버 상태를 비동기로 조회
async function refreshStatus() {
    try {
        const response = await fetch("/api/status", { cache: "no-store" });
        if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
        }
        const data = await response.json();
        
        // 화면 글씨 (DOM) 업데이트
        document.querySelector("#temperature").textContent = data.temperature ?? "--";
        document.querySelector("#humidity").textContent = data.humidity ?? "--";
        document.querySelector("#sensor-status").textContent = data.sensor_status;
        document.querySelector("#updated-at").textContent = data.updated_at ?? "--";
    } catch (error) {
        showMessage("연결 오류: " + error.message);
    }
}

// 2초마다 무한 반복(폴링)
async function poll() {
    await refreshStatus();
    window.setTimeout(poll, 2000);
}

poll();

```

<img width="767" height="478" alt="image" src="https://github.com/user-attachments/assets/fdd21d00-937f-4384-bd9a-3235e95ca7fe" />> 


### 4.2 LED 제어 API(POST `/api/led`) 입력 검증 및 Queue 연동
* 클라이언트의 제어 명령을 수신하기 위해 `POST /api/led` 라우트를 구현한다.
* 수신된 JSON 본문에서 `state` 값을 추출한 뒤, 허용 목록(화이트리스트) 기반 입력값 검증을 수행한다. `on`이나 `off` 이외의 잘못된 값(예: `blink`)이 들어오면 상태 코드 `400 Bad Request`를 반환하고 즉시 거절한다.
* 유효한 명령일 경우 딕셔너리(`SET_LED`) 형태로 명령 객체를 만들어 `command_queue.put`을 통해 백그라운드 장치 워커의 대기열에 넣고, 접수 완료를 뜻하는 `202 Accepted`를 클라이언트에 응답한다.

`app.py` (메인 웹 서버 및 API 라우팅)

```python
from flask import Flask, jsonify, request, render_template, g
from threading import Lock
import sqlite3
import threading
from queue import Queue, Full
import logging
from time import monotonic
from device_worker import hardware_worker

# 로깅 설정 (터미널에 접속 기록 남기기)
logging.basicConfig(level=logging.INFO)

app = Flask(__name__)
state_lock = Lock()

# 시스템 초기 상태 (공유 상태)
system_state = {
    "temperature": None,
    "humidity": None,
    "sensor_status": "INIT",
    "led_state": "off",
    "updated_at": None,
    "mode": "MANUAL"
}

# 제어 명령 대기열 (최대 10개)
command_queue = Queue(maxsize=10)

# 백그라운드 하드웨어 제어 스레드 실행
worker_thread = threading.Thread(
    target=hardware_worker, 
    args=(command_queue, system_state, state_lock), 
    daemon=True
)
worker_thread.start()

# --- [로깅 훅 (요청/응답 시간 측정)] ---
@app.before_request
def start_timer():
    g.started = monotonic()

@app.after_request
def log_request(response):
    elapsed_ms = (monotonic() - g.started) * 1000
    logging.info("%s %s %s %.1fms", request.method, request.path, response.status_code, elapsed_ms)
    return response

# --- [API 라우팅] ---
@app.get("/")
def dashboard():
    return render_template("index.html")

@app.get("/health")
def health():
    return jsonify(status="ok", service="embedded-web"), 200

@app.get("/api/status")
def api_status():
    with state_lock:
        snapshot = system_state.copy()
    return jsonify(snapshot), 200

@app.get("/api/readings")
def api_readings():
    limit = min(request.args.get("limit", 20, type=int), 100)
    with sqlite3.connect("sensors.db") as conn:
        conn.row_factory = sqlite3.Row
        rows = conn.execute("""
            SELECT timestamp, temperature, humidity, status
            FROM readings
            ORDER BY timestamp DESC
            LIMIT ?
        """, (limit,)).fetchall()
    return jsonify([dict(row) for row in rows])

@app.post("/api/led")
def api_led():
    body = request.get_json(silent=True) or {}
    state = body.get("state")
    
    if state not in {"on", "off"}:
        return jsonify(error="state must be on or off"), 400
        
    with state_lock:
        snapshot = system_state.copy()
        
    if snapshot["mode"] != "MANUAL":
        return jsonify(error="manual mode required"), 409
        
    command = {
        "type": "SET_LED",
        "state": state,
        "source": "browser"
    }
    
    try:
        command_queue.put(command, timeout=0.2)
        return jsonify(accepted=True), 202
    except Full:
        return jsonify(error="command queue full"), 503

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000, debug=False)

```

`device_worker.py` (실제 LED 하드웨어 제어)

```python
import time
from gpiozero import LED

def hardware_worker(command_queue, system_state, state_lock):
    led = LED(17) # GPIO 17번 핀 (LED)
    
    while True:
        command = command_queue.get()
        if command is None:
            break
            
        if command.get("type") == "SET_LED":
            state = command["state"]
            
            if state == "on":
                led.on()
            elif state == "off":
                led.off()
                
            with state_lock:
                system_state["led_state"] = state
                system_state["updated_at"] = time.strftime("%Y-%m-%dT%H:%M:%S+09:00")
                
        command_queue.task_done()

```

`templates/index.html` (대시보드 뼈대)

```html
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <title>Raspberry Pi 환경 모니터</title>
</head>
<body>
    <main>
        <h1>Raspberry Pi 환경 모니터</h1>
        <p>온도: <strong id="temperature">--</strong> °C</p>
        <p>습도: <strong id="humidity">--</strong> %</p>
        <p>센서: <span id="sensor-status">INIT</span></p>
        <p>갱신: <time id="updated-at">--</time></p>
        <button data-state="on">LED ON</button>
        <button data-state="off">LED OFF</button>
        <p id="message" aria-live="polite"></p>
    </main>
    <script src="/static/dashboard.js"></script>
</body>
</html>

```

`static/dashboard.js` (화면 데이터 갱신 및 API 호출)

```javascript
function showMessage(msg) {
    document.querySelector("#message").textContent = msg;
}

async function refreshStatus() {
    try {
        const response = await fetch("/api/status", { cache: "no-store" });
        if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
        }
        const data = await response.json();
        
        document.querySelector("#temperature").textContent = data.temperature ?? "--";
        document.querySelector("#humidity").textContent = data.humidity ?? "--";
        document.querySelector("#sensor-status").textContent = data.sensor_status;
        document.querySelector("#updated-at").textContent = data.updated_at ?? "--";
    } catch (error) {
        showMessage("연결 오류: " + error.message);
    }
}

async function poll() {
    await refreshStatus();
    window.setTimeout(poll, 2000);
}

async function setLed(state) {
    try {
        const response = await fetch("/api/led", {
            method: "POST",
            headers: {"Content-Type": "application/json"},
            body: JSON.stringify({state})
        });
        const result = await response.json();
        
        if (!response.ok) {
            throw new Error(result.error ?? "request failed");
        }
        
        showMessage("명령 접수: " + state);
        await refreshStatus();
    } catch (error) {
        showMessage("제어 실패: " + error.message);
    }
}

document.querySelectorAll("[data-state]").forEach(button => {
    button.addEventListener("click", () => {
        setLed(button.dataset.state);
    });
});

poll();

```

### 4.3 원격 제어 시연 (MANUAL 모드에서의 작동 결과)
* 자바스크립트 코드에서 `[data-state]` 속성을 가진 LED 버튼에 클릭 이벤트를 연결하고, 클릭 시 `setLed(state)` 함수가 실행되어 `POST` 방식으로 서버에 제어 JSON 문자열을 전송하도록 구성한다.
* 원격 제어 명령이 충돌 없이 작동하도록 시스템 상태를 'MANUAL' 모드로 맞춘 후, 대시보드에서 브라우저 버튼(LED ON / OFF)을 클릭한다.
* 명령이 API 서버와 Queue를 거쳐 장치 제어 워커에 도달하면, 라즈베리파이의 GPIO17 핀 제어로 이어져 실제 LED가 켜지고 꺼진다. 명령 전송 직후 다음 폴링 주기에 의해 화면상의 상태도 일치하게 갱신된다.

<img width="655" height="652" alt="image" src="https://github.com/user-attachments/assets/be51d427-7b95-4b48-b2bc-98da9a16939b" />
<img width="374" height="268" alt="image" src="https://github.com/user-attachments/assets/4d43d7e5-05bd-44e1-985e-e3b4d1fea919" />


### 4.4 시스템 관찰 기능(요청 로그 기록)
* 시스템 문제 발생 시 추적을 돕기 위해 최소한의 핵심 정보를 남기는 로깅 기능을 서버 코드에 추가한다.
* `@app.before_request`를 사용해 단조 시계(`monotonic`)로 요청이 들어온 시작 시각을 기록한다.
* `@app.after_request`에서 처리 완료 시각의 차이(경과 밀리초)를 계산하고, 파이썬 내장 `logging` 모듈을 사용하여 요청 메서드, 경로, 응답 상태 코드, 소요 시간을 콘솔에 출력(`INFO` 레벨)하도록 설정한다.

<img width="558" height="122" alt="image" src="https://github.com/user-attachments/assets/28d719f6-9481-46cc-9ce7-adf46462d4bb" />


### 4.5 장애 시험 및 자동 복구 (큐 가득 참, 모드 충돌, 서버 중단)
* 네트워크 서비스의 신뢰성을 확인하기 위해 세 가지 상황을 의도적으로 발생시켜 서버 방어와 복구 로직을 점검한다.
  1. **모드 충돌 (409 Conflict):** AUTO 모드일 때 외부에서 수동 제어명령(POST)을 요청하면, 서버가 모드 정책 불일치를 확인하고 `409` 상태 코드를 반환하며 방어한다.
  2. **대기열 공간 부족 (503 Service Unavailable):** 과도한 제어 요청으로 `command_queue`가 가득 차서 `Full` 예외가 발생할 경우, 서버가 중단되지 않고 `503` 에러를 반환하여 안전하게 요쳥을 무시한다.
  3. **서버 중단 및 자동 복구:** Flask 서버의 실행을 강제로 중단하면 브라우저의 `fetch` 통신이 실패하며 예외(Catch)가 발생해 화면 하단에 연결 오류 메시지가 표시된다. 이후 다시 서버를 켜면, 별도의 새로고침 없이 2초 주기의 백그라운드 폴링이 작동하여 화면 갱신이 원래대로 자동 복구됨을 확인한다.

<img width="363" height="254" alt="image" src="https://github.com/user-attachments/assets/18f86a81-6762-46c9-b082-54fd6e3ec6de" />
<img width="350" height="235" alt="image" src="https://github.com/user-attachments/assets/173024f3-db56-4b4d-8f35-9ad924562f19" />

> 장애 상황 발생 응답 메시지 및 서버 복구 확인 화면 

<img width="356" height="256" alt="image" src="https://github.com/user-attachments/assets/1dd5086d-6109-477a-b800-2769ce3f5d9a" />
<img width="330" height="32" alt="image" src="https://github.com/user-attachments/assets/f32bf918-dd2f-457e-98ee-5c1d6ee58f61" />

> 409 에러 응답 코드 발생 캡처 -> 서버 재가동 후 데이터 갱신 완료 화면


## 5. 안전한 원격 LED 제어와 모드 충돌·예외 처리

### 5.1 AUTO / MANUAL 제어 모드 정책과 단일 워커 아비트레이션
* 원격 제어 환경에서는 다수의 웹 요청 스레드와 기기 내부의 자동 제어 스레드가 동시에 GPIO 핀에 접근할 위험이 있다. 여러 스레드가 하드웨어를 동시 제어하면 경쟁 상태(Race Condition)가 발생하여 장치 오작동이 일어난다.
* 이를 방지하기 위해 LED 하드웨어 제어는 오직 '단일 워커 스레드(`device_worker.py`)' 하나가 전담(아비트레이션)하도록 설계한다. 웹 서버는 직접 핀을 제어하지 않고 큐(Queue)에 명령서만 넣는 방식으로 역할을 분리한다.
* 또한, 제어 모드를 분리하여 권한 충돌을 막는다. 
  * **AUTO 모드:** 온도 등의 임계값 규칙이 LED를 결정하며 브라우저의 원격 제어는 거부된다.
  * **MANUAL 모드:** 자동 제어 규칙은 일시 중지되고 브라우저의 제어 명령이 실행된다.

### 5.2 [실습] 입력값 화이트리스트 검증 및 제어 Queue 연동 (`/api/led`)

* 클라이언트의 명령을 수신하는 `POST /api/led` 라우트를 구현한다.
* 보안을 위해 클라이언트가 보낸 JSON 본문의 `state` 값을 추출한 뒤, 허용 목록(`"on"`, `"off"`)에 포함되는지 확인하는 화이트리스트 검증을 가장 먼저 수행한다. 허용되지 않은 값(예: `"blink"`)일 경우 `400 Bad Request`를 반환하여 입구에서 차단한다.
* 검증을 통과한 유효한 명령은 딕셔너리(`SET_LED`)로 포장되어 `command_queue.put`을 통해 백그라운드 대기열에 들어가며, 클라이언트에게는 즉시 `202 Accepted`(접수 완료)를 반환하는 비동기 구조로 동작한다.

```python
# app.py 내부 제어 요청 처리 로직 (입력 검증 및 Queue 연동)
@app.post("/api/led")
def api_led():
    body = request.get_json(silent=True) or {}
    state = body.get("state")
    
    # 화이트리스트 기반 입력값 검증
    if state not in {"on", "off"}:
        return jsonify(error="state must be on or off"), 400
        
    with state_lock:
        snapshot = system_state.copy()
        
    # (모드 검증 로직은 5.3 참조)
    if snapshot["mode"] != "MANUAL":
        return jsonify(error="manual mode required"), 409
        
    # 명령 객체 생성
    command = {
        "type": "SET_LED",
        "state": state,
        "source": "browser"
    }
    
    # Queue 투입 및 접수 완료 응답
    try:
        command_queue.put(command, timeout=0.2)
        return jsonify(accepted=True), 202
    except Full:
        return jsonify(error="command queue full"), 503

```

### 5.3 [실습] 모드 충돌(409) 및 Queue 포화(503) 방어 코드 고도화

* 악의적이거나 과도한 요청으로부터 서버를 보호하기 위해 예외 처리(방어 코드)를 추가한다.
* **모드 충돌 방어:** 명령을 큐에 넣기 전, 현재 상태의 `mode`가 `MANUAL`인지 확인한다. 만약 `AUTO` 모드라면 명령을 거부하고 `409 Conflict` 상태 코드를 반환한다.
* **큐 포화 방어:** 큐의 최대 크기(maxsize)가 가득 차서 더 이상 명령을 수용할 수 없을 때 발생하는 `Full` 예외를 `try-except`문으로 잡아내어, 서버 다운을 막고 `503 Service Unavailable` 상태 코드로 응답한다.

```mermaid
flowchart TD
    A["LED ON / OFF 버튼 클릭"] --> B["POST /api/led"]
    B --> C{"입력값이 on 또는 off인가?"}

    C -->|아니오| D["400 Bad Request"]
    C -->|예| E{"MANUAL 모드인가?"}

    E -->|아니오| F["409 Conflict"]
    E -->|예| G["SET_LED 명령 객체 생성"]

    G --> H{"Queue 등록 성공 여부"}

    H -->|실패| I["503 Service Unavailable"]
    H -->|성공| J["명령 대기열 등록 완료"]

    J --> K["202 Accepted 응답"]
    J --> L["장치 워커가 명령 추출"]

    L --> M["GPIO17 LED 제어"]
    M --> N["Lock 획득 및 공유 상태 갱신"]
    N --> O["task_done 및 다음 명령 대기"]

    classDef error fill:#ffe4e4,stroke:#d77b7b,color:#333
    classDef success fill:#e3f5e7,stroke:#75aa83,color:#333

    class D,F,I error
    class K success
```

> 입력값 검증, 모드 충돌 방어 및 Queue 기반 비동기 LED 제어 흐름

### 5.4 [실습] 브라우저 제어 버튼 이벤트 연결 및 명령 전송

* 프론트엔드(`dashboard.js`)에서 사용자가 대시보드의 `LED ON`, `LED OFF` 버튼을 클릭할 때 작동하는 이벤트를 구현한다.
* `setLed(state)` 함수를 정의하여 `fetch`를 통해 서버의 `/api/led` 경로로 `POST` 요청(JSON 데이터)을 전송한다.
* 요청 결과가 성공(`200~299`)이면 화면 하단에 명령 접수 메시지를 띄우고, 즉시 `refreshStatus()`를 호출하여 변경된 상태를 대시보드 화면에 바로 반영한다.

```javascript
// static/dashboard.js 내부 제어 명령 전송 및 이벤트 연결 로직
async function setLed(state) {
    try {
        const response = await fetch("/api/led", {
            method: "POST",
            headers: {"Content-Type": "application/json"},
            body: JSON.stringify({state})
        });
        const result = await response.json();
        
        // 서버가 400, 409, 503 등의 에러를 반환했을 때 예외 발생
        if (!response.ok) {
            throw new Error(result.error ?? "request failed");
        }
        
        // 정상 접수 시 메시지 출력 후 화면 즉시 갱신
        showMessage("명령 접수: " + state);
        await refreshStatus();
    } catch (error) {
        showMessage("제어 실패: " + error.message);
    }
}

// HTML의 모든 data-state 속성 버튼에 클릭 이벤트 부착
document.querySelectorAll("[data-state]").forEach(button => {
    button.addEventListener("click", () => {
        setLed(button.dataset.state);
    });
});

```

## 6. 시스템 관찰 가능성(로깅), 보안 경계 및 코드 점검

### 6.1 [실습] 요청 처리 시간 측정 및 구조화 로깅 구현
* 시스템에 문제가 발생했을 때 원인을 추적(디버깅)하려면 최소한의 핵심 정보가 담긴 로그(Log)가 필요하다.
* Flask의 요청 전후 훅(Hook)인 `@app.before_request`와 `@app.after_request`를 활용하여 모든 HTTP 요청의 처리 과정을 기록한다.
* 파이썬의 단조 시계(`time.monotonic()`)를 사용해 요청이 들어온 순간의 시각을 `g.started`에 저장하고, 응답이 나갈 때 경과 시간(ms)을 계산한다. 이후 `logging` 모듈을 통해 요청 메서드, 경로, 상태 코드, 소요 시간을 터미널에 출력한다.

```python
# app.py 내부 로깅 설정 및 시간 측정 훅(Hook) 구현 코드
import logging
from time import monotonic
from flask import g

# 터미널에 접속 기록을 남기기 위한 INFO 레벨 설정
logging.basicConfig(level=logging.INFO)

@app.before_request
def start_timer():
    # 요청 처리 시작 전 시각 기록
    g.started = monotonic()

@app.after_request
def log_request(response):
    # 밀리초(ms) 단위로 소요 시간 계산
    elapsed_ms = (monotonic() - g.started) * 1000
    logging.info("%s %s %s %.1fms", request.method, request.path, response.status_code, elapsed_ms)
    return response
```

<img width="515" height="31" alt="image" src="https://github.com/user-attachments/assets/0cff62a7-14bc-4f6b-bda0-3aeaa0e2a168" />

> 로깅 훅(Hook) 구현 코드 및 터미널 로그 출력(`INFO:root:GET /api/status 200...`) 화면

### 6.2 임베디드 웹 서비스의 보안 경계와 운영 원칙
* **사설 네트워크(LAN) 전용 운영:** Flask 서버 실행 시 `host="0.0.0.0"`으로 설정하면 기기의 모든 IP 접속을 허용하게 된다. 만약 라즈베리파이가 공인 인터넷에 다이렉트로 연결되어 있다면 외부 해커에게 통제권이 넘어갈 위험이 매우 크므로, 반드시 사설 공유기(라우터) 내부 네트워크에서만 동작하도록 제한해야 한다.
* **디버그 모드 비활성화 (`debug=False`):** `debug=True` 상태에서 에러가 발생하면 클라이언트 화면에 파이썬 소스 코드나 환경 변수(비밀키 등)가 그대로 노출된다. 실서비스 배포 시에는 반드시 `debug=False`로 설정해야 한다.
* **명령 실행 및 SQL 삽입 방어:** `os.system`이나 `subprocess` 등을 통한 임의의 쉘 명령 실행을 금지하고, 데이터베이스 접근 시에는 플레이스홀더(`?`)를 이용한 파라미터화 쿼리를 사용하여 SQL 인젝션 공격을 막는다.
* **운영 환경 배포 고려사항:** Flask에 내장된 개발용 서버는 처리 성능과 보안에 한계가 있다. 실제 운영 환경에서는 Nginx 같은 역방향 프록시(Reverse Proxy)와 WSGI 서버(Gunicorn 등)를 연동하고, HTTPS 인증서를 적용하여 암호화 통신을 구성해야 한다.

### 6.3 웹 코드(AI 생성 코드 포함) 3대 필수 점검 체크리스트 확인
실습에서 작성한 전체 시스템 코드에 대하여 다음 3가지 핵심 안전 설계가 제대로 적용되었는지 자체 점검을 수행했다.

1. **입력 검증 (Input Validation):**
   * 클라이언트가 보내는 JSON 본문의 `state` 값이 화이트리스트(`"on"`, `"off"`)에 있는지 엄격히 검사한다.
   * DB 조회 시 `limit` 파라미터가 과도하게 큰 값으로 들어오는 것을 막기 위해 `min(..., 100)`으로 최대 상한을 서버 측에서 강제 통제한다.
2. **동시성 처리 (Concurrency):**
   * 공유 자원인 `system_state`에 여러 스레드가 동시 접근할 때 데이터가 꼬이지 않도록 `Lock`을 걸어 스냅샷을 뜬다.
   * SQLite 객체는 스레드 간 공유가 위험하므로, 각 HTTP 요청 라우트 안에서 `with sqlite3.connect()`를 사용해 독립적으로 연결하고 닫는다.
   * 물리적 장치인 GPIO(LED)는 여러 요청이 동시에 제어하지 못하도록, 단일 장치 워커와 `Queue`를 이용해 한 번에 한 명씩(순차적으로) 실행되도록 설계했다.
3. **보안 및 오류 처리 (Security & Error):**
   * `app.run`에서 `debug=False`를 적용했다.
   * 잘못된 입력, 모드 충돌, 큐 포화 상태 등에 대해 서버가 다운되지 않고 각각 `400`, `409`, `503`과 같이 명확한 HTTP 에러 상태 코드와 JSON 에러 메시지를 반환하도록 예외 처리를 완료했다.

## 7. 통합 시연, 장애 복구 시험 및 3각 교차 검증 (실행 증거)

### 7.1 정상 동작 시연 및 3각 교차 검증 (API · 화면 · 장치 증거 비교)
어긋남 없는 IoT 시스템을 보장하기 위해 프론트엔드(UI), 네트워크/DB(API), 물리적 하드웨어(장치) 세 가지 관점에서 일치 여부를 교차 검증한다.

* **화면 증거 (사용자 UI 관점):**
  * 브라우저 대시보드에 접속하여 온도, 습도, 갱신 시각 및 단위(°C, %)가 2초 주기로 정상 갱신됨을 확인한다.
  * MANUAL 모드 상태에서 화면의 LED ON / OFF 버튼 클릭 시 올바른 명령 접수 메시지가 표시되는지 확인한다.
* **API 증거 (네트워크/데이터 관점):**
  * 터미널에서 `curl` 명령어를 통해 조회(`GET`) 및 제어(`POST`) 요청을 보냈을 때 정상 상태 코드(`200 OK`, `202 Accepted`)와 JSON 데이터가 반환되는지 확인한다.
  * API로 수신한 센서 데이터가 SQLite `sensors.db`에 저장된 최신 기록 정보와 정확히 일치함을 증명한다.
* **장치 증거 (물리적 하드웨어 관점):**
  * 서버에서 제어 명령을 Queue로 넘긴 후 백그라운드 워커가 이를 처리하는 과정을 점검한다.
  * 시스템 상태 딕셔너리의 최종 `led_state` 값이 변경됨과 동시에, 라즈베리파이 GPIO17 핀에 연결된 실제 물리적 LED의 점등/소등 상태가 똑같이 일치하는지 검증한다.

<3각 교차 검증 실행 증거>

<img width="1279" height="799" alt="image" src="https://github.com/user-attachments/assets/11bc284d-dfe5-48b6-99e7-68a390219538" />

① 2초 갱신 및 제어 성공 대시보드 화면캡처 

<img width="515" height="31" alt="image" src="https://github.com/user-attachments/assets/0cff62a7-14bc-4f6b-bda0-3aeaa0e2a168" />

② curl 응답 로그 캡처 

<img width="655" height="652" alt="image" src="https://github.com/user-attachments/assets/be51d427-7b95-4b48-b2bc-98da9a16939b" />

③ 실제 라즈베리파이의 켜진 LED 사진

### 7.2 장애 상황 재현 및 자동 복구 테스트
시스템에 구축한 방어 로직과 자동 복구 기능이 실제 장애 상황에서 올바르게 작동하는지 3가지 시나리오로 시험한다.

* **시나리오 1 (잘못된 입력 처리 - 400 Bad Request):**
  * 클라이언트(POST 요청)에서 허용된 `on`, `off` 값이 아닌 이상한 값(예: `{"state": "blink"}`)을 강제로 전송한다.
  * 서버의 화이트리스트 검증에 막혀 `400 Bad Request` 에러 상태 코드와 함께 잘못된 입력이라는 응답 메시지가 반환됨을 확인한다.
* **시나리오 2 (모드 권한 충돌 - 409 Conflict):**
  * 장치의 시스템 상태가 자동 제어 전용인 `AUTO` 모드로 설정된 상황을 가정한다.
  * 대시보드에서 수동으로 LED 제어 버튼을 눌러 원격 제어를 시도했을 때, 서버가 정책 위반을 감지하고 `409 Conflict` 코드로 요청을 즉시 거절함을 확인한다.
* **시나리오 3 (서버 일시 중단 및 폴링 자동 복구):**
  * 라즈베리파이에서 동작 중인 Flask 서버 프로세스(`app.py`)를 임의로 중단(Ctrl+C)시킨다.
  * 브라우저의 비동기 `fetch`가 통신에 실패하여, 대시보드 화면 하단에 '연결 오류' 메시지가 올바르게 출력되는지 확인한다.
  * 다시 Flask 서버를 재가동한다. 이때 브라우저에서 '새로고침(F5)'을 누르지 않더라도, `dashboard.js`에 구현된 2초 주기 폴링(Polling)이 스스로 서버와 재연결하여 최신 데이터를 받아오고 에러 화면이 정상 갱신 상태로 자동 복구됨을 확인한다.

```mermaid
flowchart TD
    A["대시보드 실행"] --> B["GET /api/status"]
    B --> C{"서버 응답 성공 여부"}

    C -->|실패| D["fetch 오류 또는 HTTP 오류"]
    D --> E["연결 오류 메시지 출력"]
    E --> F["폴링 동작 유지"]
    F --> G["2초 대기"]
    G --> B

    C -->|성공| H["JSON 데이터 수신"]
    H --> I["온도 / 습도 / 센서 상태 갱신"]
    I --> J["정상적인 데이터 조회"]
    J --> G

    classDef error fill:#ffe4e4,stroke:#d77b7b,color:#333
    classDef success fill:#e3f5e7,stroke:#75aa83,color:#333

    class D,E error
    class H,I,J success
```

> 서버 중단 시 폴링 유지 및 서버 재가동 후 자동 복구 과정

> 장애 재현 및 복구 결과 캡처 

<img width="795" height="31" alt="image" src="https://github.com/user-attachments/assets/0e31c53f-21c5-4550-ac41-7daeb6317c52" />

> 400 입력 에러 응답

<img width="468" height="36" alt="image" src="https://github.com/user-attachments/assets/6c16bde9-e398-44b9-9168-3c39da523ad4" />

> 409 모드 충돌 응답 화면

<img width="341" height="257" alt="image" src="https://github.com/user-attachments/assets/1a67cead-c09c-4f12-abd9-5a3a2a33ffbe" />

> 서버 중단 시 발생한 대시보드 오류 화면

<img width="325" height="217" alt="image" src="https://github.com/user-attachments/assets/f7884049-67e5-4d82-b4a9-8f77b43a5a0f" />

> 서버 재가동 후 정상 복구된 대시보드 화면 캡처

## 8. 1차시 형성평가 질문 및 답변

**질문 1. IP 주소와 포트 번호가 각각 식별하는 것은 무엇인가?**
* **IP 주소:** 네트워크 상에서 기기(컴퓨터, 라즈베리파이 서버 등) 자체의 위치를 식별하고 찾아가는 데 사용된다.
* **포트 번호:** 목적지 기기 안에서 실행 중인 여러 프로그램(프로세스/서비스) 중 통신을 담당할 특정 웹 서버(Flask 등)를 식별하는 데 사용된다.

**질문 2. GET /api/status의 요청과 응답에는 무엇이 포함되는가?**
* **요청(Request):** 자원을 조회하겠다는 HTTP 메서드(`GET`), 자원의 경로(`/api/status`), 호스트 정보(`Host`), 그리고 수용 가능한 데이터 타입(`Accept`) 헤더가 포함되며, 조회 목적이므로 본문(Body)은 비어 있다.
* **응답(Response):** 요청 처리 결과인 상태 코드(`200 OK`), 데이터 형식(`Content-Type: application/json`) 헤더, 그리고 실제 센서 및 장치 상태를 담은 JSON 본문(Body) 데이터가 포함된다.

**질문 3. 200, 202, 400, 500은 어떤 상황을 뜻하는가?**
* **200 (OK):** 클라이언트의 요청이 성공적으로 처리되어 정상적인 데이터 응답을 반환한 상황이다. (단순 조회 성공)
* **202 (Accepted):** 클라이언트의 제어 요청이 정상적으로 유효성 검증을 통과하여 큐(Queue)에 접수되었으나, 실제 백그라운드 워커에 의한 하드웨어 처리는 아직 진행 중인(비동기) 상황이다.
* **400 (Bad Request):** 클라이언트가 보낸 입력값(예: state="blink")이나 데이터 형식이 잘못되어 서버가 처리할 수 없는 사용자 측 오류 상황이다.
* **500 (Internal Server Error):** 서버 내부의 로직 오류, 예외 발생 등으로 인해 정상적으로 요청을 처리하지 못한 서버 측 사고 상황이다.

## 9. [제출 항목] API 계약 명세서

웹 서버와 클라이언트가 데이터를 주고받기 위해 약속한 자원의 이름(명사 중심), JSON 데이터 계약, 오류 상태 코드 설계 표

| 자원 이름 (경로) | HTTP 메서드 | 요청 파라미터 / 본문 | 정상 응답 JSON 및 상태 코드 | 발생 가능한 오류 (상태 코드) |
| --- | --- | --- | --- | --- |
| `/health` | **GET** | (없음) | `{"status": "ok", "service": "embedded-web"}` <br>**[200 OK]** | (없음) |
| `/api/status` | **GET** | (없음) | `{"temperature": 24.6, "humidity": 51.2, "sensor_status": "OK", "led_state": "off", "updated_at": "...", "mode": "MANUAL"}` <br>**[200 OK]** | 서버 로직 오류 시 <br>**[500]** |
| `/api/readings` | **GET** | **[Query]** `?limit=N` <br>*(기본 20, 최대 100)* | DB의 최신 기록을 담은 JSON 배열 (`[ { timestamp, temperature, humidity, status }, ... ]`) <br>**[200 OK]** | (없음) |
| `/api/led` | **POST** | **[JSON]** <br>`{"state": "on"}` 또는 `{"state": "off"}` | `{"accepted": true}` <br>**[202 Accepted]** | 허용되지 않은 값 입력 <br>**[400 Bad Request]** <br>모드(AUTO) 권한 충돌 <br>**[409 Conflict]** <br>큐 포화 (처리량 초과) <br>**[503 Service Unavailable]** |


