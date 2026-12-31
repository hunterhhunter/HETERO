# HETERO 후속 확장

HETERO 명세에서 후속 확장으로 명시한 기능을 모은다. 각 항목의 도입 여부와 시점은 미정이다. 초기 설계에서 결정할 세부 규칙은 [언어 설계 로드맵](language-design-roadmap.md)에서 다룬다.

| 확장 후보 | 초기 설계 | 근거 |
|---|---|---|
| [사용자 정의 Dtype의 비트 구조](#dtype-bit-layout) | 기본 Dtype 하나를 저장 표현으로 사용 | [D.1.1](d-static-semantics-and-type-system.md#d11-user-defined-types) |
| [연산자 오버로딩](#operator-overloading) | 사용자 정의 타입의 연산을 일반 함수로 호출 | [D.1.2](d-static-semantics-and-type-system.md#d12-operator-overloading-후속-확장) |
| [자동 미분](#automatic-differentiation) | 사용자가 Forward, Backward, Optimizer를 직접 작성 | [A.3](a-language-requirements.md#a3-target-workloads) |
| [자동 스케줄링과 Autotuning](#automatic-scheduling-and-autotuning) | 사용자가 실행 전략을 지정 | [A.8](a-language-requirements.md#a8-scheduling) |
| [명시적 데이터 이동 제어](#explicit-data-movement) | 컴파일러가 전송과 동기화를 생성 | [B.9](b-programming-model.md#b9-data-movement--synchronization) |

## Dtype Bit Layout

사용자가 새 Dtype의 전체 비트 폭, 부호·지수·가수 등 각 필드의 폭과 위치, 여러 원소를 묶어 저장하는 방식(Bit Packing)을 직접 지정하는 기능을 검토한다. 필드 배치만으로 결정되지 않는 수치 해석과 변환 규칙도 함께 검토한다.

[`i4`와 `u4`](d-static-semantics-and-type-system.md#d14-built-in-dtypes)는 초기 설계에 포함된 기본 Dtype이다. 이들의 패킹과 정렬은 F와 H에서 다룬다.

## Operator Overloading

사용자가 `A + B`에 대응하는 함수를 명시적으로 정의하는 기능을 검토한다. 현재 [C.5.5의 함수 오버로딩](c-core-language-and-semantics.md#c55-function-overloading)은 `add(A, B)`의 호출 대상을 선택하는 데 적용된다. `add`를 정의해도 `+`에 자동으로 연결되지는 않는다.

- **타입 검사**에서 피연산자 타입과 허용된 변환을 바탕으로 구현을 하나로 결정하고 결과 타입을 추론하는 규칙을 정한다.
- **평가**에서는 [C.7의 평가 규칙](c-core-language-and-semantics.md#c7-evaluation-semantics)에 따라 피연산자의 평가 순서와 횟수, 함수의 순수성, 오류 처리 등 명시적 함수 호출의 의미를 보존할 방법을 검토한다.

## Automatic Differentiation

사용자가 작성한 순전파 계산에서 기울기 계산을 자동으로 생성하는 기능을 검토한다. 연산별 미분 규칙, 미분할 수 없는 지점의 처리, 생성한 기울기를 검증할 기준을 정해야 한다.

예를 들어 `Y = X + b`에서 `X`의 Shape가 `[B, N]`이고 `b`가 `[N]`이면 순전파에서는 [Broadcasting](c-core-language-and-semantics.md#c32-implicit-broadcasting)이 일어난다. 역전파에서는 `Y`에 대한 기울기를 배치 축으로 합산해야 `b`에 대한 기울기의 Shape가 `[N]`이 된다.

## Automatic Scheduling and Autotuning

컴파일러가 실행 전략을 생성하는 자동 스케줄링과 여러 후보를 측정해 실행 전략을 선택하는 Autotuning을 검토한다. 예를 들어 사용자가 지정한 디바이스에서 타일 크기나 벡터화 폭을 탐색할 수 있다.

후보를 생성할 때는 [B.10의 스케줄 제약](b-programming-model.md#b10-hybrid-scheduling)에 따라 명시적 디바이스·메모리 제약과 데이터 의존성을 지켜야 한다. 후보를 비교할 때는 계산 결과와 오류 동작을 검증하는 기준, 성능 측정 구간 및 선택 기준을 정해야 한다.

## Explicit Data Movement

사용자가 복사(Copy), 비동기 전송(Async Transfer), 미리 가져오기(Prefetch)를 명시적으로 제어하는 기능을 검토한다.

예를 들어 다음 입력의 전송을 현재 입력의 계산과 겹치려면 전송을 요청한 시점과 소비자가 데이터를 읽을 수 있는 시점을 구분해야 한다. [F의 메모리 및 실행 모델](language-design-roadmap.md#f-memory--execution-model)과 연계해 전송 중 버퍼의 수명, 완료 대기, 오류 전달, 컴파일러가 생성하는 전송과의 관계를 검토한다.
