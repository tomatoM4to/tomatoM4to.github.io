---
title: "마이크로 프로세서의 이해 - Assembler (2)"
description: "보수, shift를 통한 곱셈과 나눗셈, 그리고 간접 어드레싱과 직접 어드레싱에 관한 차이점에 대한 예기"
date: "2026-10-10"
keywords: "Assembler, KNU"
---

## TOY 프로세서의 기본 구조

![TOY-basic-structure](/img/microprocessor/TOY-basic-structure.svg)

| 구성요소 | 역할 |
| --- | --- |
| Control Logic | 현재 상태에 따라 각 회로에 제어 신호 전달 |
| IR | 현재 실행할 기계어 명령어 저장 |
| Register File | R0~R7 레지스터의 값 저장 및 출력 |
| ALU | 산술논리 연산 및 메모리 주소 계산 |
| CCR | 연산 결과의 N, Z 상태 저장 |
| Data Bus | 명령어, 데이터, 연산 결과 전달 |
| Address Bus | 접근할 메모리 주소 전달 |

> 핵심은 Control Logic이 동작을 제어하고, 나머지 회로가 실제 데이터를 처리한다는 점

## 일관된 기계어 형식
TOY는 회로를 단순화 하기 위해 모든 명령어의 기계어 형식을 최대한 일관되계 설계한다.


![TOY-instruction-format](/img/microprocessor/TOY-instruction-format.svg)

| 필드 | 비트 수 | 의미 |
| --- | --- | --- |
| OP | 3 | 명령어 그룹 선택 |
| ALU | 3 | ALU 연산 종류 선택 |
| CC | 3 | 목적지 레지스터에 저장할 조건 |
| DR | 3 | 목적지 레지스터 번호 |
| SR | 3 | 첫 번째 소스 레지스터 번호 |
| V | 1 | 두 번째 피연산자의 종류 |
| SR2 | 3 | 두 번째 소스 레지스터 번호 |
| SR2/VAL | 16 | 즉석값을 사용할 경우의 값 |

> V가 0이면 레지스터를 사용하고, V가 1이면 즉석값을 사용한다.

### 왜 일관되게 설계하나?
명령어의 종류가 달라지더라도 IR의 각 필드를 해당 회로에 직접 연결할 수 있기 때문, 예를 들어 OP는 Control Logic에, ALU 코드는 ALU에, DR, SR, SR2는 Register File에 직접 전달한다.

### Checkpoint
명령어의 각 필드가 동일한 위치에 존재하도록 설계하면 명령어 종류에 관계없이 IR의 각 비트를 해당 회로에 직접 연결할 수 있으므로 명령어 해독 및 제어 회로를 단순화 할 수 있다.

## Register File과 디코더
Register File에는 R0부터 R7까지 총 8개의 레지스터가 존재한다.

### 디코더가 필요한 이유
연산 결과를 저장할 때는 8개의 레지스터 중 하나만 선택해야 한다.

![TOY-register-file-and-decoder](/img/microprocessor/TOY-register-file-and-decoder.svg)

3비트 DR을 디코더에 입력하여 8개의 출력 중 하나를 활성화 한다. 활성화된 출력은 LdREG신호와 AND 연산을 거쳐 해당 레지스터의 저장 신호가 된다.

$$
\mathrm{LdR}_i = \mathrm{Decoder}_i(\mathrm{DR}) \land \mathrm{LdREG}
$$

### Register File 내부의 MUX
레지스터에 값을 저장할 때는 디코더가 필요하지만, 레지스터의 값을 읽을 때는 MUX가 필요하다.

| 출력 | MUX 선택 신호 | 역할 |
| --- | --- | --- |
| VDR | IR[DR] | DR이 지정한 레지스터의 값 |
| VSR | IR[SR] | 첫 번째 피연산자 값 |
| VSR2 | IR[SR2] | 두 번째 피연산자 값 |
| VPC | 별도 MUX 없음 | R7(PC)의 값 직접 출력 |

VDR은 특히 STORE/STR 명령어에서 사용된다.

### Checkpoint
**Q. Register File 내부에 디코더가 필요한 이유는?**

A. 8개의 레지스터 중 명령어에서 지정한 하나의 레지스터만 선택하여 연산 결과를 저장하기 위해 필요하다.

**Q. 디코더의 입력 신포는?**

A. IR의 DR필드에 해당하는 3비트 신호

## ALU와 멀티플렉서
ALU 내부에는 여러 연산을 수행하는 외로가 존재한다. 각각의 연산 회로에서 생성된 결과 중 명령어에서 요구하는 하나의 결과를 선택해야 한다.

![TOY-ALU-and-MUX](/img/microprocessor/TOY-ALU-and-MUX.svg)

| ALU 코드 | 수행 연산 |
| --- | --- |
| 000 | ADD |
| 001 | SUB / CMP |
| 010 | AND |
| 011 | OR |
| 100 | XOR / NOT |
| 101 | COPY |
| 110 | Logical Shift |
| 111 | Arithmetic Shift |

> ALU의 연산 종류는 IR의 ALU필드에 의해 결정된다.

### Checkpoint
**Q. ALU 내부에 멀티플렉서가 필요한 이유는?**

A. 각 산술논리 연산 회로의 출력 중 현재 명령어에서 요구하는 연산 결과 하나를 선택하여 ALU의 출력으로 전달히기 위해

**Q. 해당 멀티플렉서의 선택 신호는?**

A. IR의 ALU 필드에 해당하는 3비트 신호

### ALU 입력의 MUX1
ALU 내부의 MUX와는 별도로, 두 번쨰 피연산자를 선택하는 MUX1이 존재한다.

![TOY-MUX1](/img/microprocessor/TOY-MUX1.svg)

| IR[V] | MUX1 출력 | 의미 |
| --- | --- | --- |
| 0 | VSR2 | 레지스터 값 사용 |
| 1 | VAL32 | 즉석값 사용 |

> VAL32는 16비트 즉석값을 32비트로 부호 확장(Sign Extension)한 값이다.

## CC와 CCR의 관계

CC와 CCR은 서로 다른 개념이다.

| 구분 | CC | CCR |
| --- | --- | --- |
| 위치 | IR 내부 | 별도 레지스터 |
| 구성 | N, Z, P | N, Z |
| 의미 | 실행 결과를 저장할 조건 | 이전에 갱신된 연산 결과 상태 |

CCR의 N과 Z를 이용하여 결과가 양수인지, 음수인지, 0인지 판별한다.

| 결과 상태 | CCR[N] | CCR[Z] |
| --- | --- | --- |
| 음수(N) | 1 | 0 |
| 0(Z) | 0 | 1 |
| 양수(P) | 0 | 0 |

TODO: 더 뭔갈 써야함

## 네 가지 명령어 그룹

TOY에선 회로와 상태의 개수를 줄이기 위해 21개의 명령어를 4개의 명령어 그룹으로 통합한다. SWI와 RTI는 이번 TOY의 회로 설계에서 제외된다.

| 그룹 | OP 코드 | 포함 명령어 | 기본 동작 |
| --- | --- | --- | --- |
| ALU | 000 | ADD, SUB, CMP 등 12개 | 산술논리 연산 |
| LDR | 001 | LOAD, LDR | 메모리 읽기 |
| STR | 010 | STORE, STR | 메모리 쓰기 |
| BRR | 011 | BR, BRR, LEA, LINK, RET | 주소 계산 및 저장 |

### ALU 그룹
연산 종류만 다를 뿐 실행 구조는 동일하다

$$
\mathrm{DR} \leftarrow \mathrm{ALU}(\mathrm{V1},\mathrm{V2})
$$

연산 결과를 DR에 저장하고 CCR을 갱신한다. 단, CMP는 CC가 000이므로 DR에 저장하지 않는다.

### LDR 그룹

$$
\mathrm{DR} \leftarrow M[\mathrm{SR}+\mathrm{offset}]
$$

| 명령어 | 실행 동작 |
| --- | --- |
| LOAD | $\mathrm{Rd} \leftarrow \mathrm{M}[\mathrm{R7} + \mathrm{offset}]$ |
| LDR | $\mathrm{Rd} \leftarrow \mathrm{M}[\mathrm{Ra} + \mathrm{offset}]$ |

LOAD는 LDR에서 주소 레지스터로 PC(R7)를 사용하는 특수한 경우다. ALU의 ADD 기능을 이용하여 메모리 주소를 계산한다.

### STR 그룹

$$
M[\mathrm{SR}+\mathrm{offset}] \leftarrow \mathrm{DR}
$$

| 명령어 | 실행 동작 |
| --- | --- |
| STORE | $\mathrm{M}[\mathrm{R7} + \mathrm{offset}] \leftarrow \mathrm{Rs}$ |
| STR | $\mathrm{M}[\mathrm{Ra} + \mathrm{offset}] \leftarrow \mathrm{Rs}$ |

STORE/STR에서 DR은 목적지가 아니라 저장할 데이터의 소스 레지스터를 의미한다. 따라서 Register File의 VDR 출력이 필요하며, 레지스터에는 결과를 저장하지 않으므로 CC는 000이다.

### BRR 그룹
모든 명령어가 덧셈을 이용한 동일한 실행 구조를 가진다.

$$
\mathrm{DR} \leftarrow \mathrm{SR}+\mathrm{offset}
$$

| 명령어 | 실행 동작 |
| --- | --- |
| BR | $\mathrm{PC} \leftarrow \mathrm{PC} + \mathrm{offset}$ (조건 만족 시) |
| BRR | $\mathrm{PC} \leftarrow \mathrm{Ra} + \mathrm{offset}$ (조건 만족 시) |
| LEA | $\mathrm{Rd} \leftarrow \mathrm{PC} + \mathrm{offset}$ |
| LINK | $\mathrm{R6} \leftarrow \mathrm{PC} + 1$ |
| RET | $\mathrm{PC} \leftarrow \mathrm{R6} + 0$ |

모두 ALU의 ADD 기능을 활용하지만, ALU그룹과 달리 CCR을 갱신하지 않는다.

### 명령어 그룹 비교 핵심

| 그룹 | ALU 결과의 용도 | 메모리 접근 | CCR 갱신 |
| --- | --- | --- | --- |
| ALU | 연산 결과 | X | O |
| LDR | 메모리 주소 | 읽기 | X |
| STR | 메모리 주소 | 쓰기 | X |
| BRR | 레지스터에 저장할 값 | X | X |

> 이 표를 이해하면 2부에서 상태별로 어떤 제어 신호가 필요한지 쉽게 유도 가능하다.

## Control Logic의 상태 천이도

TOY 프로세서의 Control Logic은 순차논리회로로 구성되며, 현재 상태에 따라 필요한 제어 신호를 발생시킨다.

![TOY-CU-STD](/img/microprocessor/TOY-CU-STD.svg)

| 상태 | 이름 | 동작 | 다음 상태 |
| --- | --- | --- | --- |
| 111 | Fetch | 명령어 읽기 | 110 |
| 110 | Decode | 명령어 해독, PC 증가 | OP |
| 000 | ALU | 산술논리 연산 | 111 |
| 001 | LDR | 메모리 읽기 | 111 |
| 010 | STR | 메모리 쓰기 | 111 |
| 011 | BRR | 주소 계산 및 저장 | 111 |

명령어 그룹의 OP 코드와 실행 상태 번호를 동일하게 설정하여 명령어 해독 회로를 단순화 했다.

### 명령어 실행 순서

이 설계에서 지원하는 일반적인 명령어 하나는 3번의 상태를 거쳐 실행된다.

1. Fetch: PC가 가리키는 메모리에서 명령어를 읽어 IR에 저장한다.
2. Decode: IR의 OP를 통해 다음 상태를 결정하고 PC를 1 증가시킨다.
3. Execute: 해당 명령어 그룹의 동작을 수행한다.

특히 PC가 증가한느 시점은 Fetch가 아니라 Decode 상태라는 점에 주의해야 한다. PC 상태 주소 계산 문제에서 중요한 부분

## Checkpoint
### 1. 일관된 기계어 형식을 사용하는 이유
* OP, ALU, CC, DR, SR, V, SR2/VAL의 역할
* IR의 각 필드를 해당 회로에 직접 연결
* 명령어 해독 및 제어 회로의 단순화

### 2. Register File의 내부 구조
* 디코더가 필요한 이유: 저장할 레지스터 선택
* 디코더의 입력 신호: IR[DR]
* MUX가 필요한 이유: 읽어올 레지스터 선택
* VDR, VSR, VSR2, VPC의 의미
* LdREG와 디코더 출력의 관계

### 3. ALU와 MUX의 역할
* ALU 내부 MUX가 필요한 이유: 여러 연산 결과 중 하나를 선택
* ALU 내부 MUX의 선택 신호: IR[ALU]
* MUX1의 역할: 두 번째 피연산자 선택
* MUX1의 선택 신호: IR[V]
* Sign Extension이 필요한 이유

### 4. CC와 CCR의 관계
* CC: 명령어의 결과 저장 조건(NZP)
* CCR: 연산 결과의 상태(NZ)
* CC가 000, 111일때의 동작
* LdDR과 CC 조건에 따른 LdREG 생성
* CMP와 SUM의 차이

### 5. 네 가지 명령어 그룹과 통합 원리
* ALU(000), LDR(001), STR(010), BRR(011)
* 명령어를 그룹으로 통합하는 이유
* ALU의 ADD 기능을 재사용하는 원리
* 각 그룹의 메모리 접근 및 CCR 갱신 여부

### 6. 특수 명령어의 처리 방법
* NOT → XOR -1
* LOAD → LDR에서 SR을 R7로 지정
* STORE → STR에서 SR을 R7로 지정
* STORE/STR에서 DR을 소스 레지스터로 사용하는 이유
* BR, LEA, LINK, RET가 동일한 그룹인 이유
* BRR 그룹에서 CCR을 갱신하지 않는 이유

### 7. Control Logic의 상태 천이
* Fetch(111) → Decode(110) → Execute
* 각 상태에서 수행하는 동작
* Decode 상태에서 PC를 증가시키는 이유
* 실행 상태 번호와 OP 코드를 일치시키는 이유
* 명령어 하나를 실행하는 데 3클록이 필요한 구조