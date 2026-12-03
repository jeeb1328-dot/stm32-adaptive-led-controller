# AutoLight Controller

STM32F103RB 기반의 주변 밝기 감지 및 LED 자동 밝기 제어 시스템입니다. ADC로 주변 밝기를 측정하고, 측정값에 따라 PWM으로 LED 밝기를 조절하는 것을 목표로 합니다.

## 프로젝트 개요

주변 조도 센서의 아날로그 전압을 읽고, 센서 값에 맞춰 LED 밝기를 자동으로 변경합니다. STM32의 ADC, 타이머, DMA 및 PWM 기능을 활용합니다.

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

## TIM3 - ADC Sampling Timer

- Timer Clock: 72MHz
- Prescaler (PSC): 71
- Auto Reload Register (ARR): 999
- Trigger Output: Update Event (TRGO)
- ADC Trigger Source: TIM3 TRGO
- Target Sampling Frequency: 1kHz
- Target Sampling Period: 1ms

- Sampling Frequency = 72MHz / ((71+1) × (999+1))
                     = 1000Hz

TIM3 하드웨어 트리거를 이용하여 일정한 주기로
ADC 변환을 수행하도록 설계했습니다.
실제 데이터 취득 및 검증은 DMA 연동 단계에서 진행합니다.

## 개발 진행 상황

- [x] CubeMX 기본 프로젝트 생성
- [x] 72 MHz 시스템 클럭 설정
- [x] PlatformIO 개발 환경 구성
- [x] GPIO 구현
- [x] UART 구현
- [x] ADC 구현
- [x] TIM3 1 kHz 트리거 구현
- [ ] DMA 연동
- [ ] PWM 20 kHz 출력
- [ ] 전체 시스템 통합
- [ ] Proteus 시뮬레이션
- [ ] Analog Discovery 2 실측 및 디버깅

## 시연 동영상

개발 완료 후 추가 예정입니다.
