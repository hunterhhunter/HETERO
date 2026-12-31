# C. Core Language & Semantics

## C.1. Value Model

### C.1.1. Immutable Tensor

모든 논리적 Tensor는 Immutable Value이다.

기본 연산은 입력 Tensor를 직접 수정하지 않고 새로운 논리적 값을 반환한다.

```cpp
auto A = generate([2, 3], |i, j| 1);
auto B = A + 2;
```

`B`를 계산하더라도 `A`의 값은 변경되지 않는다.

새로운 논리적 값을 생성하는 것이 반드시 새로운 물리적 메모리 할당을 의미하지는 않는다.

컴파일러는 기존 값을 더 이상 관찰할 수 없으며 메모리 안전성이 확보된 경우 Buffer Reuse 및 In-place Optimization을 수행할 수 있다.

### C.1.2. Pure Functional Semantics

기본 Tensor 연산과 일반 계산 함수는 Pure Functional Semantics를 따른다.

- 동일한 입력에 대해 정의된 동일한 계산 결과를 제공한다.
- 외부에서 관찰 가능한 임의의 상태 변경을 수행하지 않는다.
- 기존 Tensor의 값을 수정하지 않는다.

학습에 필요한 상태 변경 역시 새로운 Tensor 값을 계산하고 반환하는 방식으로 표현한다.

### C.1.3. Scalar

Scalar는 Rank-0 Tensor로 표현한다. [수치 리터럴](d-static-semantics-and-type-system.md#d33-literal-typing)은 사용 위치에서 정한 Dtype의 스칼라로 평가한다. 기대 타입이 없으면 정수 리터럴은 `i32`, 실수 리터럴은 `f32`를 사용한다. 이미 타입이 정해진 스칼라 변수는 다른 Tensor와 같은 타입 검사 규칙을 따른다.

```cpp
tensor<f32, []> scalar = 1.0;

tensor<f32, [128]> vector = ...;

tensor<f32, [32, 128]> matrix = ...;
```

Scalar와 다차원 Tensor에 일관된 계산 모델을 적용한다.

### C.1.4. Composite Value

복합 자료형으로 Tuple과 [Struct](d-static-semantics-and-type-system.md#d16-immutable-struct)를 지원한다.

Tuple은 서로 다른 Dtype, Rank, Shape의 Tensor를 묶을 수 있다.

Struct는 이름이 있는 필드에 Tensor, Tuple 또는 다른 Struct 값을 담는다. Tuple과 Struct는 모두 Immutable Value로 취급한다.

## C.2. Type Structure

### C.2.1. Tensor Type

Tensor의 논리적 타입은 다음 정보를 포함한다.

| 구성 요소 | 의미 |
|---|---|
| Dtype | 원소의 자료형 |
| Rank | Tensor 차원의 개수 |
| Shape | 각 차원의 크기 |

타입 표기는 다음 구조를 사용한다.

```text
tensor<Dtype, Shape>
```

Rank는 Shape의 길이에서 결정되므로 별도의 타입 매개변수로 작성하지 않는다.

Device와 Memory Location은 Tensor의 논리적 타입과 구분한다.

### C.2.2. Static Shape & Symbolic Shape

Dtype과 Rank는 정적으로 결정하는 모델을 기본으로 한다.

Shape는 정적 상수 및 Symbolic Dimension을 사용할 수 있다.

```cpp
tensor<f32, [32, 128]> A;

tensor<f32, [B, 128]> X;

tensor<f32, [M, N]> Y;
```

Symbolic Dimension은 차원의 크기 및 차원 사이의 관계를 표현한다.

동일한 Symbolic Dimension을 사용하는 경우 해당 차원의 크기가 같다는 제약을 나타낼 수 있다.

구체적인 Symbolic Dimension의 바인딩 및 제약 풀이 규칙은 D에서 정의한다.

### C.2.3. Rule-based Type System

연산별 타입 및 Shape 규칙을 타입 시스템에 정의한다.

예를 들어 MatMul은 다음 타입 관계를 갖는다.

```text
tensor<T, [M, K]>
× tensor<T, [K, N]>
→ tensor<T, [M, N]>
```

Generic Type Checker는 연산에 정의된 타입 규칙을 해석하여 타입 및 Shape를 검사한다.

복잡한 라이브러리 연산도 타입 규칙을 제공하거나 정의된 계산으로부터 타입을 유도할 수 있어야 한다.

모든 연산을 타입 체커 구현에 개별적으로 하드코딩하는 방식은 지양한다.

### C.2.4. Generic Type Checker

Generic Type Checker는 컴파일 시점에 동작한다.

주요 역할은 다음과 같다.

- Dtype 검사
- Rank 검사
- Shape 검사 및 추론
- Generic Parameter 추론
- Shape Constraint 검사
- Function Overloading Resolution
- 연산 및 함수 반환 타입 검사

컴파일 시점에 Symbolic Shape 제약을 증명하거나 반증할 수 없는 경우의 처리 정책은 아직 확정하지 않았다.

## C.3. Core Operations

### C.3.1. Arithmetic & Comparison

기본 산술 연산을 제공한다.

| 연산자 | 의미 |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `==` | Equality |
| `!=` | Inequality |
| `<`, `>` | Comparison |
| `<=`, `>=` | Comparison |

산술 및 비교 연산은 Tensor의 원소별 계산을 기본으로 한다.

비교 연산은 Boolean Tensor를 생성한다.

[D.3.2](d-static-semantics-and-type-system.md#d32-mixed-dtypes)에 따라 서로 다른 Dtype 사이의 암묵적 변환과 자동 승격을 허용하지 않는다. 정수·부동소수점 연산의 반올림과 오버플로 규칙은 추후 결정한다.

### C.3.2. Implicit Broadcasting

원소별 연산에서 Implicit Broadcasting을 지원한다. Broadcasting은 Shape에만 적용하며 피연산자의 Dtype은 유지한다.

```cpp
tensor<f32, [M, 1]> A = ...;
tensor<f32, [1, N]> B = ...;

auto C = A + B;
```

결과 Shape는 `[M, N]`이다.

기본 Broadcasting 규칙은 다음과 같다.

- 뒤쪽 차원부터 비교한다.
- 두 차원의 크기가 동일하면 해당 크기를 사용한다.
- 한쪽 차원의 크기가 1이면 다른 쪽 크기를 사용한다.
- 부족한 앞쪽 차원은 크기 1로 취급한다.
- 호환되지 않는 차원은 오류로 처리한다.

Generic Type Checker는 컴파일 시점에 Broadcasting 가능 여부를 검사하고 결과 Shape를 추론한다.

정적으로 판단할 수 없는 조건의 처리 방식은 D에서 결정한다.

### C.3.3. Tensor Indexing & Slicing

Tensor Indexing은 읽기 전용으로 제공한다.

Python/NumPy 스타일의 `[]` 문법을 사용하며 모든 Rank에 동일하게 적용한다.

```cpp
tensor<f32, [2, 3, 4]> A = ...;

auto a = A[1, 2, 3];    // []
auto b = A[1];          // [3, 4]
auto c = A[1, 2];       // [4]
auto d = A[:, 1, :];    // [2, 4]
auto e = A[:, 1:3, :];  // [2, 2, 4]
```

| Indexing | 의미 |
|---|---|
| 정수 Index | 해당 축의 특정 원소 또는 부분 Tensor 선택 |
| `:` | 해당 축 전체 선택 |
| `start:end` | 해당 범위 선택 |
| 생략된 뒤쪽 축 | 전체 선택 |

기본 예시는 0-based Indexing 및 끝점을 포함하지 않는 Slicing을 따른다.

Indexing과 Slicing의 결과는 Immutable Tensor이다.

View 또는 Copy로 구현할지는 컴파일러가 결정한다.

Generic Type Checker는 다음을 검사한다.

- Index의 정수 타입 여부
- Index 개수와 Rank
- 정적으로 확인 가능한 Bounds
- 반환 Tensor의 Shape

다음과 같은 직접 수정은 허용하지 않는다.

```cpp
A[0, 1, 2] = 5;  // Error
```

### C.3.4. Tensor Construction

Tensor 생성의 기본 연산으로 `generate`를 제공한다.

```text
generate(shape, index_function)
```

`index_function`은 각 Index에 대응하는 Rank-0 Tensor 값을 반환한다.

```cpp
auto A = generate([2, 3], |i, j| i + j);
```

결과:

```text
[[0, 1, 2],
 [1, 2, 3]]
```

상수값을 반환하는 것도 허용한다.

```cpp
auto B = generate([2, 3], |i, j| 5);
```

결과:

```text
[[5, 5, 5],
 [5, 5, 5]]
```

기존 Tensor를 참조하여 새로운 Tensor를 생성할 수도 있다.

```cpp
auto C = generate(
    [2, 3],
    |i, j| A[i, j] * 2
);
```

Generic Type Checker는 Shape, Index Parameter 개수, 반환 타입 및 결과 Tensor 타입을 검사한다.

`zeros`, `ones`, `full`, `arange` 등의 생성 함수는 Standard Library로 제공한다.

### C.3.5. Reduction

Tensor 집계 연산은 범용 `reduce`를 Core Primitive로 제공한다.

```text
reduce(tensor, axis, init, computation)
```

예시:

```cpp
auto A = generate([2, 3], |i, j| i * 3 + j + 1);

auto B = reduce(A, 1, 0, |acc, x| acc + x);
```

입력:

```text
[[1, 2, 3],
 [4, 5, 6]]
```

결과:

```text
[6, 15]
```

기본적으로 축소한 차원은 결과 Shape에서 제거한다.

모든 축을 축소하면 Rank-0 Tensor를 반환한다.

`sum`, `product`, `max`, `min`, `mean` 등의 연산은 `reduce`를 기반으로 Standard Library에서 제공한다.

Generic Type Checker는 다음 정보를 검사한다.

- Reduction Axis의 유효성
- 초기값 타입
- 누적 함수의 입출력 타입
- 결과 Tensor의 Rank 및 Shape

병렬 Reduction의 결합법칙, 항등원 및 부동소수점 계산 순서에 대한 의미론은 추후 정의한다.

### C.3.6. Tensor Properties & Shape Operations

Tensor의 정보는 점(`.`)으로 읽기 전용 속성에 접근해 조회한다.

| 속성 | 의미 | 결과 |
|---|---|---|
| `A.shape` | 각 차원의 크기 | `tensor<i64, [R]>` (`R`은 A의 Rank) |
| `A.rank` | 차원의 개수 | `tensor<i64, []>` |
| `A.dtype` | 원소의 자료형 | 정적으로 결정되는 Dtype |

```cpp
tensor<f32, [2, 3, 4]> A = ...;  // A.dtype은 f32

auto s = A.shape;  // [2, 3, 4]
auto r = A.rank;   // 3
```

Shape를 변경할 때는 `reshape(A, shape)`를 호출한다. 변환 전후의 원소 수가 동일해야 한다.

```cpp
auto B = reshape(A, [6, 4]);  // B.shape는 [6, 4]
auto C = reshape(A, [24]);    // C.shape는 [24]
reshape(A, [5, 5]);           // Shape Error
```

Symbolic Shape Expression도 사용할 수 있다.

```cpp
tensor<f32, [B, M, N]> A = ...;

auto C = reshape(A, [B, M * N]);
```

`transpose`, `flatten`, `squeeze`, `unsqueeze`, `broadcast_to` 등의 추가 연산은 Standard Library에서 제공한다.

### C.3.7. Core Operations Summary

| 분류 | Core Primitive |
|---|---|
| Arithmetic | `+`, `-`, `*`, `/` |
| Comparison | 비교 연산자 |
| Broadcasting | Implicit Broadcasting |
| Access | Indexing, Slicing |
| Construction | `generate` |
| Reduction | `reduce` |
| Tensor Properties | `.shape`, `.rank`, `.dtype` |
| Shape | `reshape` |
| Type Conversion | [`cast<T>(A)`, `bitcast<T>(A)`](d-static-semantics-and-type-system.md#d3-type-conversion--promotion) |

## C.4. Expressions & Variables

### C.4.1. Variable Declaration

C 스타일 변수 선언을 사용한다.

```cpp
tensor<f32, [2, 3]> A = ...;

tensor<f32, [2, 3]> B: gpu0.global = ...;

auto C = A + B;
```

기본 문법 구조:

```text
Type Name = Expression;

Type Name : MemoryLocation = Expression;

auto Name = Expression;
```

`auto`는 타입 추론을 위한 문법이며 변수의 재바인딩 의미를 변경하지 않는다.

### C.4.2. Flexible Rebinding

Tensor 변수는 새로운 Tensor 값으로 재바인딩할 수 있다. 재바인딩 시 Dtype, Rank, Shape의 변경을 허용한다.

Struct 변수도 새로운 Struct 값으로 재바인딩할 수 있다. 기존 Struct의 필드에 직접 대입하는 것은 허용하지 않는다.

```cpp
tensor<f32, [2, 3]> A = ...;

A = reshape(A, [6]);

A = reshape(A, [3, 2]);

A = transpose(A);
```

명시적인 타입 선언은 최초 바인딩의 타입을 검사한다.

최초 타입 선언을 변수의 영구적인 타입 제약으로 취급하지 않는다.

명시적 타입 선언과 `auto`는 동일한 재바인딩 규칙을 사용한다.

### C.4.3. Static Single Assignment

컴파일러 내부에서는 재바인딩을 SSA로 변환한다.

Source:

```cpp
auto A = generate([2, 3], |i, j| 0);

A = A + 1;

A = reshape(A, [6]);
```

Internal SSA:

```text
%A0 : tensor<i32, [2, 3]> = generate(...)
%A1 : tensor<i32, [2, 3]> = add(%A0, 1)
%A2 : tensor<i32, [6]>    = reshape(%A1, [6])
```

소스 수준에서는 변수의 타입이 변경될 수 있지만 각 SSA Value의 타입은 정적으로 결정된다.

제어 흐름의 합류 지점에서는 별도의 타입 일치 규칙을 적용한다.

## C.5. Functions

### C.5.1. Function Declaration

함수 선언은 완전한 C 스타일 문법을 사용한다.

기존에 고려한 `fn` 키워드는 제거한다.

```cpp
ReturnType FunctionName(Parameters) {
    // Computation
    return Expression;
}
```

매개변수 선언은 `Type Name` 형식을 사용한다.

예시:

```cpp
tensor<f32, [32]> compute(
    tensor<f32, [32]> A
) {
    return A * 2.0;
}
```

함수, 매개변수, 변수 선언에 일관된 타입 표기 방식을 사용한다.

### C.5.2. Generic Function & Symbolic Shape

Generic Parameter는 명시적으로 선언한다.

Dtype Parameter는 `dtype`, Dimension Parameter는 `dim`을 사용한다.

```cpp
tensor<T, [M, N]> matmul<
    dtype T, dim M, dim K, dim N
>(
    tensor<T, [M, K]> A,
    tensor<T, [K, N]> B
) {
    // Computation
}
```

함수 호출 시 Generic Parameter를 자동 추론한다.

```cpp
tensor<f32, [32, 64]> A = ...;
tensor<f32, [64, 128]> B = ...;

auto C = matmul(A, B);
```

추론 결과:

```text
T = f32
M = 32
K = 64
N = 128

C : tensor<f32, [32, 128]>
```

Generic Type Checker는 컴파일 시점에 매개변수 타입과 Shape 관계를 검사한다.

### Generic Constraints

추가적인 타입 및 Shape 제약을 표현할 수 있는 기능의 필요성을 인정한다.

다음 `@requires` 문법을 우선 검토한다.

```cpp
@requires(K % 16 == 0)
tensor<T, [M, N]> compute<
    dtype T, dim M, dim K, dim N
>(
    tensor<T, [M, K]> A,
    tensor<T, [K, N]> B
) {
    // Computation
}
```

단, `@requires`의 정식 문법 및 제약 검사 방식은 아직 확정하지 않았다.

하드웨어 최적화에만 필요한 제약과 논리적 계산에 필요한 제약을 구분해야 한다.

### C.5.3. Argument Passing & Return

함수의 인자 전달은 Pass-by-Value Semantics를 사용한다.

Tensor 인자는 물리적인 구현에서 읽기 전용 Tensor Handle로 전달한다.

```cpp
tensor<f32, [N]> compute<dim N>(
    tensor<f32, [N]> A
) {
    A = A + 1.0;
    return A;
}
```

함수 내부에서 매개변수를 재바인딩하더라도 호출자의 변수에는 영향을 주지 않는다.

| 항목 | 정책 |
|---|---|
| 논리적 전달 | Pass-by-Value |
| Tensor의 물리적 전달 | Read-only Tensor Handle |
| Tensor 반환값 | Tensor Handle |
| Tensor 데이터 복사 | 필요한 경우에만 수행 |
| 사용자 포인터 문법 | 일반 계산 함수에서 제공하지 않음 |
| Buffer Lifetime | 컴파일러 및 런타임에서 관리 |

Cross-device Function Call에서 필요한 데이터 전송은 컴파일러가 생성한다.

### Multiple Return Values

Tuple을 사용하여 여러 값을 반환한다.

```cpp
(tensor<f32, [N]>, tensor<f32, [N]>)
optimizer<dim N>(
    tensor<f32, [N]> w,
    tensor<f32, [N]> grad,
    tensor<f32, [N]> momentum
) {
    auto m = 0.9 * momentum + grad;
    auto new_w = w - 0.01 * m;

    return (new_w, m);
}
```

Tuple Destructuring을 지원한다.

```cpp
auto (new_w, new_m) = optimizer(w, grad, momentum);
```

Generic Type Checker는 Tuple의 각 원소에 대해 타입을 검사한다.

### C.5.4. Lambda & Higher-order Function

Rust 스타일 Lambda 문법을 지원한다.

```cpp
|x| x * 2

|i, j| i + j

|acc, x| acc + x
```

여러 문장을 포함하는 Block Lambda도 지원한다.

```cpp
|x| {
    auto y = x * 2;
    return y + 1;
}
```

Lambda의 매개변수 및 반환 타입은 호출 문맥에서 정적으로 추론한다.

### Higher-order Function

함수를 다른 함수의 인자로 전달할 수 있다.

```cpp
tensor<i32, []> add(
    tensor<i32, []> a,
    tensor<i32, []> b
) {
    return a + b;
}

auto B = reduce(A, 0, 0, add);
```

Lambda와 일반 함수 모두 전달할 수 있다.

초기에는 전달되는 함수의 대상을 컴파일 시점에 결정할 수 있어야 한다.

런타임 함수 선택 및 함수 반환을 포함한 완전한 First-class Function은 초기 지원 범위에서 제외한다.

### Closure

Lambda는 외부 값을 Capture할 수 있다.

```cpp
auto A = generate([2, 3], |i, j| 1);

auto B = generate(
    [2, 3],
    |i, j| A[i, j] * 2
);
```

Capture는 Lambda 생성 시점의 논리적 값을 유지한다.

이후 외부 변수가 재바인딩되더라도 이미 Capture한 값은 변경되지 않는다.

외부 상태를 변경하는 Lambda는 허용하지 않는다.

### C.5.5. Function Overloading

다음 기준으로 Function Overloading을 허용한다.

| 기준 | 허용 여부 |
|---|---|
| 매개변수 개수 | 허용 |
| Dtype | 허용 |
| Rank | 허용 |
| Shape | 허용 |
| 매개변수 타입 순서 | 허용 |
| 위 조건들의 조합 | 허용 |

예시:

```cpp
tensor<f32, [N]> compute<dim N>(
    tensor<f32, [N]> A
) {
    return A * 2.0;
}

tensor<f32, [M, N]> compute<dim M, dim N>(
    tensor<f32, [M, N]> A
) {
    return A * 3.0;
}
```

### Overloading Resolution

컴파일 시점에 호출할 함수를 결정한다.

더 구체적인 타입을 가진 구현을 우선 선택한다.

```cpp
tensor<T, [N]> compute<dtype T, dim N>(
    tensor<T, [N]> A
) {
    return A + A;
}

tensor<f32, [128]> compute(
    tensor<f32, [128]> A
) {
    return A * 2.0;
}
```

`tensor<f32, [128]>`에 대해서는 특수화된 구현을 우선 선택한다.

유일한 최우선 후보를 결정할 수 없다면 컴파일 오류를 발생시킨다.

다음 차이만으로는 Overloading을 허용하지 않는다.

- 반환 타입
- 매개변수 이름
- Generic Parameter 이름
- 함수 본문
- Device Annotation
- Schedule

Generic Constraint, Memory Location, Tuple 및 함수 타입에 따른 Overloading은 추후 결정한다.

### C.5.6. Recursive Function

재귀 함수는 지원하지 않는다.

- 직접 재귀 금지
- 간접 재귀 금지
- 일반 함수 합성 허용
- 반복 계산은 반복문 및 Tensor 연산으로 표현

컴파일러는 호출 대상을 해석한 후 Call Graph의 순환을 검사한다.

## C.6. Control Flow

### C.6.1. Conditional Statement

C 스타일 조건문을 지원한다.

```cpp
if (condition) {
    A = A + 1;
} else if (other_condition) {
    A = A * 2;
} else {
    A = A - 1;
}
```

조건식은 반드시 Rank-0 Boolean Tensor여야 한다.

```cpp
tensor<bool, []> condition = true;
```

암묵적 Boolean 변환은 허용하지 않는다.

```cpp
if (1) { ... }  // Type Error
```

Rank-1 이상의 Boolean Tensor를 조건으로 사용하려면 `all`, `any` 등의 Reduction을 통해 Rank-0 Boolean 값으로 변환해야 한다.

### Conditional Type Checking

분기 이후 사용되는 변수는 모든 합류 가능한 분기에서 동일한 정적 타입을 가져야 한다.

```cpp
auto A = generate([2, 3], |i, j| 0);

if (condition) {
    A = reshape(A, [6]);
} else {
    A = reshape(A, [3, 2]);
}

auto B = A + 1;  // Type Error
```

위 예시에서는 분기 이후 `A`의 정적 타입이 일치하지 않는다.

특정 디바이스의 동적 분기 지원 여부는 Device Capability Checker에서 검사한다.

### C.6.2. Loop

C 스타일의 `for`, `while` 반복문을 지원한다.

```cpp
for (
    tensor<i32, []> i = 0;
    i < N;
    i = i + 1
) {
    A = A + 1;
}
```

```cpp
while (loss > threshold) {
    auto (new_w, new_loss) = train_step(w);

    w = new_w;
    loss = new_loss;
}
```

정적 및 동적 반복 횟수를 모두 지원한다.

일반 반복문의 기본 의미는 순차 실행이다.

Schedule은 적법한 경우 반복문을 병렬화할 수 있다.

`break`, `continue`를 지원한다.

### Loop-carried Variable

다음 반복으로 전달되는 Loop-carried Variable은 반복 간 동일한 정적 타입을 유지해야 한다.

```cpp
auto A = generate([2, 3], |i, j| 0);

for (...) {
    A = A + 1;             // Valid
    A = reshape(A, [6]);   // Loop Type Error
}
```

반복문의 실행 가능 여부는 디바이스의 Capability에 따라 검사한다.

### C.6.3. Control Flow & SSA

조건문의 합류는 Phi Node 또는 Block Argument를 사용하여 표현한다.

```text
%A0 = generate(...)

if condition:
    %A1 = add(%A0, 1)
else:
    %A2 = mul(%A0, 2)

%A3 = phi(%A1, %A2)
```

반복문은 Loop-carried SSA Value를 사용하여 표현한다.

각 반복에서 생성되는 새로운 Tensor 값은 다음 반복의 입력으로 전달된다.

HCG는 조건문과 반복문을 표현할 수 있는 Control Flow Region을 포함한다.

## C.7. Evaluation Semantics

### C.7.1. Evaluation Strategy

논리적 평가 방식은 Eager Evaluation을 채택한다.

함수 호출은 Call-by-Value Semantics를 따른다.

```cpp
auto A = matmul(X, W);

auto B = relu(A);

auto C = sigmoid(A);

return B + C;
```

논리적으로 각 표현식을 평가하고 해당 결과를 변수에 바인딩한다.

수치 리터럴의 Dtype은 정적 타입 검사에서 결정한다. 평가 시에는 해당 Dtype의 Rank-0 Tensor 값을 직접 사용한다. 타입을 추론하기 위해 오른쪽 피연산자의 타입을 참조하더라도 C.7.2의 평가 순서는 유지한다.

물리적인 실행은 Schedule 및 데이터 의존성에 따라 결정한다.

`B`와 `C`가 서로 독립적이라면 실제 실행에서 병렬화할 수 있다.

Eager Evaluation이 모든 중간 Tensor의 물리적 생성이나 각 문장 사이의 강제 동기화를 의미하지는 않는다.

### C.7.2. Evaluation Order

| 항목 | 평가 규칙 |
|---|---|
| 표현식 | Left-to-Right |
| 함수 호출 | 모든 인자를 평가한 후 함수 본문 평가 |
| 조건문 | 선택된 분기만 평가 |
| 일반 반복문 | 순차 평가 |
| 물리적 실행 | Schedule 및 데이터 의존성에 따라 결정 |

예시:

```cpp
auto A = compute(f(X), g(Y));
```

논리적으로 `f(X)`를 먼저 평가한 후 `g(Y)`를 평가한다.

실제 하드웨어에서는 두 계산이 독립적이고 정의된 프로그램 의미를 보존한다면 병렬 실행할 수 있다.

### C.7.3. Schedule Independence

물리적인 실행 전략은 논리적 계산 의미를 위반해서는 안 된다.

컴파일러는 의미 보존 조건을 만족하는 범위에서 다음 변환을 수행할 수 있다.

- Operation Reordering
- Kernel Fusion
- Parallel Execution
- Buffer Reuse
- Intermediate Buffer Elimination
- 기타 적법한 Schedule Transformation

계산 결과뿐만 아니라 정의된 오류 처리 및 관찰 가능한 프로그램 동작도 보존해야 한다.

정확한 수치 동등성 및 오류 의미론은 추후 정의한다.
