---
title: "마이크로 프로세서의 이해 - TOY 프로세서 설계 (2)"
description: "TOY 프로세서 이해하기 2"
date: "2026-12-08"
keywords: "Assembler, KNU"
---

## 제어 신호의 종류와 역할
Control Logic은 현재 프로세서의 상태에 따라 각 회로에 제어 신호를 전달한다. TOY 에서는 총 10개의 주요 제어 신호가 존재한다.

### 버스 연결 제어 신호
| 제어 신호 | 활성화(1) 시 동작 |
| --- | --- |
| AddrPC | PC의 값을 Address Bus에 연결 |
| AddrALU | ALU의 출력을 Address Bus에 연결 |
| DataDR | VDR을 Data Bus에 연결 |
| DataALU | ALU의 출력을 Data Bus에 연결 |

TODO: 이미지

여기서는 전송 게이트가 사용된다. 제어 신호가 1이면 값을 버스에 전달하고, 0이면 해당 출력을 버스에서 분리한다.

### 레지스터 제어 신호
| 제어 신호 | 활성화(1) 시 동작 |
| --- | --- |
| LdIR | Data Bus의 값을 IR에 저장 |
| LdDR | DR에 대한 저장 요청 |
| LdCCR | NZ Logic의 결과를 CCR에 저장 |
| IncPC | PC의 값을 1 증가 |

> 주의할 점은 LdDR이 1이라고 반드시 레지스터에 저장되는 건 아니다. CC와 CCR을 통해 저장 조건까지 만족해야 LdREG가 1이 된다.

### 메모리 제어 신호
| MemEn | MemWr | 동작 |
| --- | --- | --- |
| 0 | X | 메모리 사용하지 않음 |
| 1 | 0 | 메모리 읽기 |
| 1 | 1 | 메모리 쓰기 |

> MemEn은 메모리 활성화 여부, MemWr은 읽기와 쓰기를 구별하는 신호다.

## ✨상태별 명령어 실행✨
가장 중요한 부분

각 상태에서 어떤 제어 신호가 활성화되어야 하는지 암기하기보단, 수행할 동작을 보고 필요한 신호를 유도할 수 있어야 한다.

### Fetch (111) - 명령어 읽기

$$$
IR\leftarrow M[PC]
$$$

![TOY-Fetch-(111)](/img/microprocessor/TOY-Fetch-(111).svg)

| 구분 | 내용 |
| --- | --- |
| Address Bus | PC |
| Data Bus | Memory |
| 활성화 신호 | AddrPC, MemEn, LdIR |
| MemWr | 0 |
| 다음 상태 | 110 |

PC를 통해 명령어가 위치한 메모리 주소를 지정하고, 메모리에서 읽은 명령어를 IR에 저장한다.

### Decode (110) - 명령어 해독
$$$
PC\leftarrow PC+1
$$$

$$$
State\leftarrow IR[OP]
$$$

| 구분 | 내용 |
| --- | --- |
| Address Bus | 없음 |
| Data Bus | 없음 |
| 활성화 신호 | IncPC |
| 다음 상태 | IR[OP] |

IR에 저장된 OP를 통해 다음 실행 상태를 결정한다.

> PC는 내부의 별도 가산기를 통해 증가하기 때문에 Address Bus와 Data Bus를 사용하지 않는다.

> Fetch가 아닌 Decode에서 PC를 증가시키는 점이 중요

### ALU (000) - 산술논리 연산
**Example:** `ADD R1, R2, R3`

![TOY-ALU-(000)](/img/microprocessor/TOY-ALU-(000).svg)

| 구분 | 내용 |
| --- | --- |
| Address Bus | 없음 |
| Data Bus | ALU |
| 활성화 신호 | DataALU, LdDR, LdCCR |
| 다음 상태 | 111 |

ALU 연산 결과를 Data Bus를 통해 목적지 레지스터에 전달한다. 또한 NZ Logic을 통해 CCR을 갱신한다. CMP의 경우 CC가 000이므로 레지스터에 결과를 저장하지 않고 CCR만 갱신한다.

### LDR (001) - 메모리 읽기
**Example:** `LDR R1, R2, 4`

![TOY-LDR-(001)](/img/microprocessor/TOY-LDR-(001).svg)

| 구분 | 내용 |
| --- | --- |
| Address Bus | ALU |
| Data Bus | Memory |
| 활성화 신호 | AddrALU, MemEn, LdDR |
| MemWr | 0 |
| 다음 상태 | 111 |

> ALU는 데이터 연산이 아닌 메모리 주소 계산에 사용된다. 실제 저장할 데이터는 메모리에서 읽어온다.

### STR (010) - 메모리 쓰기
**Example:** `STR R1, R2, 4`

![TOY-STR-(010)](/img/microprocessor/TOY-STR-(010).svg)

| 구분 | 내용 |
| --- | --- |
| Address Bus | ALU |
| Data Bus | VDR |
| 활성화 신호 | AddrALU, DataDR, MemEn, MemWr |
| 다음 상태 | 111 |

LDR과 동일하게 ALU가 주소를 계산한다.

하지만 메모리에 데이터를 저장해야 하므로 DR이 지정한 레지스터의 값을 VDR을 통해 Data Bus로 전달한다.

> STR에서 ALU의 출력은 주소고, VDR의 출력은 데이터다.

### BRR (011) - 분기 및 주소 계산
**Example: **: `BR z, address`

$$$
PC\leftarrow PC+offset
$$$

| 구분 | 내용 |
| --- | --- |
| Address Bus | 없음 |
| Data Bus | ALU |
| 활성화 신호 | DataALU, LdDR |
| 다음 상태 | 111 |

BR은 메모리 주소를 계산하는 것처럼 보이지만, 실제로 메모리에 접근하는건 아니다. ALU에서 계산한 주소를 PC 레지스터에 저장하는 동작이므로 Data Bus를 사용한다. 실제 PC 저장 여부는 CC와 CCR에 의해 결정된다.

> ALU 그룹과 BRR 그룹의 제어 신호 차이는 LdCCR이다.