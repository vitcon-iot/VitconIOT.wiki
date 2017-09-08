VitconIOT는 Arduino 장치와 Vitcon IoT 서비스를 연결하기 위한 라이브러리이다.

VitconIOT의 모든 class는 vitcon 네임스페이스에 속한다. 이는 VitconIOT뿐 아니라 Vitcon에서 제작한 대부분의 라이브러리에도 동일하다.

이 라이브러리가 작동하기 위해서는 [VitconCommon](https://github.com/vitcon-iot/VitconCommon) 라이브러리가 필요하다.

## Compatiblity
오직 AVR MCU를 사용하는 Arduino 기기에서만 정상적인 작동을 보장한다. 다른 기기 혹은 다른 MCU를 사용하는 Arduino 기기에서의 작동은 보장할 수 없다.

## Installing
[VitconCommon](https://github.com/vitcon-iot/VitconCommon) 라이브러리와 [VitconIOT](https://github.com/vitcon-iot/VitconIOT/archive/master.zip) 라이브러리 압축 파일을 다운받아 Arduino library 폴더에 압축을 해제하는 것으로 라이브러리 설치가 완료된다.

일반적인 Arudino library 폴더 위치는

    C:\Users\(사용자 계정명)\Documents\Arduino\libraries\

git 커맨드 명령어를 사용하고자 한다면

    git clone https://github.com/vitcon-iot/VitconIOT.git

로 VitconIOT 저장소 전체를 불러올 수 있다.

만일 Arduino sketch가 실행되어 있는 상태에서 라이브러리를 설치하였다면 Arduino sketch를 재시작하거나 Library Manager를 한번 실행 하여야 정상적으로 사용할 수 있다.

## Modules
VitconIOT는 두 가지의 모듈로 구성된다.
* [VitconBrokerComm](https://github.com/vitcon-iot/VitconIOT/wiki/VitconBrokerComm)
* [VitconIOTItem](https://github.com/vitcon-iot/VitconIOT/wiki/VitconIOTItem)

VitconIOTItem 모듈은 Vitcon IoT 서버와에 통신에 사용되는 IoT 아이템의 정의이며 VitconBrokerComm 모듈은 IoT 서버와의 통신을 담당하는 모듈이다.

## How to use
Arduino sketch에서 Vitcon IoT 서버와의 통신을 진행하기 위해서는 먼저 VitconBrokerComm 헤더를 include하고 vitcon namespace를 사용하도록 선언한다.

    #include <VitconBrokerComm.h>
    using namespace vitcon;

다음은 define으로 아이템 개수를 선언한다.

    #define ITEM_COUNT 2

혹은 const도 괜찮다.

    const int ITEM_COUNT = 2;

아이템 개수 지정이 끝났다면 실제 아이템들을 선언한다. 아이템은 binary, integer, float, String의 4가지 형태를 지정할 수 있으며 각각

* IOTItemBin
* IOTItemInt
* IOTItemFlo
* IOTItemStr

의 형태를 가진다. 또한 각 형태는 생성자에 따라 데이터의 전송 방향이 Device->Server, Server->Device 로 나뉜다.

가령 binary 데이터를 서버로 전송하는 아이템을 선언하겠다면 아래와 같이 입력하면 된다.

    IOTItemBin item1;

서버에서 데이터를 가져오는 아이템을 생성하고 싶은 경우에는 인자로 callback함수를 하나 입력한다. 만일 서버로부터 binary 형태의 데이터를 받아 디지털 포트를 제어하고 싶다면 아래와 같은 형태로 입력하면 된다.

    void callback_function(bool);

    IOTItemBin item2(callback_function);

    .
    .
    .

    void callback_function(bool val) { digitalWrite(2, val); }

또는 함수원형 선언 없이 바로 정의할 수도 있다. 이 경우에는 callback함수의 정의가 항상 아이템보다 상단에 위치해야 한다.

    void callback_function(bool val) { digitalWrite(2, val); }
    IOTItemBin item2(callback_function);

모든 아이템의 선언이 끝났다면 아이템들의 집합이 될 배열을 선언해서 아이템들을 하나의 배열로 관리한다. 배열에 넣은 아이템들은 넣은 순서대로 0번부터 시작하는 item index를 갖게 된다.

    IOTItem *items[ITEM_COUNT] = { &item1, &item2 };

Vitcon IOT Server에 접속하여 계정을 만들고 Device ID를 할당받는다.

    (Will be added later)

할당받은 Device ID와 위에서 생성한 아이템으로 BrokerComm 클래스를 선언한다. BrokerComm은 위 정보 외에도 1개의 Serial port를 필요로 하며 입력한 정보를 바탕으로 IoT서버와 통신을 진행하게 된다. 해당 Serial port에는 Vitcon의 WIFI-LINK처럼 시리얼 데이터를 Vitcon server의 TCP로 전송 가능한 기기가 연결되어 있어야 한다.

    const char device_id[] = "12345678901234567890123456789012"; // Chanage device id to yours
    BrokerComm comm(&Serial, device_id, items, ITEM_COUNT);

setup함수에서 Broker에서 사용하는 Serial port를 baudrate 250000으로 open한다.

    void setup()
    {
         Serial.begin(250000);
    }

loop 함수에서 Device->Server 아이템에 어떤 데이터를 실어 보낼 것인지 정할 수 있다.

    void loop()
    {
        item1.Set(digitalRead(2));
    }

프로세스가 지속적으로 실행되도록 하기 위해 loop함수에 `comm.Run();` 를 추가한다

    void loop()
    {
        item1.Set(digitalRead(2));
        comm.Run();
    }

종합적으로 서버와의 통신에 필요한 최소한의 코드는 아래와 비슷한 형태가 될 것이다.

    #include <VitconBrokerComm.h>
    using namespace vitcon;
    
    #define ITEM_COUNT 2
     
    void callback_function(bool val) { digitalWrite(2, val); }
    IOTItemBin item1;
    IOTItemBin item2(callback_function);
    
    IOTItem *items[ITEM_COUNT] = { &item1, &item2 };
     
    const char device_id[] = "12345678901234567890123456789012"; // Chanage device id to yours
    BrokerComm comm(&Serial, device_id, items, ITEM_COUNT);
     
    void setup()
    {
         Serial.begin(250000);
    }
    
    void loop()
    {
        item1.Set(digitalRead(2));
        comm.Run();
    }

## Examples
이 항목에서는 VitconIOT 라이브러리에 포함된 예제에 대해 알아볼 수 있다.
* [RemotePWM](https://github.com/vitcon-iot/VitconIOT/blob/master/examples/RemotePWM/RemotePWM.ino)
* [SimpleSwitch](https://github.com/vitcon-iot/VitconIOT/blob/master/examples/SimpleSwitch/SimpleSwitch.ino)
* [Temperature](https://github.com/vitcon-iot/VitconIOT/blob/master/examples/Temperature/Temperature.ino)