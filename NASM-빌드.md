# 가이드 
 - [NASM 공식 문서](https://nasm.us/docs.php)
 - `man 1 nasm`
   ```
   NASM(1) The Network Assembler Project NASM(1)

   NAME
        Nasm - the Netwide Assembler, a portable 80x86 assembler

   SYNOPSIS
        nasm [ - @ response file ] [ - f format ] [ - o outfile ] [ - l listfile ] [ options ... ] filename

   DESCRIPTION
        The nasm command assembles the filename and directs output to the file outfile if specified.  If the outfile is
        not specified, nasm will derive a default output file name from the name of its input file, usually by appending
        '.o' or '.obj', or by removing all extensions for a raw binary file.  Failing that, the output file name will be
        'nasm.out'
   ...
   ```


# 빌드 예시

```
$ ./nasm -g -w+error=all -f elf64 -MP -MD hello.d -o hello.o hello.s    # for linux
$ ./nasm -g -w+error=all -f macho64 -MP -MD hello.d -o hello.o hello.s  # for macos
```

- 어셈블리 코드 안에서 운영체제를 확인하기 위해 `-D` 옵션으로 매크로를 정의한다.
- 의존성을 자동으로 검사를 위해 `-MP` `-MD` 등의 옵션으로 의존성 파일을 생성한다. 
- 과제에서 64bit를 요구하므로 `-f` 옵션으로 리눅스는 `elf64`, 맥은 `macho64`를 파일 형식으로 지정한다.
- 운영체제에 따라 C 함수 호출 시 조회하는 심볼명이 달라지므로 `--prefix` 옵션으로 접두사를 정의한다. 
  - Linux의 경우 hello 함수 호출 시 hello 심볼을 조회하므로 접두사가 필요없다.
  - Macos의 경우 hello 함수 호출 시 _hello 심볼을 조회하므로 접두사 _ 가 필요하다. 

## Makefile

```Makefile
AS = ./nasm

$(AS): all_nasm

%_nasm:
    $(MAKE) -f nasm.mk $*        # NASM 설치에서 만들어둔 Makefile 실행

ASFLAGS += -g                    # for debug
ASFLAGS += -w+error=all          # for warning (https://www.nasm.us/xdoc/2.16.03/html/nasmdoca.html)
ASFLAGS += -MP -MD $(@:.o=.d)    # for dependencies

ifeq ($(shell uname), Linux)
ASFLAGS += -f elf64 -D __LINUX__
else
ASFLAGS += -f macho64 -D __MACOS__
ASFLAGS += --prefix _
endif

%.o: %.s $(AS)
    $(COMPILE.s) -o $@ $<

...
```

 # [참고] 파일 포맷 

 |  포맷 |  설명 |
 |-----------|------|
 |  bin |  Flat raw binary ( MS - DOS , embedded , ... ) [ default ] |
 |  ith |  Intel Hex Encoded Flat Binary |
 |  srec |  Motorola S-Records Encoded Flat Binary |
 |  August |  Linux a.out |
 |  aoutb |  NetBSD/FreeBSD a.out |
 |  coff |  COFF ( i386 ) ( DJGPP , some Unix variants ) |
 |  elf32 |  ELF32 (i386) (Linux, most Unix variants) |
 |  `elf64` |  ELF64 (x86-64) (Linux, most Unix variants) |
 |  elfx32 |  ELFx32 (ELF32 for x86-64) (Linux) |
 |  as86 |  as86 ( bin86 / dev86 toolchain ) |
 |  obj |  Intel/Microsoft OMF (MS-DOS, OS/2, Win16) |
 |  win32 |  Microsoft Extended COFF for Win32 (i386) |
 |  win64 |  Microsoft Extended COFF for Win64 (X86-64) |
 |  ieee |  IEEE-695 (LADsoft variant) object file format |
 |  macho32 |  Mach-O i386 (Mach, Including MacOS X and Variants) |
 |  `macho64` |  Mach-O x86-64 (Mach, including MacOS X and variants) |
 |  dbg |  Trace of all info passed to output stage |
 |  elf |  Legacy Alias ​​for "elf32" |
 |  macho |  Legacy alias for "macho32" |
 |  win |  Legacy Alias ​​for "win32" |