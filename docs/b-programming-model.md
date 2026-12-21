# B. Programming Model

## B.1. Programming Paradigm

본 언어는 다음 프로그래밍 모델을 채택한다.

**Hierarchical Functional Tensor Programming with Explicit Device Placement and Hybrid Scheduling**

Tensor 기반 계산을 함수로 정의하고, 함수 호출을 통해 복잡한 계산을 계층적으로 구성한다.

논리적인 계산과 물리적인 실행 방식을 구분한다.

## B.2. Language Abstraction

| 추상화 | 의미 |
|---|---|
| Operation | 기본 Tensor 계산 단위 |
| Compute Function | 연산 또는 다른 함수의 조합 |
| Subgraph | 여러 계산으로 구성된 논리적 영역 |
| Model | 전체 AI 계산 |
| Kernel | 물리적 디바이스 실행 단위 |
| Host Orchestration | 여러 디바이스 실행을 구성하는 영역 |

Compute Function, Subgraph, Model은 기본적으로 동일한 함수 추상화를 사용한다.

함수의 논리적 경계와 실제 Kernel 실행 경계는 반드시 일치하지 않는다.

하나의 함수가 여러 커널로 분리되거나 여러 연산이 하나의 커널로 Fusion될 수 있다.

## B.3. Device Registry

하드웨어 구성 정보는 YAML 기반의 외부 파일에서 관리한다.

예시 파일명은 `devices.yaml`이다.

### Registry 구성 요소

| 항목 | 내용 |
|---|---|
| Hardware Profile | 하드웨어 모델의 공통 기능 및 제약 |
| Device Declaration | 개발자가 선언한 디바이스 이름 |
| Device Selector | 실제 하드웨어를 식별하는 정보 |
| Capability | 지원 연산, 자료형, Shape, Layout |
| Memory Space | 사용할 수 있는 메모리 영역 |
| Connectivity | 디바이스 간 데이터 이동 가능성 |
| Backend | 컴파일러 및 런타임 정보 |

디바이스 이름은 개발자가 직접 지정한다.

동일 모델의 GPU가 여러 개라면 `gpu0`, `gpu1` 또는 `gpu-5070ti-1`, `gpu-5070ti-2` 등의 이름으로 선언한다.

### YAML 예시

```yaml
version: 1

profiles:
  rtx5070ti:
    kind: gpu
    compiler: cuda
    runtime: cuda

  hailo8:
    kind: npu
    compiler: hailo
    runtime: hailort

  cpu:
    kind: cpu
    compiler: llvm
    runtime: native

devices:
  host:
    profile: cpu

  gpu0:
    profile: rtx5070ti
    memory:
      global:
        kind: device_local

  npu0:
    profile: hailo8
    memory:
      output:
        kind: runtime_managed

connections:
  - from: host
    to: gpu0

  - from: gpu0
    to: host

  - from: host
    to: npu0

  - from: npu0
    to: host
```

위 YAML은 개념적인 스키마 예시이며 실제 디바이스의 기능을 보장하는 명세는 아니다.

정식 YAML Schema와 디바이스별 Capability 표현은 추후 설계한다.

## B.4. Device Annotation

함수의 실행 디바이스는 `@device_name`으로 지정한다.

```cpp
@gpu0
tensor<f32, [32]> compute(
    tensor<f32, [32]> A
) {
    return A * 2.0;
}
```

`@gpu0`는 단순한 최적화 힌트가 아니라 강제 Placement Constraint이다.

해당 함수 내부의 모든 논리적 계산은 GPU0에서 수행할 수 있어야 한다.

다음 규칙을 적용한다.

- 선언되지 않은 디바이스 참조는 오류로 처리한다.
- 지정 디바이스에서 실행할 수 없는 연산은 검사한다.
- 동일 디바이스에서 의미를 보존하는 Lowering이 가능하면 허용한다.
- 실행 가능한 구현이 없다면 컴파일 오류를 발생시킨다.
- 지원하지 않는 연산을 임의로 제거하지 않는다.
- 다른 디바이스로 암묵적으로 Fallback하지 않는다.

### Device Requirement

특정 디바이스 인스턴스 대신 디바이스 종류를 제한할 수 있다.

```cpp
@requires_device(gpu)
tensor<f32, [N]> compute<dim N>(
    tensor<f32, [N]> A
) {
    return A * 2.0;
}
```

`@requires_device(gpu)`는 GPU 계열에서 실행되어야 한다는 제약이다.

`@gpu0`처럼 특정 디바이스를 고정하는 것과 구분한다.

## B.5. Function Composition & Device Context

일반 계산 함수는 하드웨어 독립적인 계산을 정의한다.

디바이스가 고정된 함수 내부에서 일반 함수를 호출하면 해당 디바이스 실행 문맥을 상속한다.

```cpp
tensor<f32, [N]> activation<dim N>(
    tensor<f32, [N]> A
) {
    return relu(A);
}

@gpu0
tensor<f32, [N]> compute<dim N>(
    tensor<f32, [N]> A
) {
    return activation(A);
}
```

위 코드에서 `activation`은 GPU0용 계산으로 특수화될 수 있다.

서로 다른 디바이스에 고정된 함수의 직접 호출은 금지한다.

```cpp
@npu0
tensor<f32, [N]> npu_compute<dim N>(
    tensor<f32, [N]> A
) {
    return relu(A);
}

@gpu0
tensor<f32, [N]> gpu_compute<dim N>(
    tensor<f32, [N]> A
) {
    return npu_compute(A);  // Placement Error
}
```

서로 다른 디바이스의 실행은 Host Orchestration에서 연결한다.

## B.6. Host Orchestration

`@entry`는 외부 실행의 진입점이자 Host Orchestration 영역이다.

```cpp
@gpu0
tensor<f16, [1, 64]> encoder(
    tensor<f16, [1, 128]> x,
    tensor<f16, [128, 64]> w
) {
    return matmul(x, w);
}

@npu0
tensor<f16, [1, 10]> classifier(
    tensor<f16, [1, 64]> x,
    tensor<f16, [64, 10]> w
) {
    return matmul(x, w);
}

@entry
tensor<f16, [1, 10]> model(
    tensor<f16, [1, 128]> x,
    tensor<f16, [128, 64]> w1,
    tensor<f16, [64, 10]> w2
) {
    tensor<f16, [1, 64]> h: gpu0.global
        = encoder(x, w1);

    tensor<f16, [1, 10]> y: host.ram
        = classifier(h, w2);

    return y;
}
```

위 예시는 해당 디바이스가 지정된 연산과 자료형 및 Shape를 지원한다는 가정하에 작성하였다.

컴파일러는 디바이스별 계산을 분리하고 필요한 데이터 전송과 동기화를 생성한다.

## B.7. Hierarchical Computation Graph

함수 호출 관계와 데이터 흐름을 함께 표현하는 통합 그래프를 사용한다.

가칭 **Hierarchical Computation Graph(HCG)**로 정의한다.

| 구성 요소 | 역할 |
|---|---|
| Function Region | 함수 정의와 내부 계산 |
| Operation Node | 기본 Tensor 연산 |
| Call Node | 함수 호출 지점 |
| Call Reference | 호출 대상 함수 정의 |
| Dataflow Edge | 값의 생산 및 소비 관계 |
| Control Flow Region | 조건문 및 반복문 |
| SSA Value | 정적으로 타입이 부여된 계산 결과 |
| Attributes | 디바이스 및 메모리 제약 |

동일한 함수 정의를 여러 호출 지점에서 재사용할 수 있다.

Call Graph와 Dataflow Graph는 동일한 HCG에서 함께 표현한다.

재귀 함수는 허용하지 않으므로 함수 호출 관계에는 순환이 없어야 한다.

다만 반복문을 지원하므로 전체 HCG를 단순한 DAG로 제한하지 않는다.

함수의 논리적 경계와 물리적인 컴파일 및 실행 경계는 별도로 관리한다.

## B.8. Memory Placement

변수 선언 시 물리적 데이터 저장 위치를 지정할 수 있다.

```cpp
tensor<f32, [32, 64]> A: gpu0.global = ...;

tensor<f32, [32, 64]> B: host.ram = ...;
```

기본 구조는 다음과 같다.

```text
Type Name : MemoryLocation = Expression;
```

메모리 위치는 논리적 Tensor 타입과 구분한다.

명시된 Memory Location은 충족해야 하는 저장 위치 제약이다.

논리적 Tensor와 실제 Physical Buffer는 구분하며, 하나의 논리적 Tensor가 반드시 독립적인 물리적 버퍼 하나에 대응하는 것은 아니다.

## B.9. Data Movement & Synchronization

프로그래머는 실행 디바이스와 저장 위치를 지정하지만, 기본적으로 데이터 이동 명령을 직접 작성하지 않는다.

컴파일러는 다음 정보를 사용하여 필요한 데이터 전송을 생성한다.

- Producer Device
- Consumer Device
- Memory Residency
- Memory Accessibility
- Device Connectivity
- Data Dependency

데이터를 소비하기 전에 필요한 계산과 전송이 완료되도록 동기화를 생성한다.

명시적인 Copy, Async Transfer, Prefetch 등의 제어는 후속 확장으로 고려한다.

## B.10. Hybrid Scheduling

계산과 스케줄을 논리적으로 분리하면서 Inline Annotation을 허용한다.

### Inline Annotation

```cpp
@gpu0
tensor<f32, [N]> compute<dim N>(
    tensor<f32, [N]> A
) {
    return A * 2.0;
}
```

### Separate Schedule

```cpp
schedule compute_optimized {
    tile(compute, [32]);
    vectorize(compute, axis=0);
}
```

위 Schedule 문법은 개념적 예시이며 아직 확정하지 않았다.

스케줄의 주요 제약은 다음과 같다.

- 원래 계산의 의미를 보존해야 한다.
- 데이터 의존성을 위반할 수 없다.
- 명시적인 디바이스 Placement를 변경할 수 없다.
- 명시적인 Memory Constraint를 무시할 수 없다.
- 타깃에서 지원하는 실행 전략이어야 한다.

## B.11. Kernel Programming

두 종류의 커널을 지원한다.

| Kernel | 설명 |
|---|---|
| Generated Kernel | 계산과 스케줄로부터 컴파일러가 생성 |
| User-defined Kernel | 사용자가 직접 작성하는 하드웨어 특화 구현 |

사용자 정의 커널은 다음 계약 정보를 고려해야 한다.

- 구현하는 논리적 연산
- Target Device
- Input / Output Type
- Shape 및 Layout
- Memory Space
- Read / Write Effect
- Launch Configuration
- Resource Requirements
- Capability Requirements
- Backend Interface
- Numerical Correctness Contract

일반 계산 함수와 저수준 커널을 구분한다.

저수준 커널 내부에서는 물리적인 Buffer 쓰기가 가능하되, 외부에서 관찰되는 논리적 Tensor의 불변성을 위반해서는 안 된다.

구체적인 커널 문법 및 ABI는 추후 결정한다.

## B.12. Multi-tier Execution

본 언어는 명시적인 실행 위치 지정을 사용하는 Multi-tier Programming Model을 채택한다.

| 실행 영역 | 역할 |
|---|---|
| Host Tier | 실행 제어 및 디바이스 간 연결 |
| Device Tier | CPU, GPU, NPU 등의 실제 계산 |

컴파일 시점의 코드 생성 및 특수화는 실행 Tier와 구분한다.

컴파일러는 하나의 프로그램으로부터 다음을 생성할 수 있어야 한다.

- Host 실행 코드
- 디바이스별 Executable
- 디바이스 실행 계획
- 데이터 전송 계획
- 동기화 및 실행 의존성

프로그래머가 실행 위치를 명시하며, 컴파일러에 의한 자동 디바이스 선택은 필수 요구사항이 아니다.
