
# NASM

## 명령어 구조

<img src="/assets/55140902/f61b6ff8-335e-485f-b5ec-0cb3c7af904e" width="400" height="300">

## 명령어 구문 형식

- `opcode`
- `opcode` `operand1`
- `opcode` `operand1`,`operand2`
- `opcode` `operand1`,`operand2`,`operand3`

## 피연산자(operand)

- **직접 피연산자(`imm`; Immediate Operands)**

  10진수 d | 16진수 h, x | 8진수 q | 2진수 b
  -- | -- | -- | --
  0200d<br>0d200<br>200 | 0c8h<br>0hc8<br>0xc8 | 310q<br>0q310 | 11001000b0b<br>1100_1000

- **메모리 피연산자(mem; Memory Operands)**
  > [ base_register + index_register * sacle_factor + displacement ]

  기본 형식 | 예시 | 예시 설명
  -- | -- | --
  [ displacement ] | [750] | 변위(displacement)
  [ base] | [rbp] | base
  [ base + displacement ] | [rbx - 8][rbx + counter] | base + displacementbase + displacement
  [ base + index*sacle ] | [rcx + rdx][rcx + rsi*4] | base + index * scale 1base + index * scale 4
  [ reg + reg * sacle + number ] | [rax + rdi*8 + 500] | 모든 조합

- **주소 지정 방식(adressing mode)**
  
  주소 지정 방식 | 명령어 예시 | c 코드 예시 | 활용 예시
  -- | -- | -- | --
  즉치(immediate) / 상수 | add x, 3 | x = 3 | 상수 값의 연산
  레지스터(register) | add x, y | x = y | 연산 중간 결과 저장
  직접 지정(direct) | add x, [1000] | x = *(1000) | 전역 변수 접근
  레지스터 간접 지정(indirect) | add x, [y] | x = *y | 포인터 접근
  거리 지정(displacement) | add x, 4[y] | x = *(4 + y) | 지역 변수 접근
  레지스터 거리 지정(index) | add x, [y + z] | x = *(y + z) | 배열 접근

## 명령어 집합(ISA; Instruction Set Architecture)

소프트웨어와 하드웨어 사이의 약속. 기계가 이해할 수 있는 명령어 코드의 집합

## 명령 코드(opcode; operation code)

> 명령어 집합과 1:1로 매칭되는 니모닉
![image](https://github.com/iijung/libasm/assets/55140902/a664ddd0-7784-4880-a49e-2604904074f4)


항목 | 명령 코드(opcode) | 명령어 집합(ISA) | 어셈블리어(assembly)
-- | -- | -- | --
정의 | 하드웨어의 동작 | H/W와 S/W 간 인터페이스 | 소프트웨어 동작
특징 | CPU가 지원하는 명령어 | 프로세서가 지원하는 명령어 | 어셈블러가 지원하는 명령어
예시 | 0001 0001 0010 | ADD r1, r2 | %macro my_add 2<br>ADD %1, %2<br>%endmacro<br>my_add r1, r2 | 



