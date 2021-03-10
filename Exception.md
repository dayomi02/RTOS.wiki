익셉션도 어떻게 발생하는지 따라서 여러 가지 종류로 나눌 수 있다. 메모리 어보트, 인터럽트, SW 인터럽트로 나눌 수 있다. 메모리 어보트는 어보트가 발생했을 때 자동으로 발생하는 익셉션이고 인터럽트는 사용자의 행동이나 갑작스런 외부 요인에 의해서 발생하는 익셉션이다. 아래에서 자세하게 정리해보자.

#### SW 인터럽트

- SVC/HVC

#### 인터럽트

- IRQ
- FIQ

#### 메모리 어보트

- Undefined Instruction

- Prefetch Abort

- Data Abort

  
<br>
Armv8 아키텍쳐에서 익셉션을 분류하는 체계는 다음과 같다.

####  Synchronous

- Synchronous
  - SVC 명령어 실행 (시스템 콜)
  - Data Abort
  - Instruction Abort
  - Misaligned Stack Pointer 접근

- Aynchronous
  - IRQ Interrupt : 외부 인터럽트
  - FIQ Interrupt : 외부 인터럽트
  - Serror : 외부 메모리 데이터 어보트