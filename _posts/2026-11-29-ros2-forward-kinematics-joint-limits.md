---
layout: post
title: "ROS 2 학습 기록 09 — Forward Kinematics와 Joint Limit 검증"
date: 2026-11-29 21:30:00 +0900
categories: [ros2, fundamentals]
tags: [ROS2, Humble, ForwardKinematics, FK, JointState, URDF, JointLimit, Transform]
excerpt: "6-DOF 로봇의 관절 상태를 이용해 Tool Pose를 계산하는 Forward Kinematics를 구현하고, Joint Limit 및 ROS 2 연결의 남은 검증 항목을 정리한다."
---

## 1. 학습 목표

이번 학습에서는 앞서 URDF로 정의한 6-DOF 로봇 모델을 대상으로 Forward Kinematics(FK)를 구현한다.

목표는 다음과 같다.

- JointState의 관절 위치를 입력으로 사용한다.
- 각 관절의 origin과 axis를 이용해 관절별 Transform을 구성한다.
- Base frame 기준 Tool0의 위치와 방향을 계산한다.
- URDF Joint Limit과 현재 JointState의 유효성을 구분한다.
- 이후 FK 계산을 ROS 2 Node로 연결하고 robot_state_publisher의 TF와 비교할 기반을 만든다.

이번 기록은 Python FK 함수 구현과 일부 입력값 테스트까지의 진행 상황을 포함한다. ROS 2 Subscriber/Publisher Node 연결과 TF 비교는 아직 완료하지 않았다.

## 2. Forward Kinematics란?

Forward Kinematics(순기구학)는 로봇의 각 관절 위치를 입력받아 로봇 끝단(End Effector)의 위치와 방향을 계산하는 과정이다.

6축 로봇의 관절 위치를 다음과 같이 표현할 수 있다.

`q = [q_1, q_2, q_3, q_4, q_5, q_6]`

FK의 결과는 Base frame 기준 Tool의 Pose다.

- Position: Base frame 기준 x, y, z
- Orientation: Base frame 기준 Tool의 회전 방향

각 관절의 Transform을 로봇 체인의 연결 순서대로 누적하면 최종 Tool Transform을 얻는다.

`T_{Base}^{Tool} = T_{Base}^{1} T_{1}^{2} T_{2}^{3} T_{3}^{4} T_{4}^{5} T_{5}^{6} T_{6}^{Tool}`

중요한 점은 각 위치와 방향을 설명할 때 기준 좌표계를 명확히 해야 한다는 것이다. 이번 구현의 최종 위치는 **Base frame 기준**이다. 각 Joint의 origin은 Parent Link frame 기준이며, URDF의 axis는 Joint frame 기준으로 정의한다.

## 3. 기존 URDF의 6-DOF 관절 구조

이번 FK 구현은 `robot_description/urdf/six_dof_robot.urdf`에 정의한 관절 구조를 사용한다.

| Joint | Parent → Child | Origin xyz (m) | Axis (Joint frame) | Position limit (rad) |
|---|---|---|---|---|
| joint_1 | base_link → link_1 | 0, 0, 0.10 | 0, 0, 1 | -3.14 ~ 3.14 |
| joint_2 | link_1 → link_2 | 0, 0, 0.35 | 0, 1, 0 | -2.50 ~ 2.50 |
| joint_3 | link_2 → link_3 | 0.45, 0, 0 | 0, 1, 0 | -2.50 ~ 2.50 |
| joint_4 | link_3 → link_4 | 0.35, 0, 0 | 1, 0, 0 | -3.14 ~ 3.14 |
| joint_5 | link_4 → link_5 | 0.07, 0, 0 | 0, 1, 0 | -2.50 ~ 2.50 |
| joint_6 | link_5 → link_6 | 0.07, 0, 0 | 1, 0, 0 | -3.14 ~ 3.14 |
| tool_fixed_joint | link_6 → tool0 | 0.07, 0, 0 | fixed | 해당 없음 |

현재 URDF의 관절 origin rpy는 모두 0이다. 따라서 지금 작성한 FK 함수는 각 관절의 translation과 axis rotation을 순서대로 적용한다. 향후 URDF의 non-zero origin rpy까지 지원하려면 Joint origin의 회전도 Transform에 포함해야 한다.

## 4. Homogeneous Transform과 관절 Transform

각 관절의 위치와 방향을 하나의 4×4 행렬로 표현하기 위해 Homogeneous Transform을 사용한다.

`T = [ R  p ; 0  1 ]`

여기서 R은 3×3 회전행렬이고 p는 translation vector다.

이번 코드의 핵심 함수는 다음과 같다.

- `rotation_matrix(axis, angle)`: X/Y/Z축 회전행렬 생성
- `homogeneous_transform(rotation, translation)`: 4×4 동차변환행렬 생성
- `joint_transform(origin_xyz, axis, angle)`: 관절 origin과 회전을 결합
- `forward_kinematics(joint_angles)`: 6개 관절 Transform을 순서대로 누적

현재 URDF의 origin rpy가 0이므로 관절 Transform은 다음 순서로 구성했다.

`T_joint = T_origin × T_rotation`

그 후 전체 체인에 대해 다음과 같이 누적한다.

```python
T = np.eye(4)

for (origin_xyz, axis), angle in zip(joints, joint_angles):
    T_joint = joint_transform(origin_xyz, axis, angle)
    T = T @ T_joint

T_tool = homogeneous_transform(
    np.eye(3),
    [0.07, 0.00, 0.00]
)
T = T @ T_tool
```

이 구현은 현재 모델의 기구학 관계를 직접 확인하기 위한 하드코딩 방식이다. 아직 URDF XML을 자동으로 읽는 parser는 구현하지 않았다.

## 5. FK 함수 테스트 결과

Python에서 관절 각도를 직접 입력해 Tool Transform을 확인했다.

| 입력 조건 | Base frame 기준 Tool position | 확인한 내용 |
|---|---|---|
| 모든 관절 0° | [1.01, 0, 0.45] m | 초기 자세 |
| Joint 2 = 90° | 약 [0, 0, -0.56] m | 하위 Link의 +X 방향 offset이 Base -Z 방향으로 회전 |
| Joint 2 = 90°, Joint 3 = 90° | 약 [-0.56, 0, 0] m | 연속 관절 회전 누적 |
| Joint 4 = 90° | [1.01, 0, 0.45] m | Tool 위치는 유지되고 Orientation 변경 |
| Joint 5 = 90° | [0.87, 0, 0.31] m | 하위 offset이 Base -Z 방향으로 이동 |
| Joint 6 = 90° | [1.01, 0, 0.45] m | Tool 위치는 유지되고 Orientation 변경 |

Joint 4와 Joint 6의 회전에서 Tool position이 유지된 이유는 해당 관절의 회전축과 이후 고정 offset 방향이 같은 X축이기 때문이다. 회전축과 평행한 벡터는 해당 축을 중심으로 회전해도 방향과 길이가 변하지 않는다. 다만 Tool Orientation은 바뀐다.

이 결과는 현재 하드코딩한 모델과 테스트 입력에 대한 함수 결과다. 실제 기구 모델과 일치하는지는 ROS 2 TF와 비교해 추가 검증해야 한다.

## 6. JointState와 Joint Limit 검증

JointState는 여러 관절의 상태를 한 메시지로 전달한다.

- `name`: 관절 이름
- `position`: 관절 위치
- `velocity`: 관절 속도
- `effort`: 관절 effort
- `header.stamp`: 메시지의 기준 시각

배열의 같은 인덱스가 서로 대응하므로, 실제 시스템에서는 배열 순서를 가정하지 않고 관절 이름을 기준으로 position을 매핑해야 한다.

URDF의 Joint Limit은 관절의 허용 범위를 기술한다. 하지만 URDF에 limit을 적었다고 robot_state_publisher가 모든 입력값을 자동으로 clamp하거나 실제 모터를 제한하는 것은 아니다. Controller, Hardware Interface, Driver 및 별도 Safety Layer에서 유효성 검사가 필요하다.

이번 Virtual Encoder는 관절 위치가 한계에 도달하면 방향을 반전하는 방식으로 개선 중이다. 최근 한 번의 `ros2 topic echo /joint_states --once` 출력에서는 다음 위치가 관측되었다.

| Joint | 관측 position (rad) | URDF 범위 (rad) |
|---|---:|---:|
| joint_1 | 1.540 | -3.14 ~ 3.14 |
| joint_2 | 2.373 | -2.50 ~ 2.50 |
| joint_3 | 0.949 | -2.50 ~ 2.50 |
| joint_4 | 0.000 | -3.14 ~ 3.14 |
| joint_5 | -1.424 | -2.50 ~ 2.50 |
| joint_6 | 0.475 | -3.14 ~ 3.14 |

이 샘플은 여섯 관절 모두 현재 limit 안에 있음을 보여준다. joint_1의 velocity가 -1.0으로 관측되어 방향 반전 상태도 확인했다. 다만 단일 메시지만으로 장시간 limit 유지와 반복 왕복 동작까지 검증했다고 볼 수는 없다.

## 7. 다음 구현: ROS 2 FK Node

현재 FK는 Python 함수 수준이다. 다음 단계에서는 별도의 ROS 2 Node로 확장한다.

예정된 데이터 흐름:

```text
/joint_states
      |
      v
FK Subscriber
      |
      v
Joint name / position mapping
      |
      v
Joint Limit validation
      |
      v
Forward Kinematics calculation
      |
      v
/fk/tool_pose
```

구현할 항목:

1. `/joint_states` Subscriber 생성
2. Joint name을 기준으로 6개 관절 position 추출
3. 필수 관절 누락, 배열 길이 불일치, limit 초과 입력 검사
4. FK 함수 호출
5. Tool Pose를 `geometry_msgs/msg/PoseStamped` 등으로 발행
6. robot_state_publisher가 발행하는 TF의 tool0 Transform과 비교

비교할 때는 두 결과가 동일한 시각의 JointState를 사용했는지 확인해야 한다. 또한 Pose의 orientation은 quaternion으로 변환해 비교할 수 있다.

## 8. 현재 완료 / 진행 / 미완료 상태

| 항목 | 상태 |
|---|---|
| 6-DOF FK Python 함수 작성 | 완료 |
| 회전행렬 및 동차변환 테스트 | 완료 |
| 대표 관절 각도별 Tool position 테스트 | 완료 |
| JointState와 URDF limit 관계 이해 | 진행 |
| Virtual Encoder 장시간 limit 왕복 검증 | 미완료 |
| FK ROS 2 Subscriber/Publisher Node | 미완료 |
| FK 결과와 robot_state_publisher TF 비교 | 미완료 |
| URDF 자동 parser | 향후 개선 |

## 9. 배운 점

- FK는 관절 각도를 Tool의 위치와 방향으로 변환한다.
- 각 Joint Transform은 로봇 체인의 순서에 따라 누적해야 한다.
- Parent Link, Joint, Base frame을 구분하지 않으면 position과 axis를 잘못 해석할 수 있다.
- URDF limit은 모델의 제한 정보이며, 실행 중인 관절을 자동으로 안전하게 제어하는 기능과는 다르다.
- FK 함수의 수학적 결과와 실제 ROS 2 시스템의 TF 결과를 비교해야 구현을 검증할 수 있다.

## 10. 다음 학습

다음 단계는 FK Node의 ROS 2 연결을 마무리하고, 이어서 ros2_control의 Controller Manager와 Hardware Interface 구조를 학습하는 것이다. 시뮬레이션 모델은 MuJoCo로 확장하고, 이후 STM32 기반 하드웨어 인터페이스와 연결한다.

---

*개발 환경: Windows 11 + WSL2 Ubuntu 22.04 + ROS 2 Humble*
