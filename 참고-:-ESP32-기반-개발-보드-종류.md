# **📌 NodeMCU 이외 ESP32 기반 보드 종류**

ESP32는 다양한 개발 보드로 출시되어 있으며, 프로젝트 목적에 따라 선택할 수 있다.  
다음은 **ESP32를 기반으로 한 대표적인 개발 보드**를 정리한 목록이다.

---

## **1. ESP32 DevKit V1**
- **Espressif Systems에서 개발한 공식 ESP32 개발 보드.**
- **일반적인 IoT 및 임베디드 시스템 프로젝트에 가장 많이 사용됨.**
- 듀얼 코어 Xtensa LX6 (240MHz)
- Wi-Fi 및 Bluetooth 4.2/BLE 지원
- 30~38개의 GPIO 핀 제공
- MicroUSB 인터페이스 사용

🖼 **보드 이미지:**  
![ESP32 DevKit V1](https://upload.wikimedia.org/wikipedia/commons/7/70/Esp32.jpg)

---

## **2. ESP32-WROOM-32**
- **ESP32 모듈(WROOM-32)을 탑재한 소형 개발 보드.**
- 초소형 설계로 PCB에 직접 장착 가능.
- Wi-Fi 및 Bluetooth 4.2/BLE 지원
- GPIO 핀 수가 적고, 일부 핀이 내부적으로 사용됨.
- 저전력 및 배터리 구동이 필요한 프로젝트에 적합.

🖼 **보드 이미지:**  
![ESP32-WROOM-32](https://www.espressif.com/sites/default/files/hero-banner/image/esp32-wroom-32-banner_1.jpg)

---

## **3. ESP32-CAM**
- **카메라 모듈(OV2640)과 Wi-Fi/Bluetooth 기능을 포함한 ESP32 보드.**
- 이미지 및 영상 처리를 위한 AIoT 프로젝트에 적합.
- GPIO 핀이 적어 확장성이 낮음.
- MicroSD 카드 슬롯 내장.

🖼 **보드 이미지:**  
![ESP32-CAM](https://static-cdn.jtvnw.net/jtv_user_pictures/a3a3e0e2-1c19-4482-a4d1-65d26d931923-profile_image-300x300.png)

---

## **4. ESP32-S2**
- **ESP32의 단일 코어 버전으로, 보안 기능이 강화됨.**
- Wi-Fi 지원, Bluetooth 미지원.
- USB-OTG 기능 제공 (USB 기기로 사용 가능).
- 보안이 중요한 IoT 애플리케이션에 적합.

🖼 **보드 이미지:**  
![ESP32-S2](https://docs.espressif.com/projects/esp-idf/en/latest/_images/esp32s2-devkitc-1-v1.1-pinout-front.jpg)

---

## **5. ESP32-LyraT**
- **ESP32 기반의 오디오 개발 보드.**
- 음성 인식, AI 스피커 개발용으로 설계됨.
- 고품질 DAC 및 오디오 프로세서 포함.
- AI 및 스마트홈 관련 프로젝트에 적합.

🖼 **보드 이미지:**  
![ESP32-LyraT](https://docs.espressif.com/projects/esp-adf/en/latest/_images/lyrat-v4.3-layout-01.png)

---

## **6. TTGO T-Display**
- **ESP32 기반의 TFT LCD 디스플레이 내장 보드.**
- 1.14~1.3인치 LCD 화면 포함.
- 소형 UI 및 데이터 시각화 프로젝트에 적합.
- 배터리 및 저전력 IoT 기기에 활용 가능.

🖼 **보드 이미지:**  
![TTGO T-Display](https://raw.githubusercontent.com/Xinyuan-LilyGO/LilyGo-T-Display/main/image.jpg)

---

## **7. M5Stack**
- **ESP32 기반의 모듈형 개발 보드.**
- 디스플레이, 버튼, 확장 모듈 포함.
- 프로토타이핑 및 산업용 IoT에 적합.
- 다양한 모듈 (GPS, 센서, 카메라 등)과 호환 가능.

🖼 **보드 이미지:**  
![M5Stack](https://m5stack.oss-cn-shenzhen.aliyuncs.com/resource/docs/products/core/m5stack_basic/image/m5stack_basic.jpg)

---

## **📌 결론**
ESP32 기반 보드는 프로젝트 특성에 따라 선택해야 한다.  
✅ **일반적인 개발**: ESP32 DevKit V1  
✅ **소형 및 저전력**: ESP32-WROOM-32  
✅ **카메라 프로젝트**: ESP32-CAM  
✅ **보안 및 USB 기능**: ESP32-S2  
✅ **AI 음성 인식**: ESP32-LyraT  
✅ **디스플레이 포함**: TTGO T-Display  
✅ **산업용 및 모듈 확장**: M5Stack  

➡️ **프로젝트에 맞는 ESP32 보드를 선택하고 최적의 성능을 경험하자! 🚀**
