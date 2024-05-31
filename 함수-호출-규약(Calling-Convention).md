## 함수를 호출할 때 파라미터를 어떤 방식으로 전달할지 정해놓은 규약
> 아키텍쳐, 운영체제, 컴파일러에 따라 달라지므로 자세한 내용은 [함수 호출 규약 목록](https://en.wikipedia.org/wiki/X86_calling_conventions#List_of_x86_calling_conventions) 참고
> 
> 윈도우의 경우 [x64 ABI 규칙](https://learn.microsoft.com/en-us/cpp/build/x64-software-conventions?view=msvc-170) 참고

- 매개변수 레지스터: 매개변수를 어떤 레지스터로 전달할지
  - 64bit 기준 리눅스와 맥은 rdi, rsi, rdx, rcx, r8, r9 순서로 전달되며 7번째 부터는 스택을 통해 전달된다.
- 매개변수 스택 순서: 매개변수를 스택에 어떤 순서로 쌓을지
  - `RTL`: Right -> Left 순서로 쌓으므로 오른쪽이 가장 먼저 push 된다.
  - `LTR`: Left -> Right 순서로 쌓으므로 왼쪽이 가장 먼저 push 된다.
- 보관 레지스터(Saved Register): 어떤 레지스터들을 보관해야하는지
  - `Caller Saved`: 호출자가 보관해야하는 휘발성(volatile) 레지스터
  - `Callee Saved`: 피호출자가 보관해야하는 비휘발성(non-volatile) 레지스터
- 스택 정리: 호출자와 피호출자가 어떻게 스택을 정리하는지
  - `Caller`: 호출자가 책임지고 스택 정리
  - `Callee`: 피호출자가 책임지고 스택 정리



## 프로그램 실행에 따른 스택 변화
![image](https://github.com/iijung/libasm/assets/55140902/1836bc88-bcc6-4289-8e8f-58d82a2bf5fb)