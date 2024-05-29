

# 중앙 처리 장치(CPU; Centural Processing Unit)

프로세서와 동일한 의미로도 사용되며 Core에 해당하는 핵심 부분이다.

- 내부 버스(Bus)
- 레지스터(Registers)
- 제어 장치(CU; Control Unit)
- 산술 및 논리 장치(ALU; Arithmetic Logical Unit)

## 레지스터
- 데이터를 보관하기 위한 가장 빠른 공간

## 제어 장치(CU; Control Unit)

CPU는 `fetch` → `decode` → `execute` → `store` 사이클에 따라 메모리에 적재된 프로그램(프로세스)을 실행한다.

- Fetch(인출) : 메모리에서 프로그램 카운터가 가리키는 지침을 인출하여 적재
- Decode(해석) : 지침을 명령어로 해석한다.
- Execute(실행) : 명령어를 실행한다.
- Store(저장) : 명령어대로 처리 완료된 데이터를 메모리에 기록
    
![https://www.learncomputerscienceonline.com](https://github.com/iijung/libasm/assets/55140902/2da2c392-2e25-41d1-b0b6-6f92059bee9a)


## 산술 및 논리 장치(ALU; Arithmetic Logical Unit)

> 제어 장치로 부터 전달 받은 제어 신호에 따라 두 레지스터의 값을 연산하여 결과를 누산기에 저장한다.

### ALU 구성 요소
![image](https://github.com/iijung/libasm/assets/55140902/cb0730bc-cce0-4f66-a178-fd00b34faf77)


- 산술 연산 장치: 산술 연산(+, -, ×, ÷)
    | 연산 | 동작 | 기능 |
    | --- | --- | --- |
    | ADD | X ← A + B | A와 B를 더하기 |
    | SUB | X ← A + (~B + 1) | A에 B를 빼기 |
    | MUL | X ← A × B | A와 B를 곱하기 |
    | DIV | X ← A ÷ B | A를 B로 나누기 |
    | INC | X ← A + 1 | A를 1 증가  |
    | DEC | X ← A - 1 | A를 1 감소  |
- 논리 연산 장치: 논리 연산(AND, OR, XOR, NOT 등)
    | 연산 | 동작 | 기능 |
    | --- | --- | --- |
    | AND | X ← A & B | A와 B를 비트단위로 AND 연산  |
    | OR | X ← A | B | A와 B를 비트단위로 OR 연산 |
    | XOR | X ← A ^ B | A와 B를 비트단위로 XOR 연산  |
- 보수기(complementer): 이진 데이터를 2의 보수로 변환
    | 연산 | 동작 | 기능 |
    | --- | --- | --- |
    | NOT | X ← ~A | A의 보수 |
    | NEG | X ← ~A + 1 | A의 음수값 |
- 시프트 레지스터: 이진 데이터의 비트를 이동
    | 연산 | 동작 | 기능 |
    | --- | --- | --- |
    | ASL | X ← A « n | A를 왼쪽으로 n비트 만큼 이동 |
    | ASR | X ← A » n, A[7] ← A[7] | 부호를 유지시킨 채 A를 오른쪽으로 n비트 만큼 이동 |
    | LSL | X ← A « n | A를 왼쪽으로 n비트 만큼 이동 |
    | LSR | X ← A » n | A를 오른쪽으로쪽으로 n비트 만큼 이동 |
    | ROL | X ← A « 1, A[0] ← A[7] | 첫 번째 비트를 마지막 비트로 이동 |
    | ROR | X ← A » 1, A[7] ← A[0] | 마지막 비트를 첫 번째 비트로 이동 |
- 상태 레지스터
    | 플래그 종류 | 부호 | 의미 |
    | --- | --- | --- |
    | 부호 플래그 | S | 연산 결과의 부호가 음수인 경우 1, 양수인 경우 0 |
    | 제로 플래그 | Z | 연산 결과가 0인 경우 1, 아닌 경우 0 |
    | 캐리 플래그 | C | 연산 결과에서 올림수나 빌림수가 발생한 경우 1, 아닌 경우 0 |
    | 오버플로우 플래그 | O | 연산 과정에서 오버플로우가 발생한 경우 1, 아닌 경우 0 |
    | 인터럽트 플래그 | I | 인터럽트가 가능한 경우 1, 아닌 경우 0 |
    | 슈퍼바이저 플래그 | P | 커널 모드인 경우 1, 사용자 모드인 경우 0 |

