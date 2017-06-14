> [Home](https://github.com/vitcon-iot/VitconIOT/wiki) > VitconBrokerComm

본 모듈은 Vitcon IOT 서버와의 통신을 담당한다.

## Class
* BrokerComm

## Public Memeber Function
* void SetTimeout(uint32_t ms) : 통신 Timeout을 설정한다. 단위 ms. Timeout 발생시 서버와의 연결을 끊고 재연결을 시도한다.
* void SetInterval(uint32_t ms) : 통신 성공 후 다음 통신까지의 대기 시간을 설정한다. 단위 ms.
* void Run() : 프로세스 진행.

## Usage
BrokerComm 클래스는 생성자에서 [IOTItem](https://github.com/vitcon-iot/VitconIOT/wiki/VitconIOTItem) 배열과 개수, 서버에서 할당받은 device id와 serial port 1개를 인자로 요구한다.
<pre>
class BrokerComm
{
    public:
        .
        .
        BrokerComm(Stream *stream, const char *device_id, IOTItem **items, uint8_t item_count);  
        .
        .
</pre>

따라서 선언 시 적어도 아래와 같은 코드가 필요하다.

<pre>
IOTItem *items[ITEM_COUNT] = { &item1. &item2, ... }; // your items
const char device_id[] = "12345678901234567890123456789012"; // your device id
BrokerComm comm(&Serial, device_id, items, ITEM_COUNT);
</pre>

통신에 사용하는 serial port는 생성자에서 begin을 자동으로 하지 않기 때문에 setup에서 수동으로 해야 한다. 사용 baudrate는 250000이다.

<pre>
void setup()
{
     Serial.begin(250000);
     .
     .
     .
</pre>

Timeout과 interval 시간을 설정한다. 따로 설정하지 않을 시 default 값은 1000ms 이다.

<pre>
void setup()
{
     .
     .
     comm.SetTimeout(2000);
     comm.SetInterval(200);
     .
     .
</pre>

loop 함수에서 `Run()`을 실행하면 자동으로 서버와의 통신이 진행된다.

<pre>
void loop()
{
    .
    .
    comm.Run();
    .
    .

</pre>

## Restrictions
해당 모듈을 사용할 때는 Arduino의 지연 함수인 `delay()`를 호출하면 문제가 발생할 수 있다. 시간 지연이 필요하다면 `millis()`등의 시간 함수를 응용해서 사용하여야 한다.
### Delay Example
[BlinkWithoutDelay](https://www.arduino.cc/en/Tutorial/BlinkWithoutDelay)
