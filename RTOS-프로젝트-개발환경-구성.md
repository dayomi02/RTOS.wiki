## RTOS 프로젝트 개발환경 구성

#### 크로스 컴파일러 (cross-compiler)

ARM이라는 임베디드 시스템 위에서 동작하는 RTOS를 개발하기 위해서는 ARM용 컴파일러가 필요하다. 윈도우에서 사용하는 컴파일러는 x86이기 때문에 ARM 컴파일을 할 수 있도록 하기 위해서 크로스 컴파일러를 사용해야 한다.

```bash
sudo apt-get install gcc-arm-none-eabi

arm-none-eabi-gcc
```

   
<br>

#### 디버거 (debugger)

디버거를 사용해서 현재 실행되고 있는 코드의 위치, 레지스터 정보 등을 확인할 수 있다. 이 프로젝트에서는 gdb라고 하는 디버거를 사용한다.

```bash
sudo apt-get install gdb-multiarch

gdb-multiarch
```

   
<br>

#### QEMU

QEMU는 다양한 아키텍쳐(ARM, x86)의 보드를 가상으로 사용할 수 있는 에뮬레이터이다. 직접 보드 위에서 개발해볼 수 있지만 한계가 있기 때문에 프로젝트에서 쉽고 빠르게 개발할 수 있도록 QEMU 에뮬레이터를 사용한다.

```bash
sudo apt-get install qemu-system-arm

qemu-system-arm --version
```

