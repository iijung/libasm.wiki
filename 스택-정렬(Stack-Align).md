# 스택 정렬(Stack Align)
- C 함수를 호출할 때는 스택이 16 byte로 정렬되어 있어야 한다.
- 간단히 말해서 레지스터 `sp`가 16의 배수가 아니라면 오류가 발생한다.

### 자동 정렬 매크로 (with NASM)
```asm
%macro  safe_call 1
    push    rbp
    mov     rbp, rsp    ; bp = sp
    sub     rsp, 16     ; 16 byte 만큼 추가 공간을 할당한다.
    and     rsp, -16    ; rsp & 0xfffffff0 이므로 16의 배수가 된다.
    call    %1
    leave               ; sp = bp
                        ; pop rbp
%endmacro
```

## [참고] 관련 오류 상황

### 원인
- 어셈블리로 작성한 코드에 `ft_list_sort(&head, _cmp);` 와 같이 함수 포인터를 넘겨줬을 때 _cmp는 괜찮지만 atoi에서 오류 발생 
  ```c
  extern void ft_list_sort(t_list **begin_list, int (*cmp)());
  
  static int _cmp(void *a, void *b)
  {
    const int num1 = atoi(a);  // 오류 발생!
    const int num2 = atoi(b);
    return num1 - num2;
  }
  ```

### `stack_not_16_byte_aligned_error`
```
Process 38317 stopped
* thread #1, queue = 'com.apple.main-thread', stop reason = EXC_BAD_ACCESS (code=EXC_I386_GPFLT)
    frame #0: 0x00007fff6e6a370a libdyld.dylib`stack_not_16_byte_aligned_error
libdyld.dylib`stack_not_16_byte_aligned_error:
->  0x7fff6e6a370a <+0>: movdqa %xmm0, (%rsp)
    0x7fff6e6a370f <+5>: int3
    0x7fff6e6a3710 <+6>: nop

libdyld.dylib`_dyld_fast_stub_entry:
    0x7fff6e6a3711 <+0>: pushq  %rbp
Target 0: (ft_list_sort) stopped.
(lldb) bt
* thread #1, queue = 'com.apple.main-thread', stop reason = EXC_BAD_ACCESS (code=EXC_I386_GPFLT)
  * frame #0: 0x00007fff6e6a370a libdyld.dylib`stack_not_16_byte_aligned_error
    frame #1: 0x00007ffeefbfc648
    frame #2: 0x0000000100003d38 ft_list_sort`merge.compare_both + 21
    frame #3: 0x0000000100003deb ft_list_sort`divide.left_next_end + 54
    frame #4: 0x0000000100003ddd ft_list_sort`divide.left_next_end + 40
    frame #5: 0x0000000100003dcc ft_list_sort`divide.left_next_end + 23
    frame #6: 0x0000000100003dcc ft_list_sort`divide.left_next_end + 23
    frame #7: 0x0000000100003dcc ft_list_sort`divide.left_next_end + 23
    frame #8: 0x0000000100003dcc ft_list_sort`divide.left_next_end + 23
    frame #9: 0x0000000100003dcc ft_list_sort`divide.left_next_end + 23
    frame #10: 0x0000000100003dcc ft_list_sort`divide.left_next_end + 23
    frame #11: 0x0000000100003dcc ft_list_sort`divide.left_next_end + 23
    frame #12: 0x0000000100003dcc ft_list_sort`divide.left_next_end + 23
    frame #13: 0x0000000100003e29 ft_list_sort`ft_list_sort.start + 45
    frame #14: 0x0000000100003a35 ft_list_sort`main(argc=0, argv=0x00007ffeefbfc950) at ft_list_sort.c:73:2
    frame #15: 0x00007fff6e6a4cc9 libdyld.dylib`start + 1
```