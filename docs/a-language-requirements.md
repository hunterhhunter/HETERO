# A. Language Requirements

## A.1. Motivation & Objective

본 프로젝트는 CPU, GPU, NPU 등 이기종 컴퓨팅 디바이스를 대상으로 AI 연산을 정의하고 실행하기 위한 Domain-Specific Language(DSL)를 설계하는 것을 목표로 한다.

프로그래머는 하나의 언어를 사용하여 기본 Tensor 연산, 함수, 커널, 서브그래프 및 전체 AI 모델을 구성할 수 있다.

언어는 다음 설계 원칙을 따른다.

- **Tensor-centric:** Tensor를 언어의 핵심 자료형으로 사용한다.
- **Pure Functional Computation:** 기본 계산은 입력값을 변경하지 않고 새로운 값을 생성한다.
- **Hierarchical Composition:** 기본 연산과 함수의 조합으로 복잡한 계산을 구성한다.
- **Algorithm–Schedule Separation:** 계산의 논리적 의미와 물리적 실행 전략을 분리한다.
- **Explicit Device Placement:** 프로그래머가 계산의 실행 디바이스를 직접 지정한다.
- **Multi-tier Execution:** 여러 실행 영역의 계산과 상호작용을 하나의 프로그램에서 표현한다.
- **Functional Correctness First:** 성능 최적화보다 계산의 정확성과 의미 보존을 우선한다.

설계 과정에서 CUDA의 명시적인 하드웨어 제어, Halide의 Algorithm–Schedule 분리, IREE의 하드웨어 추상화, SaC의 배열 중심 계산 및 타입 시스템 등을 참고한다.

## A.2. Target Users

| 사용자 | 주요 역할 |
|---|---|
| AI Model Developer | Tensor 연산, AI 모델 및 학습 알고리즘 작성 |
| Hardware Optimization Expert | 디바이스 배치, 스케줄링, 메모리 제어 및 저수준 커널 작성 |

두 사용자 그룹은 동일한 언어를 사용한다.

계산 정의와 하드웨어 최적화 역할을 언어 차원에서 강제로 분리하지 않는다.

## A.3. Target Workloads

최종적으로 다음 워크로드를 지원한다.

- AI Inference
- AI Training
- Tensor Computation
- Kernel Programming
- Computation Graph
- Heterogeneous Execution

학습은 사용자가 Forward, Backward, Optimizer를 명시적으로 작성하는 방식으로 우선 지원한다.

Automatic Differentiation은 후속 확장 기능으로 고려한다.

## A.4. Core Language & Library

언어는 최소한의 Core Language와 확장 가능한 Library로 구성한다.

### Core Language

Core Language는 Tensor를 기반으로 다음 기능을 제공한다.

- 기본 산술 및 비교 연산
- Implicit Broadcasting
- Tensor Indexing 및 Slicing
- Tensor Construction
- Tensor Reduction
- Shape Operations
- 함수 및 제어 흐름

모든 기본 Tensor 연산은 Pure Functional Semantics를 따른다.

### Standard Library

복잡한 AI 연산은 Core Language의 기본 기능을 조합하여 Standard Library로 제공한다.

| 분류 | 연산 예시 |
|---|---|
| Linear Algebra | `matmul`, `dot` |
| Convolution | `conv2d` |
| Activation | `relu`, `sigmoid` |
| Normalization | `layer_norm`, `batch_norm` |
| Reduction | `sum`, `mean`, `max`, `min` |
| Shape Transformation | `transpose`, `flatten`, `squeeze` |
| Tensor Initialization | `zeros`, `ones`, `full`, `arange` |

사용자 또한 Core Language를 기반으로 새로운 라이브러리를 작성할 수 있다.

컴파일러는 필요한 경우 라이브러리 연산의 고수준 의미를 보존하여 하드웨어 전용 연산이나 최적화된 커널로 변환할 수 있어야 한다.

고수준 연산의 인식 및 보존 방법은 추후 결정한다.

## A.5. Target Hardware

지원 대상은 다음과 같다.

- CPU
- GPU
- NPU
- 기타 AI Accelerator

특정 하드웨어 모델을 언어에 하드코딩하지 않는다.

프로그래머는 별도의 Device Registry를 통해 사용하려는 하드웨어와 실행 환경을 선언한다.

동일한 모델의 디바이스가 여러 개 존재하는 경우에도 개발자가 각각 구별되는 이름을 직접 지정한다.

## A.6. Hardware Abstraction

IREE HAL과 유사한 하드웨어 추상화 계층을 설계한다.

| 구성 요소 | 역할 |
|---|---|
| Device | 디바이스 관리 및 식별 |
| Capability | 실행 가능한 연산과 하드웨어 제약 |
| Memory | 메모리 영역과 버퍼 관리 |
| Executable | 컴파일된 실행 프로그램 관리 |
| Dispatch | 디바이스 작업 제출 |
| Transfer | 디바이스 및 메모리 간 데이터 이동 |
| Synchronization | 실행 순서와 작업 완료 보장 |

하드웨어 추상화 계층과 실행 스케줄을 구성하는 계층은 구분한다.

실제 IREE HAL을 재사용할지 여부는 아직 결정하지 않는다.

## A.7. Portability

언어는 Source-level Portability를 지향한다.

하드웨어 독립적인 계산 정의를 여러 디바이스를 대상으로 컴파일할 수 있도록 한다.

다만 다음 제약이 존재한다.

- 명시적인 디바이스 제약이 있는 함수는 해당 실행 환경에 종속된다.
- 하드웨어 특화 커널과 스케줄은 타깃에 종속될 수 있다.
- 모든 소스가 모든 하드웨어에서 반드시 실행되는 것을 보장하지 않는다.
- 컴파일 결과는 Target-specific Executable이다.
- 바이너리 수준의 이식성은 요구하지 않는다.

## A.8. Scheduling

프로그래머가 명시적으로 실행 전략을 제어하는 Manual Scheduling을 우선 지원한다.

Hybrid Scheduling Model을 사용한다.

| 구분 | 역할 |
|---|---|
| Inline Annotation | 디바이스 및 메모리 위치 제약 |
| Separate Schedule | Tiling, Fusion, Parallelization 등의 세부 실행 전략 |

자동 스케줄링과 Autotuning은 후속 확장으로 고려한다.

## A.9. Correctness

초기 개발의 최우선 목표는 Functional Correctness이다.

검증 대상으로 다음 성질을 고려한다.

| 검증 영역 | 검증 내용 |
|---|---|
| Type Correctness | 값과 연산의 타입 호환성 |
| Shape Correctness | Tensor 차원 및 크기 관계 |
| Placement Correctness | 명시된 실행 디바이스 준수 |
| Device Correctness | 해당 디바이스의 실행 가능성 |
| Memory Correctness | 메모리 접근 및 저장 위치 |
| Dependency Correctness | 연산 간 데이터 의존성 |
| Schedule Correctness | 계산 의미를 보존하는 스케줄 변환 |
| Numerical Correctness | 정의된 수치 정확도 조건 |

각 성질을 타입 시스템, 별도 정적 분석, Backend 검증 또는 런타임 검사 중 어디에서 보장할지는 D 이후에 구체화한다.

정량적인 성능 목표는 현재 설정하지 않는다.

## A.10. Non-goals

다음 기능은 초기 필수 구현 범위에서 제외한다.

- 범용 객체지향 프로그래밍
- Automatic Differentiation
- Automatic Scheduling 및 Autotuning
- Distributed Multi-node Execution
- 모든 하드웨어 Backend의 동시 지원
- 런타임 함수 선택을 포함한 완전한 First-class Function
- 재귀 함수
