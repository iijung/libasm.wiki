> https://nasm.us/docs.php

# 설치

## Ubuntu 환경 
```
$ sudo apt install nasm
```

## 소스 코드 빌드
- 아래의 내용으로 Makefile 생성 후 `make` 실행
```Makefile
.DELETE_ON_ERROR:
.DEFAULT_GOALS  := all

NASM            = nasm
NASM_VERSION    = 2.16.02
NASM_PACKAGE    = $(NASM)-$(NASM_VERSION)
NASM_PREFIX     = $(CURDIR)
NASM_BINDIR     = $(NASM_PREFIX)
NASM_MANDIR     = $(NASM_PREFIX)

all: $(NASM)

clean:
	$(RM) $(NASM_PACKAGE).tar.gz
	$(RM) -r $(NASM_PACKAGE)

fclean: clean
	rm -rf \
	   $(NASM_BINDIR)/nasm \
	   $(NASM_BINDIR)/ndisasm \
	   $(NASM_MANDIR)/man1 \

$(NASM): | $(NASM_PACKAGE)
	cd $(NASM_PACKAGE); \
	./configure \
	   --prefix=$(NASM_PREFIX) \
	   --bindir=$(NASM_BINDIR) \
	   --mandir=$(NASM_MANDIR) \
	   ; \
	$(MAKE) -j install

$(NASM_PACKAGE): $(NASM_PACKAGE).tar.gz
	tar xzf $@.tar.gz

$(NASM_PACKAGE).tar.gz:
	curl -O https://www.nasm.us/pub/nasm/releasebuilds/$(NASM_VERSION)/$@
```

