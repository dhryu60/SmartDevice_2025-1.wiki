## `index_html[]`은 ESP32 웹서버에서 브라우저로 전송할 HTML 웹페이지를 정의한 코드   

![image](https://github.com/user-attachments/assets/4a2fad9a-becb-4c3f-ab37-a5afc22b509b)

---

## ✅ 선언문 전체 구조 설명

```cpp
const char index_html[] PROGMEM = R"rawliteral(
  ... HTML 코드 ...
)rawliteral";
```

### 🔹 `const char index_html[]`
- HTML 코드를 **문자 배열(String)**로 정의합니다.
- `const` → 읽기 전용, 프로그램 중간에 변경되지 않음

### 🔹 `PROGMEM`
- 이 HTML 문자열을 **플래시 메모리(프로그램 메모리)에 저장**하라는 의미
- 일반적으로 문자열은 RAM에 저장되는데, **ESP32는 RAM이 적기 때문에 플래시에 저장하면 메모리 절약**이 됩니다.

### 🔹 `R"rawliteral(...)"rawliteral"`
- 이것은 **Raw String Literal** 구문입니다.
- 안에 있는 문자열을 **Escape 문자 없이 그대로** 사용하게 해줍니다.
- HTML 코드에는 `"`나 `\n` 같은 특수문자가 많아서 일반 문자열보다 이 방식이 훨씬 편리합니다.

---

## 🧩 HTML 코드 상세 설명

```html
<!DOCTYPE html>
<html>
```
- HTML 문서의 기본 선언

```html
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" href="data:,">
```
- `<meta charset="utf-8">` → 한글이 깨지지 않도록 문자 인코딩 설정
- `<meta name="viewport"...>` → 모바일에서도 반응형 UI를 지원하게 만듭니다
- `<link rel="icon"...>` → 브라우저 탭에 나올 파비콘을 빈값으로 지정

---

## 🎨 CSS 스타일

```html
<style>
  html { 
    font-family: Helvetica; 
    display: inline-block; 
    margin: 0px auto; 
    text-align: center; 
  }

  .button { 
    background-color: #4CAF50;  /* 초록색 */
    border: none;
    color: white;
    padding: 16px 40px;
    text-decoration: none;
    font-size: 30px;
    margin: 2px;
    cursor: pointer;
  }

  .button2 { 
    background-color: #555555;  /* 회색 (OFF 버튼용) */
  }
</style>
```

- 전체 HTML 요소에 폰트와 가운데 정렬 적용
- `.button`: 일반 버튼 스타일
- `.button2`: OFF 버튼에만 적용되는 별도 스타일 (배경 회색)

---

## 🖼 HTML 본문

```html
<body>
  <h1>ESP32 웹 서버</h1>
  <p>GPIO 2 - 상태 %STATE%</p>
  %BUTTON%
</body>
```

### 🔹 `<h1>ESP32 웹 서버</h1>`
- 페이지 제목

### 🔹 `<p>GPIO 2 - 상태 %STATE%</p>`
- GPIO 2번 핀의 현재 상태를 텍스트로 보여주는 부분
- `%STATE%`는 C++ 코드에서 실제 상태값(`"on"` 또는 `"off"`)으로 대체됨

### 🔹 `%BUTTON%`
- C++ 코드에서 상태에 따라 다음 중 하나로 바뀝니다:

#### 예: 상태가 OFF일 경우
```html
<p><a href="/2/on">
  <button class="button">ON</button>
</a></p>
```

#### 예: 상태가 ON일 경우
```html
<p><a href="/2/off">
  <button class="button button2">OFF</button>
</a></p>
```

- 버튼을 누르면 `/2/on` 또는 `/2/off`로 GET 요청이 전송됨
- 이 요청은 ESP32가 받아서 GPIO 제어 + 페이지 재생성

---

## 🔄 전체 동작 흐름 요약

1. 사용자가 브라우저에서 `ESP32_IP/`로 접속
2. ESP32는 `index_html` 문자열을 템플릿 엔진(`processor()`)으로 처리
   - `%STATE%` → `"on"` 또는 `"off"`
   - `%BUTTON%` → ON/OFF 버튼 HTML 생성
3. 결과 HTML이 클라이언트에 전송되어 화면에 표시
4. 사용자가 버튼 클릭 → GPIO 제어 요청 (`/2/on` 또는 `/2/off`)
5. ESP32가 핀 상태를 바꾸고 다시 동일한 페이지를 생성하여 전송

---

## ✅ 이런 경우에 유용해요

- GPIO 제어를 **웹 기반으로 쉽게 구현**하고 싶을 때
- 센서값이나 상태를 **실시간으로 웹에 표시**할 때
- 별도 프론트엔드 없이 **간단한 웹 UI를 내장**하고 싶을 때

---

## 🌱 다음으로 확장할 수 있는 아이디어

- `%TEMPERATURE%`, `%HUMIDITY%` 등을 HTML에 추가하여 센서값 표시
- JavaScript와 AJAX를 추가해 자동 새로고침 없이 값 업데이트
- CSS 애니메이션이나 다크모드 추가

---
