# HETERO Language Design Roadmap

이 문서는 언어 설계 명세 v0.6의 현재 상태와 D~I에서 구체화할 설계 항목을 정리한다.

단계별 항목 배치는 기존 명세의 미확정 사항과 후속 논의를 바탕으로 정리한 작업 계획이다. D~I의 세부 규칙과 구현 선택은 각 단계의 설계 과정에서 확정한다.

## 현재 설계 상태

| 단계 | 설계 영역 | 상태 | 주요 내용 |
|---|---|---|---|
| A | Language Requirements | 완료 | 언어의 목적, 대상 사용자·워크로드, 하드웨어, 정확성 요구사항 |
| B | Programming Model | 기본 설계 완료 | 함수 합성, 디바이스 배치, Host Orchestration, HCG, 메모리 배치와 스케줄의 기본 모델 |
| C | Core Language & Semantics | 기본 설계 완료 | Tensor 값과 타입, 기본 연산, 재바인딩, 함수, 제어 흐름, 평가 의미론 |
| D | Static Semantics & Type System | 설계 중 | 타입과 Shape의 형식적 규칙, 제약 검사, 이름 바인딩과 함수 선택 |
| E | Schedule Language & Semantics | 미진행 | 스케줄 문법, 변환 명령, 적용 범위와 의미 보존 조건 |
| F | Memory & Execution Model | 미진행 | 버퍼 수명, 저장 위치, 데이터 전송, 동기화와 호출 완료 의미 |
| G | IR & Compiler Architecture | 미진행 | 구현 언어, 프런트엔드, HCG·SSA 표현, 컴파일 단계와 Lowering |
| H | Backend & Runtime | 미진행 | 디바이스 등록, Capability 검사, 커널 ABI와 실행 지원 |
| I | Verification & Evaluation | 미진행 | 정확성 검증 방법, 테스트 프로그램과 평가 기준 |

A·B·C의 기본 설계에 남아 있는 세부 미확정 사항은 아래 단계에서 구체화한다. 기준 문서는 다음과 같다.

- [A. Language Requirements](a-language-requirements.md)
- [B. Programming Model](b-programming-model.md)
- [C. Core Language & Semantics](c-core-language-and-semantics.md)
- [D. Static Semantics & Type System](d-static-semantics-and-type-system.md) (작성 중)

초기 설계 이후에 검토할 기능과 관련 쟁점은 [HETERO 후속 확장](future-extensions.md)에 정리한다.

## D. Static Semantics & Type System

D에서는 C의 타입 및 Shape 모델을 구체적인 검사 규칙으로 정의한다. Generic Type Checker가 어떤 프로그램을 허용하고 어떤 프로그램을 오류로 판정하는지 명세한다.

D.1의 초기 설계에서 사용자 정의 Dtype은 기본 Dtype 하나를 저장 표현으로 사용한다. 사용자는 연산을 일반 함수로 정의한다. 비트 필드의 폭과 배치를 직접 지정하는 기능과 연산자 오버로딩은 후속 확장으로 둔다.

[D.1.3](d-static-semantics-and-type-system.md#d13-tensor-properties)에서는 Tensor 정보를 `.shape`, `.rank`, `.dtype`으로 조회한다.

[D.1.4~D.1.6](d-static-semantics-and-type-system.md#d14-built-in-dtypes)에서 `i4`와 `u4`를 포함한 기본 Dtype 15개, `.shape`와 `.rank`의 원소 타입 `i64`, `type` 별칭과 불변 Generic Struct 규칙을 확정했다. `.dtype`은 컴파일 시점의 타입 문맥에서 사용한다. [D.1.7의 EBNF](d-static-semantics-and-type-system.md#d17-type-grammar-제안)는 검토 중이다.

[D.2](d-static-semantics-and-type-system.md#d2-type-equality)에서는 하위 타이핑을 제외하고 정적 타입 추론을 유지한다. [동등성 검사](d-static-semantics-and-type-system.md#d24-타입-추론과-동등성-검사)는 직접 비교와 차원식 정규화까지 지원한다. 호출 인자에서 직접 추론한 바인딩을 대입하며, 미지수 역산이나 외부 제약 풀이를 수행하지 않는다. 미결 조건의 처리 정책은 D.4에서 정한다.

[D.3.2](d-static-semantics-and-type-system.md#d32-mixed-dtypes)에서는 무손실 변환을 포함한 모든 암묵적 타입 변환과 자동 승격을 금지한다. [D.3.3](d-static-semantics-and-type-system.md#d33-literal-typing)에서는 정수 리터럴의 Dtype을 사용 위치에서 추론한다. 기대 타입이 없으면 정수 리터럴은 `i32`, 실수 리터럴은 `f32`로 정한다. 정적 검사를 통과한 리터럴은 해당 Dtype의 Rank-0 Tensor로 직접 평가한다.

[D.3.4](d-static-semantics-and-type-system.md#d34-conversion-rules)에서 `cast`는 기본 수치 Dtype 사이의 수치 변환에 사용한다. `bitcast`는 기본 수치 Dtype과 이를 저장 표현으로 쓰는 사용자 정의 Dtype 중 원소 폭이 같은 모든 쌍에 허용한다. 원소별 비트 패턴과 Shape를 보존한다. `bool`과 이를 저장 표현으로 쓰는 타입은 두 연산에서 제외한다.

| 영역 | 결정하거나 형식화할 내용 |
|---|---|
| Type Grammar | D.1.7의 EBNF가 Dtype, 별칭, Struct 및 Tensor 속성의 선언·사용 규칙을 표현하는지 검토 |
| Literal Typing | 실수 리터럴의 문맥 추론과 반올림, 두 리터럴에 대한 기대 타입 전파, 오버로딩 후보별 타입 추론 |
| Type Conversion | `cast`의 반올림, 범위 초과 및 특수값 처리와 `bitcast`로 관찰할 수 있는 기본 수치 Dtype의 비트 표현을 D.10에서 명세 |
| Shape Constraints | 연산별 Shape 관계의 표현, 정적 증명이 불가능한 제약의 처리 |
| Constraint Syntax | `@requires` 등의 정식 문법과 제약 검사 방식 |
| Generic Parameters | `dtype`·`dim` 기호의 스코프, 직접 바인딩과 추론 범위, 인자 추론 실패 시 처리 규칙 |
| Function Type | 고차 함수의 정식 타입 표기와 정적 함수 인자 검사 규칙 |
| Function Overloading | 후보의 구체성 비교를 형식화하고, 사용자 정의 타입·Constraint·Memory Location·Tuple·함수 타입에 따른 선택 규칙 결정 |
| Tuple | 접근 문법, 중첩 Tuple, 구조 분해 재할당과 타입 검사 |
| Indexing | 동적 Bounds, 음수 Index, Stride Slicing의 지원 범위와 검사 방식 |
| Reduction | 빈 Tensor, 다중 Axis 문법, 누적 함수와 결과 타입의 규칙. 병렬화 조건은 E와 함께 구체화 |
| Numerical Semantics | Overflow, 정밀도, 부동소수점 오차, 수치 동등성과 오류 의미론. 실행 및 검증 조건은 E·F·I와 연계 |
| Variable Scope | 이름 바인딩과 스코프, 재바인딩, 분기 합류 및 Loop-carried Value의 타입 검사 규칙 형식화 |

C.5.5의 함수 오버로딩에서는 더 구체적인 후보를 우선하고, 최우선 후보가 유일하지 않으면 컴파일 오류를 발생시킨다. 분기 합류 지점과 반복 간 전달 값에는 C에서 정한 동일 정적 타입 규칙을 적용한다.

남은 결정 사례로는 `tensor<f32, []> x = 1 + 2;`에서 두 리터럴에 선언 타입을 전파할지와 컴파일 시점에 증명할 수 없는 Shape 조건을 어떻게 처리할지가 있다.

연산별 타입 규칙과 라이브러리 연산의 타입 유도 방식은 C.2.3의 Rule-based Type System을 바탕으로 구체화한다.

## E. Schedule Language & Semantics

E에서는 계산에 적용할 실행 전략을 표현하는 문법과 각 변환의 적법성을 정의한다.

| 영역 | 결정하거나 형식화할 내용 |
|---|---|
| Schedule Language | 정식 문법, 명령 집합, 선언 및 적용 방식 |
| 적용 대상 | 함수·연산·반복문 등에서 지정할 수 있는 대상과 적용 범위 |
| 실행 전략 | Tiling, Fusion, Vectorization, Parallelization의 표현과 의미 |
| 변환 적법성 | 데이터 의존성, 명시적 Device Placement·Memory Constraint, 타깃 실행 제약 검사 |
| 수치 및 오류 의미 보존 | Reduction의 결합법칙·항등원·계산 순서, 부동소수점 허용 조건, 오류 및 관찰 가능한 동작의 보존 |

B.10의 Schedule 예시는 정식 문법을 설계할 때 참고한다. 각 변환은 B.10과 C.7.3에서 정한 의미 보존 요구사항을 따른다.

[자동 스케줄링과 Autotuning](future-extensions.md#automatic-scheduling-and-autotuning)은 A.8에 따른 후속 확장 후보다.

## F. Memory & Execution Model

F에서는 논리적 Tensor가 물리적 버퍼에 저장되고 여러 실행 영역 사이에서 전달되는 의미를 구체화한다.

| 영역 | 결정하거나 형식화할 내용 |
|---|---|
| Memory Semantics | 재바인딩 시 Memory Constraint의 적용, Buffer Lifetime, 버퍼 공유·재사용과 접근 안전성 |
| 4비트 정수 저장 | `i4`·`u4`의 패킹 순서, 홀수 개 원소의 패딩, 정렬 및 전송 시 표현 |
| Host Execution | 디바이스를 지정하지 않은 함수의 기본 Placement와 호출 문맥의 적용 규칙 |
| Cross-tier Execution | 호출 완료, 반환값 전달, 비동기 실행 및 소비자가 값을 사용할 수 있는 시점 |
| 데이터 전송 | Producer·Consumer 위치, Memory Residency·Accessibility, Connectivity를 바탕으로 한 전송 및 경로 조건 |
| 동기화 | 계산과 전송의 완료 의존성, 실행 순서, 오류 전달과 관찰 시점 |

Tensor 불변성, 읽기 전용 Handle 전달, 컴파일러가 생성하는 전송·동기화를 바탕으로 실행 규칙을 정한다. 논리적 Eager Evaluation과 Call-by-Value 의미를 보존하는 물리적 실행 조건을 명세한다.

[명시적 Copy, Async Transfer, Prefetch 제어](future-extensions.md#explicit-data-movement)는 B.9에 정의된 후속 확장 후보로 관리한다.

## G. IR & Compiler Architecture

G에서는 소스 프로그램을 분석하고 Host 코드 및 디바이스별 실행 결과물로 변환하는 컴파일러 구조를 설계한다.

| 영역 | 결정하거나 형식화할 내용 |
|---|---|
| Compiler | 구현 언어와 컴파일러의 구성 요소 및 단계별 역할 |
| 프런트엔드 | Lexer·Parser 구조, 구문 표현, 이름 해석과 타입 검사 연결 |
| IR | HCG의 함수·호출·데이터 흐름·제어 흐름 표현, SSA Value와 속성 표현 |
| 고수준 연산 보존 | 라이브러리 연산의 의미를 인식하고 최적화 및 타깃 변환까지 보존하는 방법 |
| Lowering | 논리적 함수와 물리적 커널의 연결, 디바이스별 계산 분리, 스케줄 적용, Host·Device 코드 생성 |

반복문과 분기를 포함하는 HCG 구조를 구체화하고, 함수의 논리적 경계와 실제 컴파일·실행 경계를 표현한다. B.12에서 요구한 실행·전송·동기화 계획을 어떤 단계에서 생성할지도 정한다.

## H. Backend & Runtime

H에서는 디바이스별 컴파일러와 런타임을 언어의 실행 모델에 연결하는 계약을 정의한다.

| 영역 | 결정하거나 형식화할 내용 |
|---|---|
| Device Registry | 정식 YAML Schema, Hardware Profile, Device Selector, Capability, Memory Space, Connectivity 표현 |
| Capability 검사 | 연산·Dtype·Shape·Layout·제어 흐름의 실행 가능성, Lowering 가능성 및 진단 방식 |
| 4비트 정수 ABI | F의 저장 규칙과 디바이스별 `i4`·`u4` 입출력 형식의 대응 및 필요한 변환 |
| Low-level Kernel | 사용자 정의 커널의 정식 문법, Backend ABI, 입출력·Memory Space·Read/Write Effect·Launch Configuration·자원 및 수치 계약 |
| 하드웨어 추상화 | Device·Memory·Executable·Dispatch·Transfer·Synchronization 인터페이스와 IREE HAL 재사용 여부 |
| Runtime | 실행 파일 로딩, 버퍼 및 Handle 관리, 작업 제출, 전송·동기화, 완료 및 오류 전달 |

명시적인 Device Placement와 해당 디바이스에서 의미를 보존하는 Lowering이라는 B.4의 실행 계약을 구현에 연결한다. 첫 구현에서 지원할 Backend와 디바이스 범위도 이 단계에서 정한다.

## I. Verification & Evaluation

I에서는 A.9에서 정한 정확성 요구사항을 어떻게 검사하고 평가할지 구체화한다.

| 검증 영역 | 검증할 내용 |
|---|---|
| Type Correctness | 값과 연산의 타입 호환성 |
| Shape Correctness | Tensor 차원 및 크기 관계 |
| Placement Correctness | 명시된 실행 디바이스 준수 |
| Device Correctness | 해당 디바이스의 실행 가능성 |
| Memory Correctness | 메모리 접근 및 저장 위치 |
| Dependency Correctness | 연산 간 데이터 의존성 |
| Schedule Correctness | 계산 의미를 보존하는 스케줄 변환 |
| Numerical Correctness | 정의된 수치 정확도 조건 |

구체적인 검증 계획에서는 다음을 정한다.

- 각 성질을 타입 시스템, 별도 정적 분석, Backend 검증, 런타임 검사 중 어느 계층에서 보장할지 정한다.
- 허용되는 프로그램과 오류를 발생시켜야 하는 프로그램의 검증 사례를 구성한다.
- 계산 결과를 비교할 기준 구현이나 기대값, 수치 허용 조건과 판정 방법을 정한다.
- 디바이스 간 실행, 데이터 전송, 동기화 및 스케줄 변환의 검증 방법을 정한다.
- 평가에 사용할 프로그램, 입력, 하드웨어와 실행 조건 및 측정 항목을 정한다.

초기 평가는 A.9의 Functional Correctness 우선 원칙을 따른다. 정량적인 성능 목표는 추후 설계에서 필요성과 범위를 논의한다.

## 다음 설계 단계

D의 남은 세부 명세는 다음 순서로 논의할 것을 제안한다.

1. D.3.3에서 실수 리터럴의 문맥 추론과 복합식의 기대 타입 전파를 검토한다.
2. D.2에서 다룬 차원식과 타입 구성을 D.1.7의 데이터 타입 문법과 대조한다.
3. 정적으로 판정할 수 없는 Shape 제약의 처리 정책을 정한다.
4. Generic Parameter, Constraint, 함수 타입과 함수 오버로딩 규칙을 구체화한다.
5. Tuple·Indexing·Reduction·수치 및 오류 의미론과 변수 스코프의 남은 규칙을 정리한다.

D에서 정하는 수치·오류 의미는 E의 스케줄 적법성, F의 실행 의미, I의 검증 기준과 함께 검토한다. D의 타입·Shape 규칙은 G의 컴파일러와 H의 디바이스별 Capability 검사에 반영한다.
