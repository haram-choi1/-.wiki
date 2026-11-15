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
```
<img width="623" height="168" alt="image" src="https://github.com/user-attachments/assets/4ab0c41d-519f-45ff-8035-fe2d9db5a5b6" />

---

<img width="499" height="140" alt="image" src="https://github.com/user-attachments/assets/f238d506-340d-4c31-b2ca-790477294df1" />
