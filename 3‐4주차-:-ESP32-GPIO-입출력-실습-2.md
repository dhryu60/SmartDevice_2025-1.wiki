# 3-4주차: ESP32 GPIO 입출력 실습

## 1. 개요
ESP32의 GPIO(General Purpose Input/Output) 핀을 활용하여 디지털 및 아날로그 입출력을 제어하는 방법을 학습합니다.

### 🔹 학습 목표
- ESP32에서 GPIO 핀을 설정하고 사용하는 방법을 이해한다.
- 디지털 출력 및 입력을 통해 LED 및 버튼을 제어하는 실습을 진행한다.
- 아날로그 출력(PWM) 및 입력(ADC)을 활용하여 LED 밝기를 조절하는 실습을 수행한다.

### 🔹 핵심 키워드
ESP32, GPIO, 디지털 입력, 디지털 출력, 아날로그 입력, 아날로그 출력, PWM, ADC

### 🔹 준비물
- ESP32 개발 보드
- ESP32 확장 실드 (선택 사항)
- LED 모듈
- 버튼 모듈
- 가변 저항 모듈
- 점퍼 케이블

---

## 2. ESP32 GPIO 개요
ESP32는 다양한 GPIO 핀을 제공하며, 이를 통해 디지털 및 아날로그 입출력을 수행할 수 있습니다.

심화 : https://www.youtube.com/watch?v=urYrMM7KrQU

### ✅ GPIO 주요 사항
- **디지털 출력**: HIGH(1) 또는 LOW(0) 신호를 출력할 수 있음.
- **디지털 입력**: 버튼 등의 외부 신호를 읽을 수 있음.
- **아날로그 출력(PWM, DAC)**: PWM 방식으로 LED 밝기 또는 모터 속도를 제어할 수 있음.
- **아날로그 입력(ADC)**: 가변 저항 등의 아날로그 센서 값을 읽을 수 있음.

### ✅ ESP32 GPIO 핀 구조
- EN, VIN, 3V3, GND 핀 및 **입력 전용 핀(34, 35, 36, 39)** 제외하고 사용 가능.
- PWM 출력: GPIO 0-19, 21-23, 25-27, 32-33
- DAC 출력: GPIO 25, 26
- ADC 입력: GPIO 36-39 (ADC1), GPIO 0, 2, 4, 12-15, 25-27 (ADC2)


![image](https://github.com/user-attachments/assets/2db11a90-1007-470e-b983-d68929317173)

---

## 3. 디지털 출력 (LED 제어)
### 🔹 실습 목표
ESP32의 디지털 출력을 이용하여 LED를 켜고 끄는 실습을 진행합니다.

### 🔹 회로 연결
- **LED 모듈**
  - S(신호): **D4**
  - VCC(전원): **3.3V**
  - GND(접지): **GND**

![image](https://github.com/user-attachments/assets/984c074a-5a42-45c4-8723-96ab3fed730d)


### 🔹 코드 작성
```cpp
const int ledPin = 4; // D4 핀에 LED 연결

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  digitalWrite(ledPin, HIGH); // LED ON
  delay(1000);
  digitalWrite(ledPin, LOW);  // LED OFF
  delay(1000);
}
```

---

## 4. 디지털 입력 (버튼 제어)
### 🔹 실습 목표
버튼 입력을 통해 LED를 제어하는 실습을 진행합니다.

![image](https://github.com/user-attachments/assets/7351f49c-7a3c-42ec-b607-59a6af683168)


### 🔹 회로 연결
- **LED 모듈**
  - S: **D4**
  - VCC: **3.3V**
  - GND: **GND**
- **버튼 모듈**
  - S: **D33**
  - VCC: **3.3V**
  - GND: **GND**

### 🔹 코드 작성
```cpp
const int ledPin = 4;
const int buttonPin = 33;
int buttonState = 0;

void setup() {
  pinMode(ledPin, OUTPUT);
  pinMode(buttonPin, INPUT);
}

void loop() {
  buttonState = digitalRead(buttonPin);
  digitalWrite(ledPin, buttonState);
}
```

---

## 5. 아날로그 출력 (PWM)
![image](https://github.com/user-attachments/assets/5eb01e1b-548b-4dd6-bc5e-38cda58accd9)

### 🔹 실습 목표
PWM 출력을 이용하여 LED 밝기를 조절하는 실습을 진행합니다.

### 🔹 회로 연결
- **LED 모듈**
  - S: **D4**
  - VCC: **3.3V**
  - GND: **GND**

![image](https://github.com/user-attachments/assets/413aaade-0e67-48cc-8d8d-a59b57b3ae95)


### 🔹 코드 작성
```cpp
const int ledPin = 4;
int brightness = 0;

void setup() {
  ledcSetup(0, 5000, 8);
  ledcAttachPin(ledPin, 0);
}

void loop() {
  for (brightness = 0; brightness <= 255; brightness++) {
    ledcWrite(0, brightness);
    delay(10);
  }
  for (brightness = 255; brightness >= 0; brightness--) {
    ledcWrite(0, brightness);
    delay(10);
  }
}
```

---

## 6. 아날로그 입력 (가변 저항)

![image](https://github.com/user-attachments/assets/8ec0582d-d8b1-4198-a145-987b61cec795)

### 🔹 실습 목표
가변 저항 값을 읽어 LED 밝기를 조절하는 실습을 진행합니다.

### 🔹 회로 연결
- **LED 모듈**
  - S: **D4**
  - VCC: **3.3V**
  - GND: **GND**
- **가변 저항 모듈**
  - S: **D34**
  - VCC: **3.3V**
  - GND: **GND**

![image](https://github.com/user-attachments/assets/d9ff841b-9878-4478-82d5-4ea8132c6f22)



### 🔹 코드 작성
```cpp
const int potPin = 34;
const int ledPin = 4;
int potValue = 0;

void setup() {
  ledcSetup(0, 5000, 8);
  ledcAttachPin(ledPin, 0);
}

void loop() {
  potValue = analogRead(potPin);
  int brightness = map(potValue, 0, 4095, 0, 255);
  ledcWrite(0, brightness);
  delay(10);
}
```

---

## 7. 실습 정리
| 실습 내용      | 개념 설명 및 기능 |
|---------------|------------------|
| 디지털 출력 | LED ON/OFF 제어 |
| 디지털 입력 | 버튼을 눌렀을 때 LED 켜기 |
| 아날로그 출력 | PWM을 이용한 LED 밝기 조절 |
| 아날로그 입력 | 가변 저항으로 LED 밝기 조절 |

---

## 8. 추가 학습
- GPIO 인터럽트 활용
- ESP32 터치 센서 활용
- SPI/I2C 통신을 활용한 센서 제어

---

이 자료는 ESP32의 기본적인 GPIO 입출력 실습을 위한 내용이며, 추가적인 프로젝트를 통해 다양한 센서 및 모듈을 제어하는 연습을 해보세요!
