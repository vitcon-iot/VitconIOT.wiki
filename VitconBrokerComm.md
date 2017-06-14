> Home > VitconBrokerComm
본 모듈은 Vitcon IOT 서버와의 통신을 담당한다.

## Class
* BrokerComm

## Public Memeber Function
* void SetTimeout(uint32_t ms) : 통신 Timeout을 설정한다. 단위 ms. Timeout 발생시 서버와의 연결을 끊고 재연결을 시도한다.
* void SetInterval(uint32_t ms) : 통신 성공 후 다음 통신까지의 대기 시간을 설정한다. 단위 ms.
* void Run() : 프로세스 진행.

## Usage