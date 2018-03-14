Potential Makefile. Tried to compile with clang and `-Weverything`, just for fun.

```
all:
	clang++ -std=c++11 -fcolor-diagnostics CreatePoolFile/CreatePoolFile.cpp -o cpf
	./cpf TEX_STRING rstex.cpp.pre rstex.h.pre
	clang++ -std=c++11 -fcolor-diagnostics -Wno-switch -g rstex.cpp

all:
	clang++ -std=c++11 -fcolor-diagnostics CreatePoolFile/CreatePoolFile.cpp -o cpf
	./cpf TEX_STRING rstex.cpp.pre rstex.h.pre
	clang++ -std=c++11 -fcolor-diagnostics -Wno-logical-op-parentheses -Wno-dangling-else -Wno-switch -g rstex.cpp
	clang++ -std=c++11 -fcolor-diagnostics \
		-Weverything \
		-Wno-unknown-pragmas \
		-Wno-conversion \
		-Wno-shadow \
		-Wno-old-style-cast \
		-Wno-dangling-else \
		-Wno-logical-op-parentheses \
		-Wno-switch \
		-Wno-conditional-uninitialized \
		-Wno-missing-prototypes \
		-Wno-double-promotion \
		-Wno-unreachable-code-break \
		-Wno-dollar-in-identifier-extension \
		-Wno-unreachable-code \
		-Wno-documentation \
		-Wno-unreachable-code-return \
		-Wno-unused-parameter \
		-Wno-missing-variable-declarations \
		-Wno-covered-switch-default \
		-Wno-global-constructors \
		-Wno-switch-enum \
		-Wno-implicit-fallthrough \
		-Wno-c++98-compat \
		-Wno-c++98-compat-pedantic \
		-Wno-padded \
		-Wno-missing-noreturn \
		rstex.cpp

cmp:
	/Library/TeX/texbin/tex -ini test.tex
	mv test.dvi test-TeX.dvi
	mv test.log test-TeX.log
	dvitype test-TeX.dvi > test-TeX.dvi.txt

	./a.out test.tex
	mv test.log test-rsTeX.log
	mv test.dvi test-rsTeX.dvi
	dvitype test-rsTeX.dvi > test-rsTeX.dvi.txt

	ls -l test-TeX.dvi test-rsTeX.dvi
	ls -l test-TeX.dvi.txt test-rsTeX.dvi.txt
	diff -y --suppress-common-lines test-TeX.dvi.txt test-rsTeX.dvi.txt | wc -l
```