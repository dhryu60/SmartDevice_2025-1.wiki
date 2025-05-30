
## 📌 함수 전체

```cpp
String urlencode(String str) {
  String encodedString = "";
  for (int i = 0; i < str.length(); i++) {
    char c = str.charAt(i);
    if (c == ' ') encodedString += '+';
    else if (isalnum(c)) encodedString += c;
    else {
      char code1 = (c & 0xf) + '0'; if ((c & 0xf) > 9) code1 = (c & 0xf) - 10 + 'A';
      char code0 = (c >> 4) & 0xf; code0 = (code0 > 9) ? code0 - 10 + 'A' : code0 + '0';
      encodedString += '%'; encodedString += code0; encodedString += code1;
    }
  }
  return encodedString;
}
```

---

## 🔍 **1️⃣ 함수의 목적**

* URL 내에서 한글, 공백, 특수문자 등을 안전하게 전송하기 위해 **URL 인코딩(퍼센트 인코딩)** 을 수행한다.
* 예를 들어 "과천동" → `%EA%B3%BC%EC%B2%9C%EB%8F%99`

---

## 🔎 **2️⃣ 각 코드 라인의 상세 설명**

### 🟢 `String encodedString = "";`

* 인코딩된 결과를 저장할 문자열 초기화.

### 🟢 `for (int i = 0; i < str.length(); i++)`

* 입력 문자열 `str`의 각 문자(`char c`)를 순차적으로 처리.

### 🟢 `char c = str.charAt(i);`

* 현재 인덱스 `i`의 문자를 `c`에 저장.

---

### 🟢 `if (c == ' ') encodedString += '+';`

* 공백 문자는 URL에서 `+`로 치환한다.

---

### 🟢 `else if (isalnum(c)) encodedString += c;`

* 문자가 알파벳(대/소문자) 또는 숫자인 경우, 그대로 추가한다(인코딩 불필요).

---

### 🟢 `else { ... }`

* 공백이나 영숫자가 아닌 문자(한글, 특수문자 등)는 퍼센트 인코딩 처리.

#### 🔸 `char code1 = (c & 0xf) + '0';`

* 현재 문자의 하위 4비트(16진수 자리)를 추출하여 문자로 변환(기본은 '0'\~'9').

#### 🔸 `if ((c & 0xf) > 9) code1 = (c & 0xf) - 10 + 'A';`

* 하위 4비트가 10~~15라면 'A'~~'F'로 변환.

#### 🔸 `char code0 = (c >> 4) & 0xf;`

* 상위 4비트(16진수 자리)를 추출.

#### 🔸 `code0 = (code0 > 9) ? code0 - 10 + 'A' : code0 + '0';`

* 상위 4비트도 '0'\~'F' 문자로 변환.

#### 🔸 `encodedString += '%'; encodedString += code0; encodedString += code1;`

* 최종적으로 `%` 기호와 두 자리 16진수(`code0code1`)를 추가.

---

### 🟢 `return encodedString;`

* 인코딩된 문자열을 반환.

---

## 🔎 **3️⃣ 예시**

* 입력: `"과천동"`
* 각 한글 문자('과', '천', '동')는 UTF-8로 변환 시 3바이트가 나오며, 각각 `%EA%B3%BC`, `%EC%B2%9C`, `%EB%8F%99`로 퍼센트 인코딩된다.

---

## 💡 **4️⃣ 요약**

* 이 함수는 **URL 내 안전한 문자 전송을 위해** 각 문자를 알맞게 인코딩한다.
* 공백은 `+`, 알파벳/숫자는 그대로, 나머지는 `%` + 16진수 두 자리.
* HTTP 요청의 파라미터 전송 시 한글, 특수문자 문제를 방지한다.

