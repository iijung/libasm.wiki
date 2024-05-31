# Hello, world 출력
## 빌드
```sh
$ ./nasm -f elf64 -D __LINUX__ -o hello.o hello.s
$ ld -o hello hello.o
$ ./hello
```

## 코드 
```asm
; define syscall number in linux, macos 
%ifdef __LINUX__
    SYS_WRITE   equ 1
    SYS_EXIT    equ 60
%else
    SYS_WRITE   equ 0x2000004
    SYS_EXIT    equ 0x2000001
%endif

; 초기화되지 않은 변수가 저장되는 영역 (.bss)
section .bss
  tmp: resb 10      ; char tmp[10];

; 읽기 전용 데이터가 저장되는 영역 (.data)
section .data
  hello: db "Hello, world", 10
  hellolen equ $-hello

; 어셈블리 코드가 저장되는 영역 (.text)
section .text

; loader가 _start 심볼을 찾을 수 있도록 공개
global _start

; loader에 의해 가장 먼저 실행되므로 어셈블리에서의 main 함수라고 볼 수 있다. (실제로는 _start에서 main을 호출하도록 되어있다)
_start:
  ; write(1, "Hello, world", 13)
  mov rax, SYS_WRITE ; rax = write
  mov rdi, 1         ; rdi = 1
  mov rsi, hello     ; rsi = hello
  mov rdx, 13        ; rdx = 13
  syscall

  ; exit(0);
  mov rax, SYS_EXIT  ; rax = exit
  xor rdi, rdi       ; rdi = 0
  syscall            ; exit(rdi)
```

# [참고] _start vs main
- loader에 의해 _start 심볼이 가장 먼저 실행된다.
  > https://ayedaemon.medium.com/debugging-c-code-b5bf7fe402ee
![image](https://github.com/iijung/libasm/assets/55140902/1a75b206-f1ac-47ff-942a-9ef61ded35de)
