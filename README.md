# AutoLight Controller

STM32F103RB 기반의 ADC 입력 전압에 따른 LED 자동 밝기 제어 및 야간 표시 시스템입니다.

## 1. 프로젝트 개요

주변 조도 센서의 출력 전압을 모사한 아날로그 신호를
측정하고, 입력값에 따라 LED 밝기를 자동으로 제어하는
시스템입니다.

STM32의 ADC, TIMER, DMA, PWM, GPIO, UART 기능을
하나의 시스템으로 통합하여 구현했습니다.

Proteus에서는 가변저항을 사용하고, 실보드에서는
Analog Discovery 2(AD2)의 Wavegen을 이용하여
조도 센서의 출력 전압을 모사했습니다.

## 2. 주요 기능

- TIM3 하드웨어 트리거 기반 1 kHz ADC 샘플링
- DMA Circular Mode를 이용한 자동 데이터 취득
- TIM1 기반 20 kHz PWM 자동 밝기 제어
- 히스테리시스 기반 야간 표시 LED 제어
- 10개 샘플 기반 이동평균 필터를 이용한 PWM 제어 안정화
- PB0 GPIO를 이용한 ADC 샘플링 주기 모니터링
- USART2를 이용한 실시간 시스템 상태 전송

## 3. 사용 주변장치 및 핵심 설정값

| 구분 | 사용 주변장치 | 핵심 설정값 |
| --- | --- | --- |
| MCU | STM32F103RB | Nucleo-F103RB |
| System Clock | RCC | 72 MHz |
| ADC | ADC1 | 12-bit, Channel 0, 1 kHz |
| Sampling Timer | TIM3 | PSC = 71, ARR = 999, TRGO Update |
| DMA | DMA1 Channel 1 | Circular Mode, Half Word |
| PWM | TIM1 Channel 1 | 20 kHz, PSC = 0, ARR = 3599 |
| PWM Polarity | TIM1_CH1 | LOW |
| GPIO | PA5 | 야간 표시 LED |
| GPIO | PB0 | ADC 샘플링 모니터링 |
| UART | USART2 | 115200 bps, 8N1 |
| UART 전송 주기 | USART2 | 100 ms |
| 히스테리시스 | Software | ON: 950 mV 미만 / OFF: 1050 mV 이상 |
| 이동평균 필터 | Software | 최근 10개 ADC 샘플 |

필수 주변장치인 ADC, PWM, UART와 추가 주변장치인
GPIO, DMA를 연동하여 시스템을 구현했습니다.

## 4. 개발 환경

| 항목 | 사용 환경 |
| --- | --- |
| 개발 보드 | Nucleo-F103RB |
| 주변장치 설정 | STM32CubeMX |
| 개발 도구 | VS Code + PlatformIO |
| 개발 프레임워크 | STM32 HAL |
| 시뮬레이션 | Proteus (STM32F103C8) |
| 실보드 측정 | Analog Discovery 2 (WaveForms) |
| 버전 관리 | Git / GitHub |

## 5. 시스템 구성 및 데이터 흐름

```mermaid
flowchart TD
    A[가변저항 또는 AD2 Wavegen] --> C[ADC1 PA0]
    B[TIM3 1 kHz Trigger] --> C
    C --> D[DMA1 Channel 1]
    D --> E[PB0 Sampling Monitor]
    D --> F[10개 샘플 이동평균 필터]
    D --> G[ADC 원본값]
    F --> H[TIM1 PWM 20 kHz PA8]
    G --> I[전압 계산 및 히스테리시스]
    I --> J[PA5 Night LED]
    G --> K[USART2 상태 전송]
    H --> K
    J --> K
```

### 입력 및 출력 동작 요약

1. 가변저항 또는 AD2 Wavegen을 통해 0~3.3 V의
   아날로그 입력 신호를 인가합니다.

2. TIM3의 1 kHz 하드웨어 트리거에 따라 ADC1에서
   입력 전압을 12-bit 디지털 값으로 변환합니다.

3. DMA를 이용하여 ADC 변환값을 자동으로 저장하고,
   변환 결과의 DMA 전송이 완료될 때마다 PB0를
   토글합니다.

4. 최근 10개 ADC 샘플의 이동평균값을 이용하여
   TIM1의 20 kHz PWM 제어 듀티를 계산합니다.

5. ADC 원본값을 이용한 히스테리시스 제어를 통해
   PA5의 야간 표시 LED를 제어합니다.

6. USART2를 통해 ADC 측정값, 입력 전압,
   PWM 듀티 및 야간 상태를 100 ms 간격으로 전송합니다.

## 6. 핀맵 및 하드웨어 연결

| MCU 핀 | Nucleo 핀 | 주변장치 | 역할 |
| --- | --- | --- | --- |
| PA0 | A0 | ADC1_IN0 | 아날로그 전압 입력 |
| PA8 | D7 | TIM1_CH1 | PWM 출력 |
| PA5 | D13 | GPIO Output | 야간 표시 LED |
| PB0 | A3 | GPIO Output | ADC 샘플링 모니터링 |
| PA2 | D1 | USART2_TX | UART 데이터 송신 |
| PA3 | D0 | USART2_RX | UART 데이터 수신 |
| GND | GND | - | 공통 접지 |

## 7. 주요 제어 알고리즘

### PWM 자동 밝기 제어

TIM1의 PWM 출력 극성을 LOW로 설정하고,
ADC 이동평균값이 증가할수록 PWM 제어 듀티가
선형적으로 감소하도록 구현했습니다.

- PWM Frequency = 72 MHz / (1 × 3600) = 20 kHz
- PWM Period = 50 µs
- CCR1 = (4095 - ADC_FILTERED) × 3600 / 4095
- Control Duty (%) = CCR1 / 3600 × 100
- LOW Duty (%) = Control Duty (%)
- HIGH Duty (%) = 100 - Control Duty (%)

ADC_FILTERED는 ADC 이동평균값을 의미합니다.

| 입력 전압 | 이론적 제어 듀티 | 예상 LED 밝기 |
| --- | --- | --- |
| 0 V | 100% | 최대 밝기 |
| 1.65 V | 약 50% | 중간 밝기 |
| 3.3 V | 0% | 소등 |

### 히스테리시스 기반 야간 표시 LED 제어

입력 전압이 임계값 부근에서 변동할 때 발생하는
불필요한 출력 상태 전환을 방지하기 위해
히스테리시스 제어 방식을 적용했습니다.

| 입력 전압 조건 | 야간 표시 LED 상태 |
| --- | --- |
| 950 mV 미만 | ON |
| 950 mV 이상, 1050 mV 미만 | 이전 상태 유지 |
| 1050 mV 이상 | OFF |

### 이동평균 필터

ADC 입력 노이즈에 따른 PWM 듀티 변동을 줄이기 위해
10개 샘플 기반의 이동평균 필터를 적용했습니다.

ADC 샘플링 주파수 1 kHz에서 10개 샘플을 평균화하여
100 Hz 주기성 입력 변동의 영향을 줄이도록 설계했습니다.

ADC 원본값은 전압 계산 및 히스테리시스 제어에
사용하고, 이동평균값은 PWM 듀티 계산에만 적용했습니다.

## 8. Proteus 시뮬레이션

실보드에 사용되는 STM32F103RB 대신 Proteus의
STM32F103C8 모델을 이용하여 시뮬레이션을 수행했습니다.

두 MCU의 공통 주변장치 및 GPIO 핀을 이용하여
시스템의 주요 기능을 검증했습니다.

| 항목 | 시뮬레이션 설정 |
| --- | --- |
| MCU | STM32F103C8 |
| OSC Frequency | 72 MHz (Proteus 모델 설정값) |
| Program File | firmware.elf |
| ADC 입력 | 가변저항 |
| UART 확인 | Virtual Terminal |
| 출력 확인 | LED 및 Oscilloscope |

### 시뮬레이션 검증 결과

- ADC 입력 전압에 따른 PWM 제어 듀티 변화 확인
- 입력 전압 증가에 따른 LED 밝기 감소 확인
- USART2를 통한 시스템 상태 출력 확인
- 야간 표시 LED 동작 확인

**시뮬레이션 자료**

- [Proteus 회로 및 시뮬레이션 결과](docs/proteus%20simulation)

## 9. AD2 실보드 검증

Nucleo-F103RB와 Analog Discovery 2를 이용하여
주요 주변장치 및 통합 시스템의 동작을 검증했습니다.

### AD2 연결 구성

| AD2 / PC | Nucleo 핀 | 역할 |
| --- | --- | --- |
| Wavegen W1 | PA0 / A0 | ADC 입력 신호 생성 |
| Scope CH1 | PA8 / D7 | PWM 주파수 및 듀티 측정 |
| Scope CH2 | PB0 / A3 | ADC 샘플링 주기 측정 |
| Static I/O | PA5 / D13 | 야간 표시 LED 상태 확인 |
| PC Serial Terminal | USART2 | 시스템 상태 확인 |
| GND | GND | 공통 접지 |

측정 목적에 따라 Oscilloscope 채널 연결을 변경하여
입력 전압과 PWM 출력 및 야간 표시 LED의 동작을
추가로 검증했습니다.

### 주요 검증 결과

| 검증 항목 | 목표 사양 | 검증 결과 |
| --- | --- | --- |
| ADC 샘플링 | 1 kHz / 1 ms | PB0 토글을 통한 샘플링 주기 확인 |
| PB0 출력 | 500 Hz | 샘플링 모니터링 파형 확인 |
| PWM 출력 | 20 kHz / 50 µs | PWM 주파수 및 주기 확인 |
| PWM 듀티 | 0~100% | 입력 전압에 따른 듀티 변화 확인 |
| UART | 115200 bps, 8N1 | 시리얼 터미널 데이터 수신 확인 |
| 야간 표시 LED | 히스테리시스 제어 | 임계값 부근 출력 안정화 확인 |
| 이동평균 필터 | 10개 샘플 | 두 측정 지점에서 약 50% 듀티 확인 |

실보드에서는 PWM 출력 파형을 이용하여
밝기 제어 신호의 동작을 검증했습니다.

**실보드 측정 자료**

- [AD2 기본 측정 결과](docs/measurements)

## 10. 디버깅 및 문제 해결 기록

| 구분 | 발생 문제 | 수정 사항 | 검증 결과 |
| --- | --- | --- | --- |
| DEBUG 01 | PWM LED 밝기 제어 반전 | PWM Output Polarity HIGH → LOW | 설계 의도에 맞는 제어 듀티 확인 |
| DEBUG 02 | 1 V 부근 야간 LED 출력 불안정 | 950 mV / 1050 mV 히스테리시스 적용 | 불필요한 출력 상태 전환 억제 |
| DEBUG 03 | ADC 입력 노이즈에 따른 PWM 듀티 변동 | 10개 샘플 이동평균 필터 적용 | 측정한 두 지점에서 약 50% 듀티 유지 확인 |

### DEBUG 01. PWM 출력 극성 수정

PWM 출력 극성을 HIGH에서 LOW로 변경하고,
Proteus 시뮬레이션 및 AD2 실보드 측정을 통해
입력 전압에 따른 PWM 제어 듀티를 재검증했습니다.

- [PWM 출력 극성 및 듀티 재검증](docs/debugging/9-4_pwm_polarity)

### DEBUG 02. 히스테리시스 적용

기존 1000 mV 단일 임계값을 950 mV 및 1050 mV의
두 임계값으로 변경하여 야간 표시 LED의 불필요한
출력 상태 전환을 억제했습니다.

- [히스테리시스 수정 전후 측정 자료](docs/debugging/9-3_hysteresis_verification)

### DEBUG 03. 이동평균 필터 적용

ADC 입력 노이즈에 따른 PWM 듀티 변동을 줄이기 위해
10개 샘플 기반 이동평균 필터를 적용했습니다.

필터 적용 후 약 200 mV의 주기적인 입력 전압 변동에도
측정한 두 지점에서 PWM 제어 듀티가 약 50% 부근으로
유지되는 것을 확인했습니다.

필터 적용 전후 PWM 측정 방식의 차이 및 측정 해상도의
한계로 인해 정량적인 노이즈 감소율은 산출하지 않았습니다.

- [필터 적용 전 측정 자료](docs/debugging/9-5_pwm_noise_analysis)
- [필터 적용 후 측정 자료](docs/debugging/9-7_moving_average_verification)

세부적인 원인 분석, 코드 수정 과정, 측정 결과 및
실험 한계는 최종 보고서에 정리합니다.

## 11. 개발 진행 상황

- [x] CubeMX 기본 프로젝트 생성
- [x] 72 MHz 시스템 클럭 설정
- [x] PlatformIO 개발 환경 구성
- [x] GPIO 구현
- [x] UART 구현
- [x] ADC 구현
- [x] TIM3 1 kHz 트리거 구현
- [x] DMA 자동 데이터 취득 및 주변장치 연동
- [x] PWM 20 kHz 밝기 제어
- [x] 전체 시스템 통합
- [x] Proteus 시뮬레이션 및 디버깅
- [x] 실보드 및 AD2 측정·디버깅
    - [x] 9-1. 실보드 기본 동작 측정 및 문제점 분석
    - [x] 9-2. 야간 표시 LED 히스테리시스 적용
    - [x] 9-3. AD2 기반 수정 효과 검증
    - [x] 9-4. AD2 기반 PWM 출력 극성 및 듀티 재검증
    - [x] 9-5. 입력 노이즈에 의한 PWM 듀티 변동 분석
    - [x] 9-6. ADC 이동평균 필터 적용
    - [x] 9-7. AD2 기반 이동평균 필터 적용 효과 검증
- [x] 시연 동영상 업로드


## 12. 시연 동영상

- YouTube: https://youtu.be/SlPE1NLS_Lw
- 공개 방식: 비공개
- 담당 교수님 계정에 시청 권한 공유 완료
