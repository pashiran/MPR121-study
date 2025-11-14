# MPR121 터치패널 아두이노 코드 구현 가이드

## 목차
1. [개요](#개요)
2. [개발 환경 설정](#개발-환경-설정)
3. [라이브러리 설치](#라이브러리-설치)
4. [하드웨어 연결](#하드웨어-연결)
5. [기본 초기화](#기본-초기화)
6. [터치 감지 구현](#터치-감지-구현)
7. [레지스터 설정](#레지스터-설정)
8. [고급 기능](#고급-기능)
9. [전체 예제 코드](#전체-예제-코드)

## 개요

이 문서는 MPR121 터치 센서 컨트롤러를 아두이노에서 사용하기 위한 구현 가이드입니다. I²C 통신을 통해 MPR121을 제어하고, 터치 이벤트를 감지하며, 센서 데이터를 처리하는 방법을 다룹니다.

## 개발 환경 설정

### 지원 보드
- Arduino Uno
- Arduino Mega
- Arduino Nano
- Arduino Due
- ESP32
- ESP8266

### 필요 사양
- Arduino IDE 1.8.x 이상 또는 Arduino IDE 2.x
- I²C 통신 지원 마이크로컨트롤러
- 3.3V 또는 5V 전원 공급

## 라이브러리 설치

### 방법 1: Arduino 라이브러리 매니저 사용

1. Arduino IDE 실행
2. **스케치 → 라이브러리 포함하기 → 라이브러리 관리...**
3. "Adafruit MPR121" 검색
4. "Adafruit MPR121" 라이브러리 설치
5. 종속성 라이브러리도 함께 설치

### 방법 2: 수동 설치

```bash
# GitHub에서 다운로드
git clone https://github.com/adafruit/Adafruit_MPR121.git
```

라이브러리를 Arduino의 `libraries` 폴더에 복사합니다.

### 필수 라이브러리
```cpp
#include <Wire.h>              // I²C 통신
#include <Adafruit_MPR121.h>   // MPR121 라이브러리
```

## 하드웨어 연결

### 기본 연결도

```
MPR121          Arduino Uno/Nano
------          ----------------
VIN   ------>   3.3V 또는 5V
GND   ------>   GND
SCL   ------>   A5 (SCL)
SDA   ------>   A4 (SDA)
IRQ   ------>   D2 (선택사항)
```

### Arduino Mega 연결

```
MPR121          Arduino Mega
------          ------------
VIN   ------>   3.3V 또는 5V
GND   ------>   GND
SCL   ------>   21 (SCL)
SDA   ------>   20 (SDA)
IRQ   ------>   D2 (선택사항)
```

### ESP32 연결

```
MPR121          ESP32
------          -----
VIN   ------>   3.3V
GND   ------>   GND
SCL   ------>   GPIO22 (SCL)
SDA   ------>   GPIO21 (SDA)
IRQ   ------>   GPIO4 (선택사항)
```

### 주의사항
- MPR121은 3.3V 로직 레벨 사용
- 5V 아두이노 사용 시 레벨 시프터 권장 (대부분의 보드는 5V 톨러런트)
- I²C 풀업 저항 필요 (일반적으로 보드에 내장)

## 기본 초기화

### 최소 초기화 코드

```cpp
#include <Wire.h>
#include <Adafruit_MPR121.h>

// MPR121 객체 생성
Adafruit_MPR121 cap = Adafruit_MPR121();

// I²C 주소 정의
#define MPR121_ADDR 0x5A  // 기본 주소

void setup() {
  Serial.begin(9600);
  
  // I²C 통신 시작
  Wire.begin();
  
  // MPR121 초기화
  if (!cap.begin(MPR121_ADDR)) {
    Serial.println("MPR121 not found!");
    while (1);  // 초기화 실패 시 멈춤
  }
  
  Serial.println("MPR121 initialized!");
}

void loop() {
  // 메인 루프
}
```

### I²C 주소 설정

MPR121의 I²C 주소는 ADD 핀에 따라 결정됩니다:

```cpp
// ADD 핀 연결에 따른 주소
#define MPR121_ADDR_GND  0x5A  // ADD → GND
#define MPR121_ADDR_VDD  0x5B  // ADD → VDD
#define MPR121_ADDR_SDA  0x5C  // ADD → SDA
#define MPR121_ADDR_SCL  0x5D  // ADD → SCL

// 사용 예
if (!cap.begin(MPR121_ADDR_GND)) {
  // 초기화 실패
}
```

## 터치 감지 구현

### 기본 터치 감지

```cpp
void loop() {
  // 현재 터치 상태 읽기
  uint16_t currentTouched = cap.touched();
  
  // 12개 전극 순회
  for (uint8_t i = 0; i < 12; i++) {
    // 비트 마스크로 터치 확인
    if (currentTouched & (1 << i)) {
      Serial.print("Electrode ");
      Serial.print(i);
      Serial.println(" touched!");
    }
  }
  
  delay(100);  // 100ms 대기
}
```

### 터치 및 릴리즈 이벤트 감지

```cpp
// 이전 터치 상태 저장
uint16_t lastTouched = 0;
uint16_t currentTouched = 0;

void loop() {
  currentTouched = cap.touched();
  
  for (uint8_t i = 0; i < 12; i++) {
    // 터치 이벤트 (이전에 터치 안됨 → 지금 터치됨)
    if ((currentTouched & (1 << i)) && !(lastTouched & (1 << i))) {
      Serial.print("Electrode ");
      Serial.print(i);
      Serial.println(" touched!");
    }
    
    // 릴리즈 이벤트 (이전에 터치됨 → 지금 터치 안됨)
    if (!(currentTouched & (1 << i)) && (lastTouched & (1 << i))) {
      Serial.print("Electrode ");
      Serial.print(i);
      Serial.println(" released!");
    }
  }
  
  // 현재 상태를 이전 상태로 저장
  lastTouched = currentTouched;
  
  delay(50);
}
```

### 필터링된 데이터 읽기

```cpp
void loop() {
  // 각 전극의 필터링된 데이터 읽기
  for (uint8_t i = 0; i < 12; i++) {
    uint16_t filteredData = cap.filteredData(i);
    
    Serial.print("Electrode ");
    Serial.print(i);
    Serial.print(": ");
    Serial.println(filteredData);
  }
  
  Serial.println("---");
  delay(500);
}
```

### 베이스라인 데이터 읽기

```cpp
void loop() {
  for (uint8_t i = 0; i < 12; i++) {
    uint16_t baseline = cap.baselineData(i);
    uint16_t filtered = cap.filteredData(i);
    int16_t delta = baseline - filtered;
    
    Serial.print("Electrode ");
    Serial.print(i);
    Serial.print(" - Baseline: ");
    Serial.print(baseline);
    Serial.print(", Filtered: ");
    Serial.print(filtered);
    Serial.print(", Delta: ");
    Serial.println(delta);
  }
  
  Serial.println("---");
  delay(1000);
}
```

## 레지스터 설정

### MPR121 주요 레지스터

```cpp
// MPR121 레지스터 주소
#define MPR121_TOUCHSTATUS_L   0x00
#define MPR121_TOUCHSTATUS_H   0x01
#define MPR121_FILTDATA_0L     0x04
#define MPR121_BASELINE_0      0x1E
#define MPR121_MHDR            0x2B
#define MPR121_NHLR            0x2C
#define MPR121_LHLR            0x2D
#define MPR121_NHDT            0x2E
#define MPR121_NCLT            0x2F
#define MPR121_FDLT            0x30
#define MPR121_TOUCHTH_0       0x41
#define MPR121_RELEASETH_0     0x42
#define MPR121_CONFIG1         0x5C
#define MPR121_CONFIG2         0x5D
#define MPR121_ECR             0x5E
```

### 터치/릴리즈 임계값 설정

```cpp
void setThresholds(uint8_t touch, uint8_t release) {
  // 모든 전극에 대해 임계값 설정
  for (uint8_t i = 0; i < 12; i++) {
    cap.setThresholds(i, touch, release);
  }
}

void setup() {
  Serial.begin(9600);
  
  if (!cap.begin(0x5A)) {
    Serial.println("MPR121 not found!");
    while (1);
  }
  
  // 터치 임계값: 12, 릴리즈 임계값: 6
  setThresholds(12, 6);
  
  Serial.println("Thresholds set!");
}
```

### 레지스터 직접 쓰기/읽기

```cpp
// 레지스터 읽기
uint8_t readRegister(uint8_t reg) {
  Wire.beginTransmission(MPR121_ADDR);
  Wire.write(reg);
  Wire.endTransmission(false);
  Wire.requestFrom(MPR121_ADDR, 1);
  return Wire.read();
}

// 레지스터 쓰기
void writeRegister(uint8_t reg, uint8_t value) {
  Wire.beginTransmission(MPR121_ADDR);
  Wire.write(reg);
  Wire.write(value);
  Wire.endTransmission();
}

// 사용 예: CONFIG2 레지스터 설정
void setup() {
  // ...
  
  // Stop mode
  writeRegister(MPR121_ECR, 0x00);
  
  // CONFIG1: FFI=00 (6 samples), CDC=16uA
  writeRegister(MPR121_CONFIG1, 0x10);
  
  // CONFIG2: CDT=0.5us, ESI=4ms
  writeRegister(MPR121_CONFIG2, 0x20);
  
  // Start mode: 12 electrodes enabled
  writeRegister(MPR121_ECR, 0x8C);
}
```

## 고급 기능

### 인터럽트 사용

```cpp
#define IRQ_PIN 2  // IRQ 핀 연결

volatile bool touchDetected = false;

// 인터럽트 서비스 루틴
void touchISR() {
  touchDetected = true;
}

void setup() {
  Serial.begin(9600);
  
  if (!cap.begin(0x5A)) {
    Serial.println("MPR121 not found!");
    while (1);
  }
  
  // IRQ 핀 설정
  pinMode(IRQ_PIN, INPUT_PULLUP);
  attachInterrupt(digitalPinToInterrupt(IRQ_PIN), touchISR, FALLING);
  
  Serial.println("Interrupt enabled!");
}

void loop() {
  if (touchDetected) {
    touchDetected = false;
    
    uint16_t touched = cap.touched();
    
    for (uint8_t i = 0; i < 12; i++) {
      if (touched & (1 << i)) {
        Serial.print("Electrode ");
        Serial.print(i);
        Serial.println(" touched!");
      }
    }
  }
}
```

### 자동 재설정 (Auto-Reconfiguration)

```cpp
void enableAutoConfig() {
  // Stop mode
  writeRegister(MPR121_ECR, 0x00);
  
  // Auto-Config 레지스터 설정
  writeRegister(0x7B, 0x0B);  // Auto-Config Control 0
  writeRegister(0x7C, 0x9C);  // Auto-Config Control 1
  writeRegister(0x7D, 0x65);  // Auto-Config USL
  writeRegister(0x7E, 0x8C);  // Auto-Config LSL
  writeRegister(0x7F, 0x9C);  // Auto-Config TL
  
  // Start mode
  writeRegister(MPR121_ECR, 0x8C);
}
```

### 근접 감지 모드

```cpp
void enableProximityMode() {
  // Stop mode
  writeRegister(MPR121_ECR, 0x00);
  
  // 근접 감지 전극 설정 (예: ELE0, ELE1)
  // 더 높은 감도 설정
  cap.setThresholds(0, 4, 2);  // 더 낮은 임계값
  cap.setThresholds(1, 4, 2);
  
  // 근접 감지 모드 활성화
  writeRegister(MPR121_ECR, 0x3C);  // 2 electrodes in proximity mode
}
```

### 디바운싱 필터

```cpp
class TouchDebouncer {
private:
  uint16_t lastStableState;
  uint16_t lastReading;
  unsigned long lastDebounceTime;
  unsigned long debounceDelay;
  
public:
  TouchDebouncer(unsigned long delay = 50) {
    lastStableState = 0;
    lastReading = 0;
    lastDebounceTime = 0;
    debounceDelay = delay;
  }
  
  uint16_t read(uint16_t currentReading) {
    if (currentReading != lastReading) {
      lastDebounceTime = millis();
      lastReading = currentReading;
    }
    
    if ((millis() - lastDebounceTime) > debounceDelay) {
      lastStableState = lastReading;
    }
    
    return lastStableState;
  }
};

// 사용 예
TouchDebouncer debouncer(50);  // 50ms 디바운스

void loop() {
  uint16_t rawTouched = cap.touched();
  uint16_t stableTouched = debouncer.read(rawTouched);
  
  // stableTouched 사용
}
```

### 이동 평균 필터

```cpp
class MovingAverageFilter {
private:
  static const int WINDOW_SIZE = 5;
  uint16_t readings[12][WINDOW_SIZE];
  int readIndex[12];
  uint32_t total[12];
  
public:
  MovingAverageFilter() {
    for (int i = 0; i < 12; i++) {
      readIndex[i] = 0;
      total[i] = 0;
      for (int j = 0; j < WINDOW_SIZE; j++) {
        readings[i][j] = 0;
      }
    }
  }
  
  uint16_t addReading(uint8_t electrode, uint16_t reading) {
    total[electrode] -= readings[electrode][readIndex[electrode]];
    readings[electrode][readIndex[electrode]] = reading;
    total[electrode] += reading;
    
    readIndex[electrode] = (readIndex[electrode] + 1) % WINDOW_SIZE;
    
    return total[electrode] / WINDOW_SIZE;
  }
};

// 사용 예
MovingAverageFilter filter;

void loop() {
  for (uint8_t i = 0; i < 12; i++) {
    uint16_t rawData = cap.filteredData(i);
    uint16_t smoothedData = filter.addReading(i, rawData);
    
    // smoothedData 사용
  }
}
```

## 전체 예제 코드

### 예제 1: 기본 터치 감지

```cpp
#include <Wire.h>
#include <Adafruit_MPR121.h>

#define MPR121_ADDR 0x5A

Adafruit_MPR121 cap = Adafruit_MPR121();

uint16_t lastTouched = 0;
uint16_t currentTouched = 0;

void setup() {
  Serial.begin(9600);
  Serial.println("MPR121 Basic Touch Detection");
  
  if (!cap.begin(MPR121_ADDR)) {
    Serial.println("MPR121 not found!");
    while (1);
  }
  
  Serial.println("MPR121 found!");
}

void loop() {
  currentTouched = cap.touched();
  
  for (uint8_t i = 0; i < 12; i++) {
    // Touch event
    if ((currentTouched & (1 << i)) && !(lastTouched & (1 << i))) {
      Serial.print("Electrode ");
      Serial.print(i);
      Serial.println(" touched!");
    }
    
    // Release event
    if (!(currentTouched & (1 << i)) && (lastTouched & (1 << i))) {
      Serial.print("Electrode ");
      Serial.print(i);
      Serial.println(" released!");
    }
  }
  
  lastTouched = currentTouched;
  delay(50);
}
```

### 예제 2: LED 제어

```cpp
#include <Wire.h>
#include <Adafruit_MPR121.h>

#define MPR121_ADDR 0x5A

Adafruit_MPR121 cap = Adafruit_MPR121();

// LED 핀 정의
const int ledPins[12] = {3, 4, 5, 6, 7, 8, 9, 10, 11, 12, A0, A1};

void setup() {
  Serial.begin(9600);
  
  // LED 핀 초기화
  for (int i = 0; i < 12; i++) {
    pinMode(ledPins[i], OUTPUT);
    digitalWrite(ledPins[i], LOW);
  }
  
  if (!cap.begin(MPR121_ADDR)) {
    Serial.println("MPR121 not found!");
    while (1);
  }
  
  Serial.println("LED Control Ready!");
}

void loop() {
  uint16_t touched = cap.touched();
  
  // 터치된 전극에 해당하는 LED 켜기
  for (uint8_t i = 0; i < 12; i++) {
    if (touched & (1 << i)) {
      digitalWrite(ledPins[i], HIGH);
    } else {
      digitalWrite(ledPins[i], LOW);
    }
  }
  
  delay(50);
}
```

### 예제 3: 키보드 시뮬레이션

```cpp
#include <Wire.h>
#include <Adafruit_MPR121.h>

#define MPR121_ADDR 0x5A

Adafruit_MPR121 cap = Adafruit_MPR121();

// 각 전극에 매핑할 키
const char keys[12] = {'1', '2', '3', '4', '5', '6', '7', '8', '9', '0', '-', '='};

uint16_t lastTouched = 0;

void setup() {
  Serial.begin(9600);
  
  if (!cap.begin(MPR121_ADDR)) {
    Serial.println("MPR121 not found!");
    while (1);
  }
  
  Serial.println("Touch keyboard ready!");
}

void loop() {
  uint16_t currentTouched = cap.touched();
  
  for (uint8_t i = 0; i < 12; i++) {
    // 터치 이벤트
    if ((currentTouched & (1 << i)) && !(lastTouched & (1 << i))) {
      Serial.print("Key pressed: ");
      Serial.println(keys[i]);
    }
  }
  
  lastTouched = currentTouched;
  delay(50);
}
```

### 예제 4: 터치 좌표 계산 (1D 슬라이더)

```cpp
#include <Wire.h>
#include <Adafruit_MPR121.h>

#define MPR121_ADDR 0x5A
#define NUM_ELECTRODES 8  // 슬라이더에 사용할 전극 수

Adafruit_MPR121 cap = Adafruit_MPR121();

float calculateSliderPosition() {
  float weightedSum = 0;
  float totalWeight = 0;
  
  for (uint8_t i = 0; i < NUM_ELECTRODES; i++) {
    uint16_t baseline = cap.baselineData(i);
    uint16_t filtered = cap.filteredData(i);
    
    if (baseline > filtered) {
      float weight = baseline - filtered;
      
      weightedSum += i * weight;
      totalWeight += weight;
    }
  }
  
  if (totalWeight > 0) {
    float position = weightedSum / totalWeight;
    return position / (NUM_ELECTRODES - 1) * 100.0;  // 0-100%
  }
  
  return -1;  // 터치 없음
}

void setup() {
  Serial.begin(9600);
  
  if (!cap.begin(MPR121_ADDR)) {
    Serial.println("MPR121 not found!");
    while (1);
  }
  
  Serial.println("Slider ready!");
}

void loop() {
  float position = calculateSliderPosition();
  
  if (position >= 0) {
    Serial.print("Slider position: ");
    Serial.print(position);
    Serial.println("%");
  }
  
  delay(100);
}
```

### 예제 5: 진단 및 캘리브레이션

```cpp
#include <Wire.h>
#include <Adafruit_MPR121.h>

#define MPR121_ADDR 0x5A

Adafruit_MPR121 cap = Adafruit_MPR121();

void printDiagnostics() {
  Serial.println("=== MPR121 Diagnostics ===");
  
  for (uint8_t i = 0; i < 12; i++) {
    uint16_t baseline = cap.baselineData(i);
    uint16_t filtered = cap.filteredData(i);
    int16_t delta = baseline - filtered;
    
    Serial.print("ELE");
    Serial.print(i);
    Serial.print(": Base=");
    Serial.print(baseline);
    Serial.print(", Filt=");
    Serial.print(filtered);
    Serial.print(", Delta=");
    Serial.print(delta);
    
    // 전극 상태 판단
    if (delta < 0) {
      Serial.println(" [WARNING: Negative delta]");
    } else if (delta > 100) {
      Serial.println(" [WARNING: Large delta - possible touch]");
    } else if (baseline < 100) {
      Serial.println(" [WARNING: Low baseline]");
    } else {
      Serial.println(" [OK]");
    }
  }
  
  Serial.println();
}

void setup() {
  Serial.begin(9600);
  
  if (!cap.begin(MPR121_ADDR)) {
    Serial.println("MPR121 not found!");
    while (1);
  }
  
  Serial.println("Diagnostics mode");
  Serial.println("Don't touch the electrodes for 1 second...");
  delay(1000);
}

void loop() {
  printDiagnostics();
  delay(2000);
}
```

## 트러블슈팅

### 일반적인 문제와 해결책

#### 1. MPR121이 감지되지 않음

```cpp
// I²C 스캐너로 주소 확인
void scanI2C() {
  Serial.println("Scanning I²C bus...");
  
  for (uint8_t addr = 1; addr < 127; addr++) {
    Wire.beginTransmission(addr);
    uint8_t error = Wire.endTransmission();
    
    if (error == 0) {
      Serial.print("Device found at 0x");
      Serial.println(addr, HEX);
    }
  }
}
```

#### 2. 터치 감도 조정

```cpp
// 낮은 감도 (안정적, 덜 민감)
cap.setThresholds(20, 10);

// 중간 감도 (기본)
cap.setThresholds(12, 6);

// 높은 감도 (매우 민감)
cap.setThresholds(4, 2);
```

#### 3. 잘못된 터치 감지 (False Positive)

```cpp
// 디바운싱 추가
unsigned long lastTouchTime[12] = {0};
const unsigned long DEBOUNCE_DELAY = 50;

bool isValidTouch(uint8_t electrode) {
  unsigned long currentTime = millis();
  
  if (currentTime - lastTouchTime[electrode] > DEBOUNCE_DELAY) {
    lastTouchTime[electrode] = currentTime;
    return true;
  }
  
  return false;
}
```

## 성능 최적화

### 1. 폴링 주기 최적화

```cpp
// 빠른 응답 필요 시
delay(10);  // 10ms

// 일반적인 사용
delay(50);  // 50ms

// 저전력 모드
delay(100);  // 100ms
```

### 2. 인터럽트 사용으로 CPU 부하 감소

인터럽트를 사용하면 지속적인 폴링이 필요 없어 CPU 사용률이 낮아집니다.

### 3. 배치 읽기

```cpp
// 개별 읽기 (느림)
for (int i = 0; i < 12; i++) {
  data[i] = cap.filteredData(i);
}

// 배치 읽기 (빠름) - 라이브러리가 지원하는 경우
// touched() 함수는 한 번에 모든 상태를 읽어옴
uint16_t touched = cap.touched();
```

## 참고 자료

- [Adafruit MPR121 라이브러리](https://github.com/adafruit/Adafruit_MPR121)
- [MPR121 데이터시트](https://www.nxp.com/docs/en/data-sheet/MPR121.pdf)
- [Arduino Wire 라이브러리](https://www.arduino.cc/en/Reference/Wire)

---

*이 가이드는 MPR121을 아두이노에서 사용하기 위한 기본적인 구현 방법을 다룹니다. 실제 프로젝트에서는 애플리케이션의 특성에 맞게 코드를 조정해야 합니다.*
