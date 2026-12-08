---
title: "마이크로 프로세서의 이해 - Final Exam"
description: "마이크로 프로세서의 이해 기말고사 대비 예상문제집"
date: "2026-12-08"
keywords: "Assembler, KNU"
---

## TOY Processor
![TOY-Processor](/img/microprocessor/TOY-Processor.webp)

### 1. Register File 내부에 Decoder가 필요한 이유는?
8개의 레지스터 중 데이터를 기록할 하나의 레지스터를 선택하기 위함

### 2. 해당 Decoder의 입력 신호는?
IR[DR]의 3비트 값, 실제 기록은 LdREG 신호에 의해 허용됨

### 3. Register File 내부에 MUX가 필요한 이유는?
여러 레지스터 중 지정된 레지스터에 저장된 값을 읽기 위함

### 4. Register File 내부 MUX의 선택 신호는?
각 출력에 대응하는 IR[SR], IR[SR2], IR[DR]

### 5. ALU 내부에 MUX가 필요한 이유는?
여러 산술 및 논리 연산 회로의 결과 중 하나를 선택하기 위함

### 6. ALU 내부 MUX의 선택 신호는?
IR[ALU]의 3비트 값

### 7. MUX1이 필요한 이유는?
ALU의 두 번째 피연산자로 레지스터 값과 즉석값 중 하나를 선택하기 위함

### 8. MUX1의 선택 신호는?
IR[V], 0이면 VSR2, 1이면 VAL32를 선택한다.

### 9. SignExt가 필요한 이유는?
16비트 즉석값을 부호가 유지되는 32비트 값으로 확장하기 위함

### 10. SignExt는 어떻게 구현하는가?
16비트 입력의 최상위 비트 b15를 상위 16비트에 복제함

### 11. NZ Logic이 필요한 이유는?
Data Bus의 값이 음수인지 또는 0인지 판단하기 위함

### 12. NZ Logic은 어떻게 구현하는가?
N은 최상위 비트 b31을 이용하고, Z는 전체 비트가 0인지 검사하여 생성한다.

### 13. CCR이 필요한 이유는?
연산 결과의 N, Z 상태를 저장하여 이후 조건부 명령어에서 사용하기 위함

### 14. LdREG Logic이 필요한 이유는?
CCR의 상태와 IR[CC]의 조건을 비교하여 레지스터에 값을 기록할지 결정하기 위함

### 15. LdREG Logic의 입력과 출력은?
입력은 IR[CC], CCR의 N과 Z, LdDR이며 출력은 LdREG이다.

### 16. 전송 게이트가 필요한 이유는?
여러 회로가 공유하는 버스에 필요한 출력만 연결하기 위함

### 17. Control Logic이 순차논리인 이유는?
현재 상태를 기억하고 입력과 현재 상태에 따라 출력 및 다음 상태를 결정하기 때문

### 18. PC 증가를 위한 별도의 회로가 필요한 이유는?
Decode 단계에서 공통 ALU나 버스를 사용하지 않고 R7을 증가시키기 위함

### 19. 각 상태별

| 상태 | Address Bus | Data Bus | 이유 설명 |
| --- | --- | --- | --- |
| Fetch | VPC | Memory | PC가 가리키는 주소에서 명령어를 읽어 IR에 저장하기 위해 |
| Decode | 없음 | 없음 | PC를 증가시키고 OP를 통해 다음 실행 상태를 결정하기 위해 |
| ADD | 없음 | ALU | ALU의 연산 결과를 목적지 레지스터에 저장하기 위해 |
| LDR | ALU | Memory | ALU가 계산한 주소의 메모리 값을 읽어 목적지 레지스터에 저장하기 위해 |
| STR | ALU | VDR | ALU가 계산한 주소에 DR이 지정한 레지스터의 값을 저장하기 위해 |
| BR | 없음 | ALU | ALU가 계산한 분기 주소를 조건 만족 시 PC에 저장하기 위해 |

> ALU 그룹 (000): `ADD`, `SUB`, `CMP`, `AND`, `OR`, `XOR`, `COPY`, Shift(`LSL`, `LSR`, `ASL`, `ASR`)

> LDR 그룹 (001): `LOAD`, `LDR`

> STR 그룹 (010): `STORE`, `STR`

> BRR 그룹 (011): `BR`, `BRR`, `LEA`, `LINK`, `RET`

## ARM vs x86

### 1. ARM과 x86의 레지스터 집합을 비교하시오.

ARM은 R0부터 R15까지 32비트 레지스터를 사용하며 R13은 스택 포인터, R14는 링크 레지스터, R15는 PC로 사용한다.

x86은 8개의 32비트 범용 레지스터와 별도의 EIP, EFLAGS를 사용한다.

### 2. ADD 명령어를 예로 들어 산술논리 연산 명령어의 표현 형식을 비교하시오.

```asm
ADD R0, R1, R2
addl %ebx, %eax
```
ARM은 3 오퍼랜드 형식으로 목적지 레지스터와 두 입력 오퍼랜드를 별도로 지정한다.

x86의 일반적인 ADD 명령어는 2 오퍼랜드 형식으로 입력 오퍼랜드 중 하나를 목적지로 사용한다.

### 3. 메모리 접근 명령어들을 비교하시오.

| 동작 | ARM | x86 |
| --- | --- | --- |
| 메모리 읽기 | LDR R0, [R1] | movl (%ebx), %eax |
| 메모리 쓰기 | STR R0, [R1] | movl %eax, (%ebx) |
| 오프셋 접근 | LDR R0, [R1, #4] | movl 4(%ebx), %eax |
| ADD에서 메모리 직접 접근 | 불가능 | 가능 |

ARM은 Load/Store 구조로 메모리 접근을 위해 LDR과 STR 등의 별도 명령어를 사용한다. 산술논리 연산은 레지스터 값이나 즉석값을 대상으로 수행한다.

반면 x86은 MOV뿐만 아니라 ADD 등의 산술논리 연산 명령어에서도 메모리에 직접 접근할 수 있다.

### 4. 함수 호출과 복귀 방식을 비교하시오.
| 구분 | ARM | x86 |
| --- | --- | --- |
| 함수 호출 | BL func | call func |
| 복귀 주소 저장 | LR(R14) | 스택 |
| 함수 복귀 | MOV PC, LR | ret |

ARM은 BL 명령어를 실행하면 복귀 주소를 링크 레지스터인 R14에 저장하고 함수로 분기한다.

x86은 CALL 명령어를 통해 복귀 주소를 스택에 저장하고 함수로 분기한다.

복귀할 때는 ARM은 LR의 값을 PC에 복사하며, x86은 스택에서 복귀 주소를 꺼내 EIP에 저장한다.

### 5. 스택 PUSH와 POP 방식을 비교하시오.

| 동작 | ARM | x86 |
| --- | --- | --- |
| PUSH | STR R0, [R13, #-4]! | pushl %eax |
| POP | LDR R0, [R13], #4 | popl %eax |
| 스택 포인터 | R13 | ESP |

ARM은 STR과 LDR의 주소 갱신 기능을 이용하여 스택 연산을 수행할 수 있다.

x86은 별도의 PUSH와 POP 명령어를 제공한다.

### 6. 인터럽트 처리 방식을 비교하시오.
ARM은 소프트웨어 인터럽트가 발생하면 기존 CPSR과 복귀 주소를 SPSR_svc 및 R14_svc에 저장한다.

x86은 기존 상태 정보와 복귀 주소를 스택에 저장한다.

두 프로세서 모두 OS 처리가 끝나면 저장된 상태 정보와 복귀 주소를 복원한다.

### 7. 조건부 실행 방식을 비교하시오.
강의에서 다루었던 ARM 명령어는 조건 코드를 사용하여 산술논리 연산 명령어도 조건부로 실행할 수 있다. 예를 들어 `ADDEQ`는 Z 플래그가 1일 때만 실행한다.

x86의 일반적인 산술논리 연산 명령어는 이러한 조건 접미사를 지원하지 않으므로 주로 조건 분기 명령어를 이용해 실행 여부를 결정한다.

### 8. RISC와 CISC의 특징을 비교하시오.

| 구분 | ARM | x86 |
| --- | --- | --- |
| 명령어 집합 | RISC | CISC |
| 명령어 길이 | ARM State 기준 32비트 고정 | 1~15바이트 가변 |
| 산술 명령어 | 일반적으로 3 오퍼랜드 | 일반적으로 2 오퍼랜드 |
| 메모리 접근 | Load/Store 구조 | 다양한 명령어에서 접근 가능 |
| 명령어 디코딩 | 상대적으로 단순 | 상대적으로 복잡 |

ARM은 RISC 구조로 비교적 단순하고 규칙적인 명령어 형식을 사용하며 메모리 접근과 산술 연산을 분리한다.

x86은 CISC 구조로 가변 길이 명령어와 다양한 주소 지정 방식을 지원하며 하나의 명령어에서 복합적인 처리를 수행할 수 있다.

### 9. 주소 지정 및 LEA 명령어를 비교하시오.

| 동작 | ARM | x86 |
| --- | --- | --- |
| 메모리 값 읽기 | LDR R0, x | movl x, %eax |
| 주소 가져오기 | MOV R0, x | leal x, %eax |
| 즉석값 지정 | MOV R0, #3 | movl $3, %eax |

ARM은 메모리 접근에 LDR을 사용하므로 MOV를 통한 주소 복사와 구분할 수 있다.

x86은 MOV에서 메모리 값을 읽는 동작을 지원하므로 메모리의 값이 아닌 유효 주소를 얻기 위해 LEA 명령어를 사용한다.

## 함수 호출과 어셈블리 언어

### 레지스터의 역할
| 레지스터 | 명칭 | 역할 |
| --- | --- | --- |
| R0 | Return Value | 함수 반환값 전달 |
| R4 | FP | 스택 프레임의 기준 주소 |
| R5 | SP | 현재 스택의 위치 |
| R6 | LR | 함수가 복귀할 주소 |
| PC | Program Counter | 명령어 실행 위치 |


| 명령어 | 동작 |
| --- | --- |
| LINK | 복귀 주소를 R6에 저장 |
| BR nzp | 지정한 주소로 무조건 이동 |
| RET | R6에 저장된 주소로 복귀 |
| PUSH | SP를 감소시키고 스택에 값 저장 |
| POP | 스택에서 값을 읽고 SP 증가 |

### 스택 프레임의 구조

```c
int x, result;

int sum(int a, int b) {
    int temp, value;
    temp = a + b;
    value = temp * 2;
    return value;
}
```

| 대상 | FP 기준 위치 |
| --- | --- |
| temp | -1 |
| value | -2 |
| n번째 지역 변수 | -n |
| FP | 0 |
| LR | +1 |
| a | +2 |
| b | +3 |

> 매개변수는 역순으로 PUSH하며, 지역 변수는 낮은 주소 방향으로 할당한다.

### 함수 반환값 전달
반환할 지역 변수의 값을 R0 레지스터에 저장한 후 RET 명령어를 통해 호출한 함수로 복귀한다. 호출한 함수는 R0에서 반환값을 얻는다.

```asm
LDR R0, R4, -2  ; value를 R0에 저장
; 스택 프레임 복구
RET
```

### 함수 호출 및 복귀 절차
`result = sum(x, 5)`

1. 매개변수 전달: 5, x 순서로 스택에 PUSH
2. 함수 호출: LINK로 복귀 주소 저장, BR로 sum 이동
3. 스택 프레임 생성: LR, FP 저장 → FP 설정 → 지역 변수 공간 할당
4. 함수 실행: `temp = a + b`를 계산한 뒤 `value = temp * 2`를 계산
5. 반환값 설정: `value`를 R0에 저장
6. 스택 프레임 복구: SP, FP, LR 복구 후 RET
7. 호출한 함수에서 처리: 인수에 사용한 스택 공간 해제, R0를 result에 저장

> 함수 이름이나 매개변수의 개수가 달라져도 동일한 절차가 적용됨


## 입출력 장치 제어와 OS 기능 호출

### Startup Code
TOY C 컴파일러는 main 함수 실행 전에 Startup Code를 배치한다. 스택 포인터를 초기화하고 LINK와 BR 명령어를 통해 main 함수를 호출한다. main 함수에서 RET 명령어로 복귀하면 SWI 255가 실행되어 프로그램이 종료된다.

```c
LEA R5, _END
ADD R5, R5, 1024
LINK
BR nzp, main
SWI 255
```

### 일반 함수 호출과 시스템 호출의 차이

| 구분 | 일반 함수 호출 | 시스템 호출 |
| --- | --- | --- |
| 호출 | LINK + BR | SWI |
| 복귀 | RET | RTI |
| 복귀 주소 저장 | O | O |
| 상태 레지스터 저장 | X | O |
| 프로세서 모드 변경 | X | O |
| 상태 및 모드 복구 | X | O |

일반 함수 호출은 복귀 주소를 저장하고 실행 위치를 변경하지만, OS 기능 호출은 프로세서 모드를 OS 모드로 변경해야 한다. 따라서 SWI는 복귀 주소와 상태 레지스터를 저장하고 OS 모드로 전환하며, RTI는 이전 상태 레지스터와 실행 위치를 복구한다.

### 입출력 장치의 레지스터
| 레지스터 | 주소 | 역할 |
| --- | --- | --- |
| KBDATA | 0xFFFFFF00 | 키보드 입력 데이터 |
| KBSC | 0xFFFFFF01 | 키보드 상태 및 제어 |
| DPDATA | 0xFFFFFF02 | 화면 출력 데이터 |
| DPSC | 0xFFFFFF03 | 화면 상태 및 제어 |

상태 레지스터는 장치의 상태를 확인하고, 제어 레지스터는 장치의 동작을 요청하거나 상태를 재설정하며, 데이터 레지스터는 실제 입출력 데이터를 저장한다.

### 키보드 입력 및 화면 출력 절차
화면 출력의 경우 그래픽 제어기가 실제 문자를 출력한 뒤 R 비트를 다시 0으로 설정한다.

```mermaid
flowchart LR
    subgraph keyboard["키보드 입력"]
        direction TB
        readKeyboard("KBSC 상태 읽기") --> keyReady{"R = 1?"}
        keyReady -->|아니요| readKeyboard
        keyReady -->|예| readData("KBDATA → R0")
        readData --> clearReady("KBSC의 R ← 0")
    end
    subgraph display["화면 출력"]
        direction TB
        readDisplay("DPSC 상태 읽기") --> displayReady{"R = 0?"}
        displayReady -->|아니요| readDisplay
        displayReady -->|예| writeData("R0 → DPDATA")
        writeData --> setReady("DPSC의 R ← 1")
    end
    keyboard ~~~ display
    classDef transfer stroke:#3984e6,stroke-width:2px
    classDef flag stroke:#299653,stroke-width:2px
    class readData,writeData transfer
    class clearReady,setReady flag
```
* 키보드 입력: R=1이 될 때까지 대기하고, 데이터를 읽은 후 R을 0으로 설정한다.
* 화면 출력: R=0이 될 때까지 대기하고, 데이터를 기록한 후 R을 1로 설정한다.

> 입력은 1 → 읽기 → 0, 출력은 0 → 쓰기 → 1


### SWI 번호
| 명령어 | 기능 |
| --- | --- |
| SWI 0 | 문자 입력 |
| SWI 1 | 문자 출력 |
| SWI 2 | 문자열 입력 |
| SWI 3 | 문자열 출력 |
| SWI 4 | 에코 모드 설정 |
| SWI 255 | 프로그램 종료 |