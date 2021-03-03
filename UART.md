# UART

#### UART (범용 비동기화 송수신기)

UART는 범용 비동기화 송수신기로 Universal asynchronous receiver/transmitter의 약자이다. 병렬 데이터의 형태를 직렬 방식을 전환하여 데이터를 전송하는 컴퓨터 하드웨어의 일종이다.

UART는 콜솔 입출력 용도로 많이 사용하는 하드웨어다. 이 하드웨어를 제어함으로써 문자를 입출력 할 수 있다. HDMI 같은 USB 포트를 이용해서 화면에 결과를 출력하여 볼 수 있지만 그것은 부팅 이후에 가능한 작업이다. 부팅 이전에 부터 내용을 입출력 하고 싶을 경우에 UART를 사용하여야 한다.

실습에서 사용하는 RealViewPB는 PL011이라는 UART 하드웨어를 가지고 있다.

<br/>


#### UART 공용 인터페이스 구현

인터페이스 구현 코드는 /hal/rvpb/ 경로에 작성된다. 여기서 hal은 인터페이스를 말하고 rvpb는 타겟보드(?)를 말한다. /hal/ 경로에 rvpb외에 다른 보드의 이름 폴더가 생성될 수 있다. 이 명칭은 Makefile의 target 변수의 값이 된다. 그렇기 때문에 보드가 달라져도 Makefile만 수정하면 된다.

- HAL (Hardware Abstraction Layer)<br/>컴퓨터에서 수만 가지의 하드웨어를 별 차이 없이 인식할 수 있도록 해주는 인터페이스이다. (API)