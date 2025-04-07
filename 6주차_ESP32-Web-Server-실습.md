# ESP32 Web Server 실습 강의안 (총 3시간)

---

## 🧭 강의 목표
- ESP32를 활용하여 웹 서버를 만들고, HTML을 통해 데이터를 표시하거나 제어하는 방법을 학습한다.
- 센서 데이터를 웹 페이지에 표시하거나, 버튼을 통해 하드웨어(LED)를 제어하는 웹 인터페이스 구현
- 외부에서도 접속 가능한 ESP32 웹서버 구성 체험

---

## 📚 강의 구성 (2시간 강의 + 1시간 실습)

### 🕐 1교시 (1시간): ESP32 Web Server 기초

#### 1. ESP32 WiFi 모드 이해 (20분)
- STA 모드(Station, Client)
- AP 모드(Access Point)
- Dual 모드 (STA + AP)
- WiFi 연결 시 주의사항: 2.4GHz만 지원

#### 2. Web Server 기본 구조와 흐름 (20분)
- 클라이언트 → 서버 요청 흐름
- HTML 페이지 제공 방법
- IP 확인 및 접속 방식

#### 3. Hello WebServer 실습 코드 설명 (20분)
```cpp
#include <WiFi.h>
#include <WebServer.h>

const char* ssid = "your_SSID";
const char* password = "your_PASSWORD";

WebServer server(80);

void handleRoot() {
  server.send(200, "text/plain", "Hello from ESP32!");
}

void setup() {
  Serial.begin(115200);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500); Serial.print(".");
  }
  Serial.println(WiFi.localIP());
  server.on("/", handleRoot);
  server.begin();
}

void loop() {
  server.handleClient();
}

다음은 업로드하신 `챕터5.Web Server.pdf` 자료를 바탕으로 구성한 **ESP32 Web Server 강의안**입니다.  
총 **3시간 분량**으로, **2시간 강의 + 1시간 실습**을 기준으로 설계하였으며, `Markdown` 형식으로 제공드립니다.

---

```markdown
# ESP32 Web Server 실습 강의안 (총 3시간)

---

## 🧭 강의 목표
- ESP32를 활용하여 웹 서버를 만들고, HTML을 통해 데이터를 표시하거나 제어하는 방법을 학습한다.
- 센서 데이터를 웹 페이지에 표시하거나, 버튼을 통해 하드웨어(LED)를 제어하는 웹 인터페이스 구현
- 외부에서도 접속 가능한 ESP32 웹서버 구성 체험

---

## 📚 강의 구성 (2시간 강의 + 1시간 실습)

### 🕐 1교시 (1시간): ESP32 Web Server 기초

#### 1. ESP32 WiFi 모드 이해 (20분)
- STA 모드(Station, Client)
- AP 모드(Access Point)
- Dual 모드 (STA + AP)
- WiFi 연결 시 주의사항: 2.4GHz만 지원

#### 2. Web Server 기본 구조와 흐름 (20분)
- 클라이언트 → 서버 요청 흐름
- HTML 페이지 제공 방법
- IP 확인 및 접속 방식

#### 3. Hello WebServer 실습 코드 설명 (20분)
```cpp
#include <WiFi.h>
#include <WebServer.h>

const char* ssid = "your_SSID";
const char* password = "your_PASSWORD";

WebServer server(80);

void handleRoot() {
  server.send(200, "text/plain", "Hello from ESP32!");
}

void setup() {
  Serial.begin(115200);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500); Serial.print(".");
  }
  Serial.println(WiFi.localIP());
  server.on("/", handleRoot);
  server.begin();
}

void loop() {
  server.handleClient();
}
```

- IP 주소를 시리얼 모니터에서 확인 → 브라우저로 접속 → "Hello from ESP32!" 출력 확인

---

### 🕑 2교시 (1시간): LED 제어 및 센서 데이터 웹 표시

#### 4. LED 제어 웹 서버 (30분)
- AsyncWebServer 라이브러리 설치
- HTML 내 `%STATE%`, `%BUTTON%` 자리표시자 사용
- ON/OFF 버튼에 따라 LED 상태 제어

**핵심 개념:**
- HTML 파일 내 상태에 따른 동적 데이터 삽입
- ESP32 서버에서 값 치환 후 전송

#### 5. DHT11 온습도 표시 웹 서버 (30분)
- DHT11 센서 연결: DHTPin = 18
- Adafruit DHT 라이브러리 설치
- 웹 페이지에 온도/습도 실시간 표시

**핵심 스크립트:**
- 2초마다 `GET /temperature`, `GET /humidity` 요청 → AJAX 응답값으로 HTML 업데이트

---

### 🧪 실습 시간 (1시간)

#### 🛠️ 실습 1: 나만의 HTML 디자인으로 ESP32 웹 서버 만들기 (20분)
- HTML 문구를 변경하여 UI 커스터마이징
- 웹서버의 응답 구조 이해

#### 🛠️ 실습 2: 버튼을 눌러 LED 제어해보기 (20분)
- 버튼 누르면 ON/OFF 상태 전환
- 시리얼 모니터로 상태 출력

#### 🛠️ 실습 3: 외부 접속 체험 (20분)
- [[Ngrok](https://ngrok.com/)](https://ngrok.com) 설치 및 토큰 등록
- `ngrok http 80` 실행 → 제공된 URL을 통해 외부 접속 확인
- 친구에게 URL 공유하여 웹 LED 제어 테스트

---

## 🧾 준비물
- ESP32 DevKit V1 보드
- USB 케이블
- DHT11 온습도 센서 모듈
- 브레드보드 및 점퍼 케이블
- WiFi 연결 환경
- Arduino IDE + 필수 라이브러리 설치:
  - ESPAsyncWebServer
  - DHT sensor library by Adafruit
  - Adafruit Unified Sensor

---

## 📘 마무리 정리 (5분)
- IoT에서 Web Server의 활용성
- HTML/JS + 센서 제어의 융합 가능성
- 다음 단계: REST API, 외부 DB 연동, 앱 연계

---

## 📌 보충 학습 자료
- [[Random Nerd Tutorials – ESP32 Web Server](https://randomnerdtutorials.com/)](https://randomnerdtutorials.com)
- [[Ngrok으로 IoT 장치 외부 노출하기](https://ngrok.com/)](https://ngrok.com)
- [[MDN Web Docs – HTML & JavaScript 기초](https://developer.mozilla.org/)](https://developer.mozilla.org)

```

---

이 자료를 기반으로 PPT, 강의안, 실습지로 변환하거나 분할도 가능합니다. 원하시면 Markdown → PDF 혹은 PPT 변환도 도와드릴게요! 😄  
추가 요청 있으시면 말씀 주세요.