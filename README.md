# AutoLight Controller

STM32F103RB 기반의 주변 밝기 감지 및 LED 자동 밝기 제어 시스템입니다. ADC로 주변 밝기를 측정하고, 측정값에 따라 PWM으로 LED 밝기를 자동 제어하도록 구현했습니다.

## 프로젝트 개요

주변 조도 센서의 아날로그 전압을 측정하고, 센서 값에 따라 LED 밝기를 자동으로 변경하는 시스템입니다. STM32의 ADC, TIMER, DMA, PWM, GPIO, UART 기능을 하나의 시스템으로 통합하여 구현했습니다.

조도 센서의 출력 전압을 모사하기 위해 Proteus에서는
가변저항을 사용하고, 실보드에서는 AD2 Wavegen을
이용하여 아날로그 입력 신호를 인가했습니다.

## 주요 기능

- ADC를 이용한 주변 밝기 측정
- TIM3 하드웨어 트리거 기반 1 kHz ADC 샘플링
- DMA Circular Mode를 이용한 자동 데이터 취득
- TIM1 기반 20 kHz PWM 출력 및 LED 밝기 제어
- 히스테리시스 기반 야간 표시 LED 제어(950 mV / 1050 mV)
- PB0 GPIO를 이용한 ADC 샘플링 주기 모니터링
- USART2를 이용한 실시간 시스템 상태 전송

## 목표 사양

| 항목 | 목표 설정 |
| --- | --- |
| MCU | STM32F103RB |
| SYSCLK | 72 MHz |
| ADC | ADC1, PA0, 1 kHz |
| PWM | TIM1_CH1, PA8, 20 kHz |
| TIMER | TIM3, 1 kHz TRGO |
| DMA | DMA1 Channel 1, Circular |
| GPIO | PA5, PB0 |
| UART | USART2, 115200 bps, 8N1 |

## 개발 환경

- STM32CubeMX
- VS Code + PlatformIO
- Nucleo-F103RB
- Proteus (STM32F103C8 시뮬레이션)
- Analog Discovery 2 (WaveForms)

## GPIO - Night Indicator and Sampling Monitor

- PA5: Night Indicator LED
- PB0: ADC Sampling Monitor
- GPIO Mode: Output Push Pull
- Initial State: LOW
- Night Mode ON Threshold: 950 mV
- Night Mode OFF Threshold: 1050 mV
- Expected PB0 Toggle Interval: 1 ms
- Expected PB0 Frequency: 500 Hz

입력 전압이 950 mV 미만이면 PA5의 야간 표시 LED를
활성화하고, 1050 mV 이상이면 비활성화하도록 구현했습니다.

두 임계값 사이에서는 이전 출력 상태를 유지하는
히스테리시스 제어 방식을 적용했습니다.

ADC 변환 결과의 DMA 전송이 완료될 때마다 PB0를
토글하여 외부에서 ADC 샘플링 주기를 측정할 수
있도록 구성했습니다.

## ADC - Light Sensor Input

- ADC: ADC1
- Input Channel: Channel 0
- Input Pin: PA0
- Resolution: 12-bit
- Data Alignment: Right Alignment
- Reference Voltage: 3.3 V (Nominal)
- ADC Clock: 12 MHz
- Sampling Time: 55.5 Cycles
- Continuous Conversion: Disabled
- External Trigger: TIM3 TRGO
- ADC Raw Value: 0~4095

PA0를 통해 입력되는 주변 조도 센서의 아날로그 전압을
12-bit 디지털 값으로 변환하도록 구현했습니다.

Proteus에서는 가변저항을 사용하고, 실보드에서는
AD2 Wavegen을 이용하여 입력 전압을 인가했습니다.

## TIM3 - ADC Sampling Timer

- Timer Clock: 72MHz
- Prescaler (PSC): 71
- Auto Reload Register (ARR): 999
- Trigger Output: Update Event (TRGO)
- ADC Trigger Source: TIM3 TRGO
- Target Sampling Frequency: 1kHz
- Target Sampling Period: 1ms

Sampling Frequency = 72MHz / ((71+1) × (999+1))
                   = 1000Hz

TIM3 하드웨어 트리거를 이용하여 일정한 주기로
ADC 변환을 수행하도록 설계했습니다.

DMA와 연동하여 ADC 변환 결과를 자동으로 취득하도록 구현했습니다. 

## DMA - ADC Automatic Data Acquisition

-  DMA Controller: DMA1
-  DMA Channel: Channel 1
-  DMA Request: ADC1
-  Direction: Peripheral to Memory
-  Mode: Circular
-  Peripheral Data Width: Half Word (16bit)
-  Memory Data Width: Half Word (16bit)
-  Peripheral Increment: Disabled
-  Memory Increment: Disabled
-  Buffer Size: 1
-  Priority: High

TIM3의 1kHz 하드웨어 트리거에 의해 ADC 변환이
수행되며, DMA를 통해 변환 결과를 메모리에
자동 저장하도록 구현했습니다.

DMA 전송 완료 콜백에서 PB0를 토글하고,
main 반복문에서 최신 ADC 데이터를 처리하여
야간 표시 LED 및 PWM LED 밝기를 제어하도록 구현했습니다.

## PWM - Automatic LED Brightness Control

-  Timer: TIM1
-  Timer Clock: 72 MHz
-  Channel: Channel 1
-  Output Pin: PA8
-  Prescaler (PSC): 0
-  Auto Reload Register (ARR): 3599
-  PWM Mode: PWM Mode 1
-  Output Polarity: LOW
-  PWM Frequency: 20 kHz
-  PWM Period: 50 us
-  Duty Cycle: 0~100%

PWM Frequency = 72 MHz / ((0+1) * (3599+1))
              = 20 kHz

PWM Period = 1 / 20000 Hz
           = 50 us

CCR1 = (4095 - ADC_RAW) * 3600 / 4095

Control Duty (%) = CCR1 / 3600 * 100

LOW Duty (%) = Control Duty (%)

HIGH Duty (%) = 100 - Control Duty (%)

PWM 출력 극성을 LOW로 설정했으므로
PWM 출력의 LOW 구간이 조명 제어의 활성 구간에 해당합니다.

ADC 측정값이 증가할수록 PWM 듀티가 선형적으로
감소하도록 설계하여 주변이 어두울수록 LED가 밝아지고,
주변이 밝을수록 LED가 어두워지도록 구현했습니다.

## UART - System Status Monitoring

- Peripheral: USART2
- TX Pin: PA2
- RX Pin: PA3
- Baud Rate: 115200 bps
- Data Bits: 8
- Parity: None
- Stop Bits: 1
- Hardware Flow Control: None
- Transmission Interval: 100 ms

USART2를 통해 ADC 측정값, 입력 전압,
PWM 듀티 및 야간 상태를 100 ms 간격으로
전송하도록 구성했습니다.

PC 시리얼 터미널을 통해 시스템의 동작 상태를
확인할 수 있도록 구현했습니다.

## Proteus 시뮬레이션 및 디버깅

시뮬레이션 환경

- MCU: STM32F103C8
- OSC Frequency: 72 MHz (Proteus 모델 설정값)
- Program File: PlatformIO에서 빌드한 firmware.elf

주요 검증 항목

- ADC 입력 전압에 따른 PWM 듀티 변화
- PWM 출력 주파수 20 kHz
- ADC 샘플링 주기 1 ms
- USART2 통신 (115200 bps)
- 야간 표시 LED 동작

## DEBUG 01. PWM LED 밝기 제어 반전 오류

**문제점**
ADC 입력 전압에 따른 LED 밝기 변화가 초기 설계 의도와 반대로 동작했습니다. 어두운 환경에서 LED가 소등되고, 밝은 환경에서 LED가 밝게 점등되는 현상이 발생했습니다.

**원인 분석**
UART로 출력되는 PWM 듀티 값과 실제 LED 점등 상태를 비교하여 PWM 출력 극성 설정에 문제가 있을 가능성을 확인했습니다.

**수정 사항**
STM32CubeMX에서 TIM1 Channel 1의 PWM Output Polarity를 HIGH에서 LOW로 변경하고, 코드 재생성 및 펌웨어 재빌드 후 Proteus 시뮬레이션 및 AD2로 다시 검증했습니다.

**Proteus 시뮬레이션 검증**
PWM 출력 극성 수정 후 시뮬레이션을 다시 수행했습니다.

어두운 환경에서는 LED가 밝게 점등되고,
밝은 환경에서는 LED가 소등되는 것을 확인했습니다.

**AD2 실보드 재검증**
proteus 시뮬레이션에서 수정한 PWM 출력 극성 설정이 실제 Nucleo-F103RB 보드에서도 정상적으로 동작하는지 확인하기 위해 AD2 기반 추가 검증을 수행했습니다.

이론적 듀티 계산 결과는 다음과 같습니다.

| 입력 설정 전압 | HIGH 듀티 | LOW 듀티 | 예상 밝기 |
| --- | --- | --- | --- |
| 0.33V | 10% | 90% | 밝음 |
| 1.65V | 50% | 50% | 중간 |
| 2.97V | 90% | 10% | 어두움 |

측정 결과, 입력 전압이 증가할수록 PWM 출력의 HIGH 구간이 증가하고 LOW 구간이 감소하는 것을 확인했습니다.

PWM 출력 극성이 LOW로 설정되어 있으므로 실제 조명 제어 듀티는 LOW 구간의 비율에 해당합니다.

**최종 결과**
PWM 출력 극성 설정이 실보드에서도 정상적으로
반영되었으며, 입력 전압이 증가할수록 제어 듀티가
선형적으로 감소하는 PWM 제어 알고리즘이
설계 의도에 맞게 동작함을 확인했습니다.

## DEBUG 02. 야간 표시 LED 출력 불안정

Analog Discovery 2를 활용하여 PWM 출력 주파수, ADC 샘플링 주기, UART 통신 및 야간 표시 LED의 동작을 검증했습니다.

**문제점**
입력 전압이 1 V 부근에서 변동할 때 야간 표시 LED의 출력이 불안정해지는 현상을 확인했습니다.

**원인 분석**
기존 소스코드에서 1000 mV의 단일 임계값을 사용하는 방식이 입력 전압의 미세한 변화에 민감하게 반응하는 원인으로 판단했습니다.

**수정 사항**
단일 임계값 기반 제어 방식의 출력 불안정 문제를
개선하기 위해 히스테리시스 제어 알고리즘을
적용했습니다.

- 수정 함수: Process_LightData()
- 기존 임계값: 1000 mV
- 변경 ON 임계값: 950 mV
- 변경 OFF 임계값: 1050 mV
- 히스테리시스 구간: 100 mV
- 기존 ADC, DMA, PWM 및 UART 제어 기능 유지

| 입력 전압 조건 | 야간 표시 LED 상태 |
| --- | --- |
| 950 mV 미만 | ON |
| 950 mV 이상, 1050 mV 미만 | 이전 상태 유지 |
| 1050 mV 이상 | OFF |

두 임계값 사이에서는 night_mode 변수의 이전
값을 유지하도록 조건문을 변경했습니다.

**AD2 실보드 검증**
입력 전압이 0.98 V ~ 1.02 V 사이에서 반복적으로 변동하더라도 야간 표시 LED가 안정적으로 유지되는 것을 확인했습니다.

또한 UART 모니터링을 통해 입력 전압이 감소할 때는 히스테리시스 구간에서 OFF 상태를 유지하고, 입력 전압이 증가할 때는 히스테리시스 구간에서 ON 상태를 유지하는 것을 확인했습니다.

**최종 결과**
히스테리시스 구간 내에서 이전 출력 상태가 유지되며, 임계전압 부근에서 발생하는 불필요한 출력 상태 전환이 억제됨을 확인했습니다.

## DEBUG 03. ADC 입력 노이즈에 따른 PWM 듀티 변동

**문제점**
기존 시스템은 ADC 변환값을 PWM 듀티 계산에 직접
사용하므로 입력 전압의 작은 변동에도 PWM 듀티가
변화하는 특성을 보입니다.

실제 주변 밝기가 일정하더라도 전기적 노이즈로 인해
ADC 입력 전압이 변동하면 PWM 제어 듀티가 불필요하게
변화할 수 있습니다.

이는 LED 밝기 제어의 안정성을 저하시키는 원인이
될 수 있으므로 개선이 필요하다고 판단했습니다.

**원인 분석**
기존 PWM 제어 알고리즘은 ADC 변환값을
별도의 필터링 과정 없이 직접 사용합니다.

따라서 입력 전압에 노이즈가 포함되면 ADC
변환값과 TIM1의 CCR1 값이 변동하고,
이에 따라 PWM 제어 듀티도 변동할 수 있습니다.

**DC 입력 전압별 측정 결과**
| 설정 전압 | 실측 전압 | HIGH 펄스 폭 | LOW 듀티 |
| --- | --- | --- | --- |
| 1.55V | 1.599V | 24.23 µs | 51.54% |
| 1.65V | 1.699V | 25.35 µs | 49.30% |
| 1,75V | 1.802V | 26.83 µs | 46.34% |

PWM 주기 50 µs를 기준으로 듀티를 계산했습니다.

실측 입력 전압이 203 mV 변화할 때 HIGH 펄스 폭은
2.60 µs, LOW 듀티는 5.20%p 변화했습니다.

**사인파 노이즈 입력 측정 결과**
- 최저 전압: 약 1.607 V
- 최고 전압: 약 1.808 V
- Peak-to-Peak Voltage: 201.05 mV
- 반주기: 5.014 ms
- 입력 주파수: 약 99.72 Hz

설정한 100 Hz, 100 mV 진폭의 노이즈 모사 신호가
ADC 입력에 인가되는 것을 확인하였습니다.

DC 측정 결과를 통해 작은 입력 전압 변화가
PWM 듀티에 영향을 미치는 것을 확인하였습니다.

사인파 입력 실험에서는 실제 노이즈 환경을 모사하기
위해 주기적인 입력 전압 변동을 인가했습니다.

**개선 방향**
ADC 입력 변동에 따른 PWM 출력 변화를 줄이기 위해
10개 샘플 기반 이동평균 필터를 적용할 예정입니다.

ADC 샘플링 주파수 1 kHz에서 10개 샘플의
평균을 계산하여 100 Hz 주기성 입력 변동을
감쇠시키고, 동일한 입력 조건에서 개선 효과를
검증합니다.

## 개발 진행 상황

- [x] CubeMX 기본 프로젝트 생성
- [x] 72 MHz 시스템 클럭 설정
- [x] PlatformIO 개발 환경 구성
- [x] GPIO 구현
- [x] UART 구현
- [x] ADC 구현
- [x] TIM3 1 kHz 트리거 구현
- [x] DMA 자동 데이터 취득 및 주변장치 연동
- [x] PWM 20 kHz 밝기 제어
- [X] 전체 시스템 통합
- [X] Proteus 시뮬레이션 및 디버깅
- [ ] 실보드 및 AD2 측정·디버깅
    - [x] 9-1. 실보드 기본 동작 측정 및 문제점 분석
    - [x] 9-2. 야간 표시 LED 히스테리시스 적용
    - [x] 9-3. AD2 기반 수정 효과 검증
    - [x] 9-4. AD2 기반 PWM 출력 극성 및 듀티 재검증
    - [x] 9-5. 입력 노이즈에 의한 PWM 듀티 변동 분석
    - [ ] 9-6. ADC 이동평균 필터 적용
    - [ ] 9-7. AD2 기반 이동평균 필터 적용 효과 검증
- [ ] 최종 보고서·영상·태그 제출

## 시연 동영상

개발 완료 후 YouTube 링크를 추가할 예정입니다.
