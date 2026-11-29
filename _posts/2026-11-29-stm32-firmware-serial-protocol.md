---
layout: post
title: "임베디드 학습 기록 11 — STM32 Firmware와 Serial Protocol 설계"
date: 2026-11-29 22:33:00 +0900
categories: [embedded, fundamentals]
tags: [STM32, STM32CubeIDE, HAL, GPIO, UART, Timer, Interrupt, PWM, Encoder, ADC, SerialProtocol]
excerpt: "ROS 2 PC 애플리케이션과 관절 제어 하드웨어를 연결하기 위해 STM32 HAL, UART, Timer, PWM, Encoder 및 직렬 통신 프로토콜의 학습 범위를 정리한다."
---

## 1. 학습 목표

이번 주차의 펌웨어 학습 주제는 STM32 기반 제어기와 PC 사이의 명령·상태 통신이다.

ROS 2는 PC 측 로봇 애플리케이션과 미들웨어를 담당하고, STM32는 모터 Driver 및 Encoder와 가까운 하드웨어 제어를 담당하도록 역할을 나누는 것이 목표다.

학습 목표:

- STM32 Nucleo-F446RE와 STM32CubeIDE 개발 흐름 이해
- HAL 기반 GPIO 및 UART 제어
- Timer와 Interrupt의 역할 이해
- PWM 출력의 원리 이해
- Encoder 입력과 ADC의 활용 이해
- PC와 MCU 사이의 패킷 구조 설계
- Checksum, Timeout, Error Handling을 포함한 통신 안정성 확보

**진행 상태:** 이번 글은 사전 이론 및 실습 계획이다. UART 송수신, PWM 출력, Encoder 입력은 아직 실습 완료로 기록하지 않는다.

## 2. 시스템에서 STM32가 맡을 역할

이번 프로젝트에서 STM32는 PC의 ROS 2 노드와 모터 Driver 사이의 하드웨어 제어 계층을 담당하도록 설계한다.

```text
ROS 2 Application (PC)
        |
        v
ROS 2 Hardware Interface / Serial Bridge
        |
        v
USB-UART / UART
        |
        v
STM32 Firmware
        |
        +-------------------+
        |                   |
        v                   v
Motor Driver             Encoder
        |                   |
        v                   v
      Motor            Position Feedback
```

PC는 목표 명령을 전달하고, STM32는 패킷을 검증한 뒤 하드웨어 제어 출력으로 변환한다. Encoder 또는 다른 센서에서 얻은 상태는 반대 방향으로 전달한다.

실제 모터 구동 전에는 전원, 전류 제한, 비상 정지, 기계적 고정, 드라이버 호환성을 별도로 확인해야 한다. 소프트웨어 통신이 성공했다고 해서 하드웨어가 안전하게 구동된다는 뜻은 아니다.

## 3. STM32와 STM32CubeIDE

STM32는 STMicroelectronics의 32-bit microcontroller 제품군이다.

STM32CubeIDE는 프로젝트 설정, 코드 편집, 빌드, 디버깅을 지원하는 개발 환경이다. STM32CubeMX 기능을 통해 MCU의 Pinout과 Peripheral 설정을 구성할 수 있다.

이번 계획의 대상 보드는 STM32 Nucleo-F446RE다. 실제 보드 리비전과 사용 가능한 핀, 타이머 채널, UART 인스턴스는 보드 문서와 회로도를 기준으로 확인해야 한다.

## 4. HAL과 GPIO

HAL(Hardware Abstraction Layer)은 MCU 주변장치를 비교적 일관된 API로 제어하도록 돕는 라이브러리 계층이다.

GPIO는 General Purpose Input/Output의 약자로, MCU의 핀을 입력 또는 출력으로 사용한다.

예시:

- LED를 켜고 끄는 Digital Output
- 버튼 입력을 읽는 Digital Input
- Driver Enable 핀 제어
- Limit Switch 상태 확인

GPIO는 주변장치 제어의 가장 기본적인 출발점이다.

## 5. UART Serial Communication

UART는 비동기 직렬 통신 방식이다. 송신기와 수신기가 별도의 clock 선을 공유하지 않고, 약속된 baud rate와 frame format을 기준으로 데이터를 주고받는다.

주요 설정:

- Baud rate: 초당 전송 심볼 속도
- Data bits: 데이터 비트 수
- Parity: 오류 검출을 위한 패리티 설정
- Stop bits: 프레임 종료 비트
- TX: 송신
- RX: 수신

PC와 STM32를 UART로 연결하면 PC에서 관절 명령을 보내고 STM32에서 상태 응답을 돌려받을 수 있다.

UART는 전기적 인터페이스와 논리 프로토콜을 구분해야 한다. USB-UART 변환기를 사용하는 경우 MCU의 UART 핀 전압 레벨과 변환기 사양이 호환되는지 확인해야 한다.

## 6. Timer와 Interrupt

Timer는 MCU 내부에서 일정한 시간 기준을 만들거나 입력 신호의 시간을 측정하는 주변장치다.

활용 예:

- 일정 주기의 제어 루프 실행
- PWM 생성
- Encoder 입력 측정
- 이벤트 발생 시 Interrupt 요청

Interrupt는 특정 이벤트가 발생했을 때 CPU가 현재 흐름을 잠시 중단하고 정해진 Interrupt Service Routine(ISR)을 실행하도록 하는 방식이다.

ISR은 가능한 한 짧게 유지해야 한다. 긴 계산이나 blocking 통신을 ISR 안에서 수행하면 다른 중요한 이벤트의 처리가 늦어질 수 있다. 필요한 데이터만 저장하고, 실제 처리는 main loop나 RTOS Task에서 수행하는 구조를 고려한다.

## 7. PWM, ADC, Encoder

### 7.1 PWM

PWM(Pulse Width Modulation)은 일정 주기의 디지털 신호에서 High 상태의 비율을 조절하는 방식이다.

주요 파라미터:

- Frequency: PWM 반복 주파수
- Period: 한 주기의 시간
- Duty Cycle: 한 주기 중 High 상태의 비율

Motor Driver가 PWM 입력을 지원하면 Duty Cycle을 조절해 모터 구동 출력을 제어할 수 있다. 단, 실제 모터 속도와 Duty Cycle은 부하, 전원, Driver, 모터 특성에 따라 달라진다.

### 7.2 ADC

ADC(Analog-to-Digital Converter)는 아날로그 전압을 디지털 값으로 변환한다.

활용 예:

- 전류 센서 출력 읽기
- 전압 측정
- 아날로그 센서 입력
- 온도 센서 입력

ADC의 분해능, 기준 전압, 입력 범위, 샘플링 시간은 MCU와 회로 설계에 따라 확인해야 한다.

### 7.3 Encoder

Encoder는 모터 또는 관절의 회전 위치를 측정한다.

Incremental Quadrature Encoder는 A/B 두 채널의 위상 차이를 이용해 회전 방향과 펄스 수를 판별할 수 있다. MCU의 Timer Encoder Mode를 사용하면 펄스 카운트를 하드웨어로 처리할 수 있다.

펄스 수를 실제 회전각으로 변환하려면 Encoder PPR/CPR, x1/x2/x4 카운팅 방식, 감속비, 측정 위치(모터축 또는 출력축)를 함께 고려해야 한다.

## 8. PC와 MCU 사이의 패킷 구조

UART는 바이트 스트림을 전달할 뿐, 애플리케이션 수준에서 한 명령이 어디서 시작하고 끝나는지 자동으로 정의하지 않는다.

따라서 별도의 패킷 규약이 필요하다.

예시 패킷:

```text
+--------+---------+---------+----------+----------+
| Header | Command | Length  | Payload  | Checksum |
+--------+---------+---------+----------+----------+
```

각 필드의 역할:

| 필드 | 역할 |
|---|---|
| Header | 패킷 시작 식별 |
| Command | 명령 종류 구분 |
| Length | Payload 길이 |
| Payload | 위치/속도 명령 또는 상태 데이터 |
| Checksum | 전송 데이터 오류 검출 |

예를 들어 명령 패킷에는 목표 관절 번호와 목표 위치, 속도 제한 등을 담을 수 있다. 실제 패킷의 바이트 순서, 정수/실수 표현, endian, 단위, 최대 길이, 버전 필드는 명확하게 정의해야 한다.

Checksum은 전송 중 데이터 손상을 검출하는 데 사용한다. CRC를 사용할 경우 CRC 종류, 초기값, polynomial, 입력/출력 반전, byte order까지 송수신 양쪽에서 동일하게 정의해야 한다.

## 9. Timeout과 Error Handling

통신이 정상일 때만 설계하면 실제 시스템에서 문제가 발생했을 때 대응할 수 없다.

필요한 오류 조건:

- Header 불일치
- Length 범위 초과
- Checksum 오류
- 알 수 없는 Command
- 응답 Timeout
- 연속된 패킷 누락
- 센서 데이터 범위 초과
- MCU 재시작 또는 연결 해제

특히 Timeout이 발생했을 때 마지막 명령을 무기한 유지할지, 출력을 비활성화할지, 안전 정지 상태로 전환할지는 시스템 안전 요구사항에 따라 설계해야 한다.

실제 모터를 제어하는 경우 통신 장애 시 안전 상태를 명확히 정의하고, 소프트웨어 외부의 하드웨어 비상 정지 경로도 고려해야 한다.

## 10. 실습 계획

아직 수행하지 않은 실습:

1. STM32CubeIDE 프로젝트 생성 및 보드 설정
2. GPIO Output으로 LED 제어
3. GPIO Input으로 버튼 상태 읽기
4. UART 송신 및 수신
5. PC Python 프로그램과 MCU 간 간단한 명령/응답 교환
6. Timer 주기 설정과 Interrupt 확인
7. PWM 출력 확인
8. Encoder 입력 또는 테스트 펄스 카운트
9. Header, Length, Payload, Checksum을 포함한 패킷 parser 구현
10. 잘못된 패킷과 Timeout 상황 테스트

## 11. 완료 기준

- MCU가 UART로 PC 명령을 수신할 수 있다.
- 패킷의 Header, Length, Checksum을 검증할 수 있다.
- 유효한 명령만 제어 로직으로 전달한다.
- 상태 응답을 PC로 다시 보낼 수 있다.
- Timeout 및 통신 오류를 감지하고 정의된 안전 상태로 전환한다.
- PWM과 Encoder의 기본 동작을 확인한다.

## 12. ROS 2와 연결할 다음 단계

최종 구조에서는 PC의 ROS 2 Hardware Interface 또는 Serial Bridge가 ROS 2 명령을 MCU 패킷으로 변환한다.

반대로 MCU 상태 패킷은 ROS 2의 Joint State로 변환해 상위 시스템에 제공한다.

```text
ROS 2 Joint Command
        |
        v
Serial Bridge / Hardware Interface
        |
        v
UART Command Packet
        |
        v
STM32 Firmware
        |
        v
Motor Driver

Encoder Feedback
        |
        v
STM32 State Packet
        |
        v
Serial Bridge
        |
        v
ROS 2 JointState
```

이렇게 하면 ROS 2 애플리케이션은 MCU의 세부 UART 패킷 구조와 분리되고, 나중에 시뮬레이터 Backend와 실제 하드웨어 Backend를 교체할 수 있다.

---

*학습 목표 환경: STM32 Nucleo-F446RE / STM32CubeIDE / ROS 2 Humble*
