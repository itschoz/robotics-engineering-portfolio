---
layout: post
title: "ROS 2 학습 기록 10 — ros2_control과 Hardware Abstraction"
date: 2026-11-29 21:32:00 +0900
categories: [ros2, control]
tags: [ROS2, ros2_control, ControllerManager, HardwareInterface, JointStateBroadcaster, JointTrajectoryController]
excerpt: "ROS 2 제어 아키텍처에서 Controller Manager, Controller, Hardware Interface, Command Interface와 State Interface의 역할을 정리한다. 실습 전 이론 및 구현 계획을 포함한다."
---

## 1. 학습 목표

이번 주차의 계획 주제는 ros2_control과 Hardware Abstraction이다.

현재까지는 Virtual Encoder가 JointState를 발행하고, 별도로 만든 Python 함수가 관절 위치를 이용해 FK를 계산하는 구조를 다뤘다. 다음 단계에서는 관절 명령을 실제 하드웨어나 시뮬레이터로 전달하고, 그 결과를 다시 상태로 받아오는 제어 구조를 이해해야 한다.

학습 목표:

- ros2_control의 전체 아키텍처 이해
- Controller Manager와 Controller의 역할 구분
- Hardware Interface가 하드웨어 세부 구현을 추상화하는 방식 이해
- Command Interface와 State Interface 구분
- Joint State Broadcaster와 Joint Trajectory Controller의 역할 이해
- 시뮬레이터와 실제 MCU를 동일한 상위 제어 구조에 연결하는 방법 설계

**진행 상태:** 이번 글은 이론 정리 및 실습 계획이다. Controller 로드, 활성화, trajectory 명령 전송은 아직 실행하지 않았다.

## 2. ros2_control이 필요한 이유

로봇 제어 프로그램이 모터 제조사나 통신 방식에 직접 종속되면 하드웨어를 바꿀 때 상위 애플리케이션까지 크게 수정해야 한다.

예를 들어 상위 ROS 2 애플리케이션이 Joint 1에 목표 위치를 전달한다고 가정하자.

하드웨어마다 다음 구현은 달라질 수 있다.

- CAN, EtherCAT, UART 등 통신 방식
- 모터 드라이버 명령 형식
- Encoder 데이터의 단위와 해상도
- 모터 전류와 토크 변환
- 상태 읽기 주기와 오류 처리

ros2_control은 Controller와 실제 장치 사이에 표준화된 Hardware Interface 계층을 둬 상위 제어 로직과 하드웨어 구현을 분리할 수 있도록 한다.

## 3. 전체 아키텍처

```text
ROS 2 Application
       |
       v
Controller
       |
       v
Controller Manager
       |
       v
Hardware Interface
       |
       +----------------------+
       |                      |
       v                      v
Simulation Backend      Physical Hardware
(MuJoCo 등)              (STM32 / Motor Driver)
       |                      |
       +----------+-----------+
                  |
                  v
             State Feedback
```

Controller는 목표 명령을 처리하고, Hardware Interface는 명령을 장치에 전달하며 실제 상태를 읽어 Controller에 제공한다.

핵심은 상위 Controller가 특정 모터의 UART 패킷이나 MCU 레지스터를 직접 알 필요가 없도록 경계를 만드는 것이다.

## 4. 주요 구성 요소

### 4.1 Controller Manager

Controller Manager는 ros2_control의 중심 관리 구성 요소다.

주요 역할:

- Controller의 로드와 언로드
- Controller의 configure 및 activate/deactivate lifecycle 관리
- Hardware Component 관리
- Controller가 사용할 State / Command Interface 관리
- 주기적인 read-update-write 제어 루프 실행

개념적인 제어 주기는 다음과 같다.

1. Hardware Interface에서 현재 상태 읽기
2. Controller가 상태를 바탕으로 명령 계산
3. Hardware Interface를 통해 명령 쓰기

실제 실행 주기와 스레드 구성은 설정과 하드웨어 구현에 따라 달라진다.

### 4.2 Hardware Interface

Hardware Interface는 ros2_control과 실제 하드웨어 사이의 추상화 계층이다.

일반적으로 하드웨어 플러그인은 다음과 같은 기능을 제공한다.

- State Interface export: 하드웨어에서 읽은 상태 제공
- Command Interface export: Controller가 쓸 수 있는 명령 인터페이스 제공
- read(): 하드웨어 상태 읽기
- write(): 하드웨어로 명령 전달

예를 들어 STM32 기반 관절 Driver라면 Hardware Interface 내부에서 UART 패킷을 보내고 응답을 해석할 수 있다. Controller는 UART 패킷의 구체적인 형식을 알 필요가 없다.

### 4.3 State Interface와 Command Interface

두 인터페이스는 반드시 구분해야 한다.

| 구분 | 의미 | 예시 |
|---|---|---|
| State Interface | 하드웨어에서 읽어온 현재 상태 | position, velocity, effort |
| Command Interface | 하드웨어에 전달할 목표 또는 제어 명령 | position, velocity, effort |

예를 들어 position command interface는 목표 관절 위치를 전달하고, position state interface는 실제 측정 또는 추정된 관절 위치를 제공한다.

명령값과 피드백값은 같은 값이라고 가정하면 안 된다. 제어 시스템은 목표와 실제 상태의 차이를 관측해야 한다.

### 4.4 Joint State Broadcaster

Joint State Broadcaster는 Hardware Interface에서 제공되는 관절 상태를 ROS 2의 JointState 메시지로 발행하는 Controller다.

일반적으로 다음과 같은 상태 정보를 ROS 2 Topic으로 제공한다.

- 관절 이름
- position
- velocity
- effort

현재 직접 구현한 Virtual Encoder가 `/joint_states`를 발행하는 역할과 개념적으로 연결된다. 다만 실제 ros2_control 구성에서는 상태가 Hardware Interface에서 Controller Manager로 전달되고 Broadcaster가 이를 발행한다.

### 4.5 Joint Trajectory Controller

Joint Trajectory Controller는 관절의 목표 궤적을 받아 시간에 따른 관절 명령을 생성하는 Controller다.

예를 들어 6개 관절에 대해 다음과 같은 목표를 전달할 수 있다.

- 시작 시점의 관절 위치
- 목표 시점의 관절 위치
- 각 시점의 속도 또는 가속도 조건(지원되는 설정에 따라)

단일 목표 위치만 즉시 전달하는 것과 달리, trajectory는 시간에 따른 목표 상태의 흐름을 표현한다.

실제 제어 결과는 Controller 설정, command interface, 하드웨어 성능과 제한에 따라 달라진다.

## 5. Position / Velocity / Effort Interface

ros2_control에서 흔히 다루는 command/state interface는 다음과 같다.

| Interface | 의미 | 단위 예시(회전 관절) |
|---|---|---|
| position | 관절 위치 | rad |
| velocity | 관절 속도 | rad/s |
| effort | 관절 토크 | N·m |

모든 로봇이 모든 인터페이스를 지원하는 것은 아니다. Hardware Interface가 실제로 제공하는 인터페이스와 Controller가 요구하는 인터페이스가 일치해야 한다.

예를 들어 모터 Driver가 목표 속도만 지원한다면 position command를 직접 전달할 수 있다고 가정해서는 안 된다. 상위에서 위치 제어기를 구성해 속도 명령으로 변환하거나, 하드웨어 측 기능을 확인해야 한다.

## 6. Command와 State를 분리해야 하는 이유

실제 로봇에서 목표값과 현재 상태는 다를 수 있다.

예를 들어:

- 목표 위치: 1.0 rad
- Encoder 측정 위치: 0.82 rad
- 위치 오차: 0.18 rad

Controller는 목표값을 전달하고, Hardware Interface는 실제 상태를 읽어온다. 제어기는 이 차이를 바탕으로 다음 제어 명령을 계산한다.

이 구분은 고장 감지에도 중요하다. 목표값을 보냈는데 상태가 변하지 않거나, 통신이 끊겨 상태가 갱신되지 않으면 오류 조건으로 처리할 수 있다.

## 7. 이번 프로젝트에 적용할 구조

최종 프로젝트에서는 상위 ROS 2 애플리케이션과 하위 Backend를 분리하는 것을 목표로 한다.

```text
ROS 2 Joint Command
        |
        v
Controller Manager
        |
        v
Hardware Interface
        |
        +------------------+
        |                  |
        v                  v
MuJoCo Backend        STM32 Backend
        |                  |
        v                  v
Simulated State       Encoder Feedback
        |                  |
        +--------+---------+
                 |
                 v
           Joint State
```

MuJoCo와 STM32가 동일한 상위 인터페이스를 제공하면 상위 애플리케이션을 크게 바꾸지 않고 시뮬레이션과 실제 하드웨어를 전환할 수 있다.

## 8. 실습 계획과 완료 기준

아직 수행하지 않은 실습은 다음과 같다.

1. ROS 2 Humble 환경에서 ros2_control 관련 패키지와 예제 확인
2. Robot Description에 ros2_control 설정 추가
3. Controller Manager 실행
4. Joint State Broadcaster 로드 및 활성화
5. Joint Trajectory Controller 로드 및 활성화
6. 목표 관절 trajectory 전달
7. 목표값과 JointState 피드백 비교
8. Controller 상태와 오류 로그 확인

완료 기준:

- Controller Manager가 Controller를 관리하는 방식을 설명할 수 있다.
- Command Interface와 State Interface를 구분할 수 있다.
- Hardware Interface가 하드웨어 세부 통신을 추상화하는 이유를 설명할 수 있다.
- 최소한의 관절 명령과 피드백 경로를 시뮬레이터에서 검증한다.

## 9. 현재 상태

| 항목 | 상태 |
|---|---|
| ros2_control 아키텍처 이론 정리 | 이번 글에서 정리 |
| Controller Manager 실습 | 미실습 |
| Hardware Interface 구현/설정 | 미실습 |
| Joint State Broadcaster | 미실습 |
| Joint Trajectory Controller | 미실습 |
| 목표 trajectory 전송 | 미실습 |
| 시뮬레이터 연동 | 미실습 |

---

*학습 환경 목표: ROS 2 Humble / MuJoCo / STM32 기반 관절 제어 시스템*
