# **📌 ESP32 기반 개발 보드 종류**

ESP32는 Espressif Systems에서 개발한 저전력, 고성능 마이크로컨트롤러로 다양한 개발 보드에 적용됩니다.  
NodeMCU 외에도 여러 ESP32 기반 보드가 존재하며, 각각의 특성과 용도에 따라 선택할 수 있습니다.

---

## **1. ESP32 기반 대표적인 개발 보드**

### **✅ 1. ESP32-DevKitC**
- **Espressif Systems에서 공식 출시한 개발 보드**
- 기본 ESP32-WROOM-32 모듈을 사용
- 듀얼 코어 프로세서 (240MHz)
- Wi-Fi + Bluetooth 4.2 지원
- 34개 GPIO 핀 제공 (ADC, PWM, UART, SPI, I2C 포함)
- **용도:** IoT, 임베디드 시스템, 프로토타이핑

---

### **✅ 2. ESP32-WROVER**
- **ESP32-DevKitC의 업그레이드 버전**
- **PSRAM(8MB) 내장** → 더 큰 데이터 저장 가능
- Wi-Fi + Bluetooth 지원
- 딥러닝, AIoT 프로젝트에 적합
- **용도:** 영상 스트리밍, 음성 인식, AI 연산

---

### **✅ 3. TTGO T-Display ESP32**
- **1.14인치 TFT LCD 디스플레이 내장**
- ESP32 기반 듀얼 코어, Wi-Fi/Bluetooth 지원
- 충전식 배터리 연결 가능
- **용도:** 디스플레이 기반 프로젝트, IoT 대시보드

---

### **✅ 4. M5Stack 시리즈**
M5Stack은 **ESP32 기반의 모듈형 개발 보드**로, 여러 시리즈가 존재합니다.

#### **🔹 M5Stack Core2**
- **터치스크린 LCD 내장**
- 마이크 및 IMU(자이로센서) 포함
- 배터리 내장 및 확장 가능
- **용도:** 교육용 IoT, 스마트 기기 개발

#### **🔹 M5StickC**
- 초소형 ESP32 기반 보드
- LCD 화면 포함, 저전력 설계
- **용도:** 웨어러블 디바이스, 센서 데이터 로깅

#### **🔹 M5Stack Atom**
- **ESP32-PICO-D4 칩셋 사용**
- 초소형 크기 (24x24mm)
- RGB LED 및 적외선 송신 기능 내장
- **용도:** 초소형 IoT 센서, 스마트 리모컨

---

### **✅ 5. LILYGO 시리즈**
LILYGO는 ESP32 기반의 특수 목적 개발 보드를 다수 생산하는 브랜드입니다.

#### **🔹 LILYGO T-Watch**
- 스마트워치 형태의 ESP32 보드
- **터치스크린 + 배터리 내장**
- BLE 및 Wi-Fi 지원
- **용도:** 웨어러블 IoT 기기, 스마트워치 개발

#### **🔹 LILYGO T-SIM7000**
- **LTE 및 GPS 모듈 내장**
- ESP32 기반 IoT 보드
- **용도:** 원격 모니터링, GPS 트래킹, 스마트 농업

---

### **✅ 6. WEMOS LOLIN32 시리즈**
- **초소형 ESP32 개발 보드**
- USB Type-C 충전 지원
- 저렴한 가격으로 IoT 프로젝트에 최적
- **용도:** 일반적인 ESP32 기반 개발 및 실험

---

## **2. ESP32 개발 보드 비교**
| 보드명 | 주요 특징 | 디스플레이 | 추가 기능 |
|--------|----------|------------|------------|
| **ESP32-DevKitC** | 표준 ESP32 개발 보드 | ❌ | Wi-Fi, Bluetooth |
| **ESP32-WROVER** | PSRAM(8MB) 내장 | ❌ | 고성능 연산 |
| **TTGO T-Display** | 1.14" TFT LCD 포함 | ✅ | 소형 디스플레이 |
| **M5Stack Core2** | 터치스크린 내장 | ✅ | 배터리 내장 |
| **M5StickC** | 초소형, 저전력 | ✅ | 웨어러블 |
| **LILYGO T-Watch** | 스마트워치 형태 | ✅ | BLE, Wi-Fi 지원 |
| **LILYGO T-SIM7000** | LTE/GPS 내장 | ❌ | 원격 모니터링 |

---

## **3. 결론**
🔹 **일반적인 IoT 개발** → **ESP32-DevKitC**  
🔹 **고성능 연산 (AI/영상처리)** → **ESP32-WROVER**  
🔹 **디스플레이 포함 프로젝트** → **TTGO T-Display, M5Stack Core2**  
🔹 **웨어러블 및 소형 기기** → **M5StickC, LILYGO T-Watch**  
🔹 **GPS 및 LTE 지원 프로젝트** → **LILYGO T-SIM7000**  

💡 **ESP32 기반 보드는 목적에 따라 다양한 옵션이 있으므로, 프로젝트에 맞는 보드를 선택! 🚀**
