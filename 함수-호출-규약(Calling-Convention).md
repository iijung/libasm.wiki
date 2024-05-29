# 함수 호출 규약(Calling Convention)
 **함수를 호출할 때 파라미터를 어떤 방식으로 전달할지 정해놓은 규약**

- 인자 전달 순서: `left -> right`, `right -> left`
- 인자 전달 방법: `stack` or `reg`
- 스택 프레임 정리: `caller` or `callee`


 | | 호출 규약 | 인자 전달 순서 | 인자 전달 방법 | 정리
-- | -- | -- | -- | --
32bit | __cdecl | right → left | 스택 | caller
32bit | __stdcall | right → left | 스택 | callee
32bit | __fastcall | right → left | ecx, edx | callee
32bit | __thiscall | right → left | ecx | callee
64bit | - | right → left | man 2 syscall 참고 | callee


## 스택 프레임(Stack Frame)

함수 호출 과정에서 호출되는 함수를 사용하기 위해 할당되는 스택 공간을 의미한다.

- **`sp`(stack pointer)**: 스택 프레임의 끝을 가리키는 스택 포인터
- **`bp`(base pointer)**: 스택 프레임의 시작을 가리키는 베이스 포인터
- **`sfp`(stack frame pointer)**: 이전 스택 프레임의 가리키는 포인터
- **`rip`(instruction pointer)**: 함수가 종료된 후 실행될 다음 명령어의 주소

### 스택 프레임 과정

- **프롤로그(prologue): 함수가 호출될 때 스택 프레임을 설정**
- **에필로그(epilogue): 함수가 종료될 때 스택 프레임을 정리**

프롤로그 → | call | push rbp | mov rbp, rsp | sub rsp, 크기
-- | -- | -- | -- | --
  |   |   |   | `←sp`
  |   |   |   | var2
  |   | `←bp` |  `←bp/sp` | var1 `←bp` 
  | `←bp`| sfp | sfp | sfp
 `←bp` | rip | rip | rip | rip
buf | buf | buf | buf | buf
sfp `←sp` | sfp `←sp` | sfp `←sp` | sfp | sfp
rip | rip | rip | rip | rip
  | ret | pop rbp | leave | 에필로그 ←

### 스택 프레임 매크로 예시 (with nasm)
```nasm
%macro  prologue 1
    push    rbp        ; 이전 베이스 포인터 저장
    mov     rbp, rsp   ; 베이스 포인터 설정
    sub     rsp, %1    ; 스택 공간 예약
    push    rbx
    push    r12
    push    r13
    push    r14
    push    r15
%endmacro

%macro  epilogue 0
    pop     r15
    pop     r14
    pop     r13
    pop     r12
    pop     rbx
    leave              ; 스택 공간 정리
    pop     rbp        ; 이전 베이스 포인터 복구
    ret                ; 함수 종료
%endmacro

sum:
    prologue 8               ; 8byte 공간 확보
    mov dword [rbp],     rdi ; int a = 3
    mov dword [rbp - 4], rsi ; int b = 7
    mov rax, dword [rbp]     ; rax  = a
    add rax, dword [rbp - 4] ; rax += b
    epilogue

caller:
    push rdi
    push rsi
    mov rdi, 3
    mov rsi, 7
    call sum
    pop rsi
    pop rdi
```