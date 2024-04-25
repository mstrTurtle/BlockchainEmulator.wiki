```makefile
ifeq ($(OS),Windows_NT)
    DLLEXT := .dll
else
    DLLEXT := .so
endif

DLL := libfoo$(DLLEXT)

build:
	go build  -gcflags=all="-N -l"

lib : $(DLL)

---

.PHONY: clean run test

all: build

build: build/BlockchainEmulator
	go build -gcflags=all="-N -l" -o build/BlockchainEmulator params_converter.go

test:
	go test

run:
	./build/clean.ps1
	./build/run.bat

clean:
	rm -rf build/BlockchainEmulator
	./build/clean.ps1
```