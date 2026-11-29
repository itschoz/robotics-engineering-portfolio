---
layout: post
title: "ROS 2 질문 노트 09 — FK, 좌표계, 관절 회전과 Joint Limit"
date: 2026-11-29 22:31:00 +0900
categories: [ros2, learning-notes]
tags: [ROS2, ForwardKinematics, CoordinateFrame, URDF, JointState, JointLimit, Transform]
excerpt: "6-DOF FK를 구현하며 확인한 Base frame과 Local frame, 관절 회전의 위치 영향, Tool Orientation, Joint Limit 관련 질문을 정리한다."
---

Lesson 09의 Forward Kinematics 구현과 관절 상태 검토 과정에서 확인한 개념을 질문과 답변 형식으로 정리한다.

## Q1. Joint 5의 origin이 (0.07, 0, 0)이라면 Joint 4가 회전할 때 이 값도 바뀔까?

아니다. Joint 5의 origin 값은 Parent Link인 link_4 frame 기준으로 정의된 local 값이다. link_4가 Base frame 기준으로 회전하더라도 URDF에 정의된 local origin 숫자 자체가 바뀌는 것은 아니다.

다만 같은 Joint 5 위치를 Base frame 기준으로 표현하면 link_4의 회전이 반영되므로 Base 기준 좌표는 달라질 수 있다.

따라서 좌표를 말할 때는 다음을 구분해야 한다.

- Local / Parent frame 기준: 모델에 정의된 상대 위치
- Base frame 기준: 로봇 기준 좌표계에서 계산한 절대적인 위치
- World frame 기준: 환경 또는 시뮬레이터 기준 좌표계에서 표현한 위치

## Q2. Joint 2가 +90° 회전하면 이후 Link는 어느 방향으로 움직일까?

현재 URDF에서 Joint 2의 axis는 Joint frame 기준 +Y축이다. Joint 2가 +90° 회전하면 그 이후 체인의 local +X 방향 offset은 Base frame 기준 -Z 방향으로 향한다.

여기서 +90°의 의미는 axis 방향을 기준으로 오른손 법칙을 적용한 양의 회전이다.

관절의 axis 값 자체는 Joint frame에서 정의된 값이며, 부모 프레임이 회전하면 Base frame에서 보이는 axis 방향도 함께 회전한다.

## Q3. Joint 2와 Joint 3을 각각 +90° 회전하면 왜 Tool이 Base -X 방향으로 이동할 수 있을까?

두 관절의 회전이 순서대로 누적되기 때문이다. Joint 3의 회전은 이미 Joint 2에 의해 방향이 바뀐 좌표계에서 적용된다.

따라서 각 관절의 회전을 독립적으로 더하는 방식으로 최종 위치를 구할 수 없다. 앞 관절의 Transform을 먼저 적용하고 뒤 관절의 Transform을 순서대로 곱해야 한다.

## Q4. Joint 4를 90° 회전했는데 Tool position이 변하지 않고 Orientation만 바뀐 이유는?

현재 모델에서 Joint 4의 회전축은 X축이고, Joint 5, Joint 6 및 Tool0까지 이어지는 offset도 해당 local X축 방향으로 놓여 있다.

X축을 중심으로 회전할 때 X축과 평행한 벡터는 변하지 않는다. 따라서 Tool의 Base frame 기준 position은 그대로일 수 있지만, Tool의 orientation은 회전한다.

관절을 회전하면 항상 Tool position이 변한다고 생각하면 안 된다. 실제 결과는 회전축과 이후 Link의 배치에 따라 달라진다.

## Q5. Joint 6을 90° 회전해도 Tool position이 그대로일 수 있을까?

그렇다. 현재 모델의 Joint 6 회전축은 local X축이고, tool_fixed_joint의 translation도 local X축 방향이다.

따라서 Joint 6을 X축 중심으로 회전해도 Tool까지의 고정 offset 벡터는 바뀌지 않는다. 하지만 Tool Orientation은 바뀐다.

## Q6. URDF에 Joint Limit이 정의되어 있으면 robot_state_publisher가 범위를 자동으로 제한할까?

아니다. URDF의 limit은 관절의 허용 범위를 기술하는 모델 정보다.

robot_state_publisher는 JointState와 URDF의 연결 구조를 이용해 TF를 계산하지만, 일반적으로 입력된 JointState를 자동으로 limit 안으로 clamp하지 않는다.

실제 제한은 Controller, Hardware Interface, Motor Driver, Safety Layer 등에서 검증하고 강제해야 한다.

## Q7. JointState의 name 배열 순서가 달라지면 어떻게 해야 할까?

배열 순서를 가정하지 않고 name을 기준으로 position을 매핑해야 한다.

예를 들어 name이 [joint_3, joint_1, joint_2]라면 position 배열도 같은 순서로 대응한다. FK Node는 관절 이름을 key로 사용해 각 관절의 값을 찾아야 한다.

## Q8. FK와 robot_state_publisher는 같은 일을 하는 것일까?

둘 다 기구학적 Transform을 계산한다는 점에서 관련이 있지만 목적과 출력이 다르다.

- robot_state_publisher: URDF와 JointState를 이용해 로봇 링크 사이의 TF를 발행한다.
- 직접 구현한 FK 함수: 관절 위치를 이용해 특정 끝단, 예를 들어 tool0의 Pose를 계산한다.

직접 만든 FK 결과를 robot_state_publisher의 tool0 TF와 비교하면 구현을 검증할 수 있다.

## Q9. JointState의 position이 URDF limit을 벗어나도 FK 계산은 가능한가?

수학적으로는 가능할 수 있다. 회전행렬은 limit 밖의 각도에도 계산할 수 있기 때문이다.

그러나 계산 가능하다는 것과 실제 로봇에서 유효한 관절 상태라는 것은 다르다. limit을 벗어난 값은 실제 로봇의 기계적 범위와 맞지 않을 수 있으므로 FK Node에서 입력 유효성을 별도로 검사해야 한다.

## 핵심 정리

- 좌표값은 항상 어느 frame 기준인지 명시한다.
- Joint origin은 Parent Link frame 기준이고 axis는 Joint frame 기준이다.
- 앞 관절의 회전은 하위 체인의 Base frame 기준 위치와 방향에 영향을 준다.
- Tool position이 유지되더라도 orientation은 바뀔 수 있다.
- URDF limit은 자동 안전 제어 기능이 아니며 별도 검증 계층이 필요하다.
- FK 구현의 최종 검증은 동일한 JointState에 대한 TF와 Pose 비교로 진행한다.

---

*학습 환경: ROS 2 Humble / 6-DOF URDF 모델*
