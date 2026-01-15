# IoT Smart Home Automation System

ESP32 기반 스마트 홈 자동화 시스템으로, MQTT 프로토콜을 통해 조명, 온습도, 보안 시스템을 제어합니다.

## 프로젝트 개요

이 프로젝트는 다음과 같은 기능을 제공하는 IoT 스마트 홈 시스템입니다:

- **OTP 인증**: LILYGO 디스플레이를 통한 QR 코드 및 OTP 생성/인증
- **환경 모니터링**: DHT22 센서를 통한 온습도 측정 및 실시간 모니터링
- **조명 제어**: 다중 LED 조명 개별/전체 제어
- **가습기 제어**: 자동/수동 가습기 제어
- **출입문 제어**: 서보 모터를 통한 도어락 제어
- **보안 시스템**: 초음파 센서를 통한 실내 인원 수 감지 및 경고 시스템
- **데이터 시각화**: InfluxDB와 Grafana를 통한 실시간 데이터 모니터링

## 시스템 구성

### 하드웨어 구성

#### 1. ESP32 메인 컨트롤러 ([esp32_teamproject](esp32_teamproject/))
- **기능**: 조명, 온습도, 가습기, 도어락 제어
- **센서/액추에이터**:
  - DHT22 온습도 센서 (GPIO 22)
  - LED 5개 (GPIO 4, 5, 18, 19, 21)
  - 가습기 릴레이 (GPIO 23)
  - 서보 모터 (GPIO 15)

#### 2. LILYGO OTP 디스플레이 ([otp_liliygo](otp_liliygo/))
- **기능**: OTP 생성 및 QR 코드 표시
- **디스플레이**: TFT LCD
- **입력**: 2개의 버튼 (GPIO 1, 2)

#### 3. LILYGO 보안 시스템 ([SECURITY_LILYGO](SECURITY_LILYGO/))
- **기능**: 실내 인원 수 감지 및 경고
- **센서**: 초음파 센서 2개 (GPIO 43/44, 18/17)
- **디스플레이**: TFT LCD

### 소프트웨어 구성

- **웹 서버** ([server.py](server.py)): Python HTTP 서버 (포트 8000)
- **MQTT 브로커**: Mosquitto (포트 1883)
- **데이터베이스**: InfluxDB (포트 8086)
- **시각화**: Grafana (포트 3000)

## 주요 기능

### 1. OTP 인증 시스템
- LILYGO 디스플레이에서 6자리 OTP 생성
- QR 코드 및 숫자로 표시
- 웹 인터페이스를 통한 OTP 검증
- 인증 성공 시 자동으로 도어락 개방

### 2. 환경 모니터링
- 온도 및 습도 실시간 측정 (2초 간격)
- InfluxDB에 데이터 저장
- Grafana 대시보드를 통한 시각화

### 3. 조명 제어
- 5개 방의 개별 조명 제어
- 전체 조명 일괄 제어
- 보안 경고 시 자동 점멸

### 4. 가습기 자동 제어
- 웹 인터페이스를 통한 수동 제어
- 온습도 데이터 기반 자동 제어 가능

### 5. 출입 보안 시스템
- 초음파 센서를 통한 출입 인원 카운팅
- 최대 인원 수 설정 및 초과 시 경고
- 실시간 인원 수 모니터링

## MQTT 토픽 구조

### 구독 토픽 (Subscription)
- `home/lighting/command` - LED 제어 명령
- `home/humidifier/command` - 가습기 제어 명령
- `home/servo/command` - 서보 모터(도어락) 제어
- `home/security/count` - 최대 인원 수 설정
- `home/security/command` - 보안 경고 메시지

### 발행 토픽 (Publishing)
- `home/sensor/data` - 온습도 센서 데이터
- `home/otp` - OTP 데이터
- `home/security/status` - 현재 인원 수 상태
- `home/servo/status` - 서보 모터 상태

## 설치 및 실행

### 필요 환경

#### 하드웨어
- ESP32 개발 보드 (최소 1개)
- LILYGO T-Display 보드 (최소 1개, 권장 2개)
- DHT22 온습도 센서
- 초음파 센서 HC-SR04 (2개)
- 서보 모터 SG90
- LED 5개
- 릴레이 모듈

#### 소프트웨어
- Python 3.x
- PlatformIO IDE (또는 Arduino IDE)
- MQTT 브로커 (Mosquitto)
- InfluxDB
- Grafana

### 설치 단계

#### 1. Python 서버 설정

```bash
# 필요 패키지 설치
pip install paho-mqtt requests

# 서버 실행
python server.py
```

#### 2. ESP32 펌웨어 업로드

각 디렉토리에서 PlatformIO를 사용하여 펌웨어 업로드:

```bash
# ESP32 메인 컨트롤러
cd esp32_teamproject
pio run --target upload

# OTP 디스플레이
cd otp_liliygo
pio run --target upload

# 보안 시스템
cd SECURITY_LILYGO
pio run --target upload
```

#### 3. WiFi 및 MQTT 설정

각 소스 코드 파일에서 다음 설정을 본인의 환경에 맞게 수정:

```cpp
// WiFi 설정
const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

// MQTT 브로커 설정
const char* mqtt_server = "YOUR_MQTT_BROKER_IP";
```

서버 설정 ([server.py](server.py)):

```python
# MQTT 브로커 주소
mqtt_server = "YOUR_MQTT_BROKER_IP"

# InfluxDB 설정
influxdb_url = "http://YOUR_INFLUXDB_IP:8086"
influxdb_token = "YOUR_INFLUXDB_TOKEN"
```

## 웹 인터페이스

서버 실행 후 웹 브라우저에서 접속:

```
http://localhost:8000
```

### 주요 페이지

- `/` - OTP 인증 페이지
- `/home` - 홈 제어 패널
  - 온도/습도 실시간 표시
  - 조명 제어 버튼
  - 가습기 제어 버튼
  - 도어락 제어 버튼
  - 최대 인원 수 설정

## 데모 영상

프로젝트 데모 영상: [iot_otp_teamproject.mp4](iot_otp_teamproject.mp4)

## 프로젝트 구조

```
TeamProject-main/
├── esp32_teamproject/          # ESP32 메인 컨트롤러 펌웨어
│   ├── src/
│   │   └── main.cpp           # 조명, 센서, 가습기, 서보 제어
│   ├── platformio.ini
│   └── .gitignore
├── otp_liliygo/               # LILYGO OTP 디스플레이 펌웨어
│   ├── src/
│   │   └── main.cpp           # OTP 생성 및 QR 코드 표시
│   ├── platformio.ini
│   └── .gitignore
├── SECURITY_LILYGO/           # LILYGO 보안 시스템 펌웨어
│   ├── src/
│   │   └── main.cpp           # 초음파 센서 인원 카운팅
│   ├── platformio.ini
│   └── .gitignore
├── server.py                  # Python 웹 서버 및 MQTT 클라이언트
├── iot_otp_teamproject.mp4   # 데모 영상
└── README.md                  # 프로젝트 문서
```

## 기술 스택

- **마이크로컨트롤러**: ESP32
- **통신 프로토콜**: MQTT, HTTP, WiFi
- **센서**: DHT22, HC-SR04
- **데이터베이스**: InfluxDB
- **시각화**: Grafana
- **웹 서버**: Python HTTP Server
- **라이브러리**:
  - ArduinoJson
  - PubSubClient
  - ESP32Servo
  - TFT_eSPI
  - DHT sensor library

## 개발자

배일훈,어형진,김유진,이인수

## 라이선스

이 프로젝트는 교육 목적으로 제작되었습니다.
