# ESP32 + OLED + NTP 전체 코드 상세 설명

---

## 📚 라이브러리 포함

```cpp
#include <WiFi.h>  // ESP32의 Wi-Fi 기능 사용
#include <time.h>  // 시간 관련 함수 사용 (NTP 동기화)

#include <Adafruit_GFX.h>      // OLED 디스플레이를 위한 그래픽 라이브러리
#include <Adafruit_SSD1306.h>  // SSD1306 OLED 디스플레이 라이브러리
```

* ESP32의 Wi-Fi 연결과 시간 동기화를 위해 `WiFi.h`, `time.h`를 포함한다.
* OLED 화면 출력을 위해 `Adafruit_GFX`와 `Adafruit_SSD1306`를 포함한다.

---

## 🖥️ OLED 객체 초기화

```cpp
Adafruit_SSD1306 display = Adafruit_SSD1306(128, 32, &Wire, -1);
```

* 128x32 픽셀 크기의 OLED 디스플레이 객체를 생성한다.
* I2C 인터페이스를 사용(`Wire`), 리셋 핀은 -1로 설정(사용 안 함).

---

## 🌐 Wi-Fi 및 시간 설정

```cpp
const char* ssid = "Your_SSID";          // Wi-Fi 네트워크 이름
const char* password = "Your_Password";  // Wi-Fi 비밀번호

int GMTOffset = 60 * 60 * 9;  // UTC+9 (한국 표준시)
int daylightOffset = 0;       // 서머타임 오프셋 (한국은 사용 안 함)
```

* 접속할 Wi-Fi의 SSID와 비밀번호를 지정한다.
* 시간대를 한국(UTC+9)으로 설정하고 서머타임은 비활성화한다.

---

## 요일 배열

```cpp
const String weekDays[7] = { "Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat" };
```

* tm 구조체의 `tm_wday` 값(0\~6)을 문자열 요일로 매핑하기 위해 배열을 준비한다.

---

## 🔧 setup() 초기 설정

```cpp
Serial.begin(115200);  // 디버깅용 시리얼 통신 시작
```

* ESP32가 컴퓨터와 시리얼 통신(속도 115200bps)으로 디버깅 메시지를 출력할 수 있게 설정한다.

```cpp
if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
  Serial.println(F("SSD1306 초기화 실패"));
  while (1);
}
```

* OLED 초기화 시 실패하면 오류 메시지를 출력하고 무한 루프로 멈춘다.

```cpp
delay(2000);                  // OLED 초기화 후 잠시 대기
display.clearDisplay();       // OLED 화면 초기화
display.setTextSize(1);       // 텍스트 크기 지정
display.setCursor(0, 0);      // 텍스트 위치 지정
display.setTextColor(WHITE);  // 텍스트 색상 지정
```

* OLED를 초기화하고 글자 크기, 위치, 색상을 설정한다.

```cpp
WiFi.begin(ssid, password);  // Wi-Fi 연결 시작
while (WiFi.status() != WL_CONNECTED) {
  delay(1000);
  Serial.println("Connecting...");
}
Serial.println("Connected to Wi-Fi!");
```

* Wi-Fi 연결을 시도하며 연결 완료 시까지 "Connecting..." 출력 후 "Connected to Wi-Fi!" 출력한다.

```cpp
configTime(GMTOffset, daylightOffset, "pool.ntp.org", "time.nist.gov");
```

* 지정된 NTP 서버에서 현재 시간을 동기화하도록 설정한다.

---

## 🔁 loop() 반복 동작

```cpp
time_t rawtime = time(nullptr);
struct tm* timeinfo = localtime(&rawtime);
```

* 현재 시간을 `time_t` 형식으로 받아오고, 이를 `tm` 구조체(연,월,일,시,분,초 등으로 분리)로 변환한다.

```cpp
Serial.print(timeinfo->tm_mday); ... Serial.println(timeinfo->tm_sec);
```

* 현재 날짜와 시간을 시리얼 모니터에 출력한다.

```cpp
display.clearDisplay();  // OLED 화면 지우기
display.setTextSize(3);  // 시간 표시용 큰 글자
display.setCursor(0, 0);
```

* OLED 화면을 초기화하고 시간 표시용 큰 글자 크기로 설정한다.

### 🕒 시/분/초 출력

```cpp
if (timeinfo->tm_hour < 10) display.print("0");
display.print(timeinfo->tm_hour);
display.print(":");
if (timeinfo->tm_min < 10) display.print("0");
display.print(timeinfo->tm_min);
```

* 시와 분이 한 자리수일 때 앞에 0을 붙여 가독성을 높인다.

```cpp
display.setTextSize(2);
display.setCursor(102, 5);
if (timeinfo->tm_sec < 10) display.print("0");
display.print(timeinfo->tm_sec);
```

* 초는 다른 위치(오른쪽)와 글자 크기로 출력한다.

### 📅 날짜 및 요일 출력

```cpp
display.setTextSize(1);
display.setCursor(0, 25);
display.print(timeinfo->tm_mday);
display.print("/");
display.print(timeinfo->tm_mon + 1);
display.print("/");
display.print(timeinfo->tm_year + 1900);
display.print(" ");
display.print(weekDays[timeinfo->tm_wday]);
```

* 날짜(일/월/년)와 요일을 한 줄로 OLED 하단에 출력한다.

```cpp
display.display();  // OLED에 최종 출력
delay(1000);        // 1초마다 갱신
```

* 변경된 내용을 OLED에 표시하고 1초마다 화면을 갱신한다.

---

## 📌 요약

* Wi-Fi로 연결하여 인터넷 NTP 서버에서 시간 정보를 가져온다.
* OLED에 현재 시각(시:분:초)과 날짜/요일을 1초 단위로 갱신해 출력한다.
* 사용자 Wi-Fi와 I2C OLED 디스플레이 설정이 필요하다.

---
