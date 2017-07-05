> [Home](https://github.com/vitcon-iot/VitconIOT/wiki) > VitconIOTItem

본 모듈은 Vitcon IOT 서버와의 통신에 사용되는 IOT 아이템을 정의한 것으로 1개의 추상 클래스와 여기에서 상속되는 4개의 파생 클래스로 구성되어 있다.

## Class
* IOTItem : 기본 추상 클래스
* IOTItemBin : binary 데이터를 취급
* IOTItemInt : int32_t형 데이터를 취급
* IOTItemFlo : float형 데이터를 취급
* IOTItemStr : 문자열 데이터를 취급
* IOTItemPsh : Push 알림 호출 시 사용

각 파생 클래스들은 생성 시 호출하는 생성자에 따라 데이터의 전송 방향이 달라진다. 

## Public Member Function
### Common
추상 클래스에서 제공하는 가상 함수이다.
* virtual const uint8_t* GetData() : 서버로부터 얻은 값을 return 한다.
* virtual void SetData(const uint8_t*) : 서버로 전송할 값을 설정한다.
* virtual void Written() : 서버에서 값이 쓰여졌을 떄 실행되는 함수.

### Specific
파생 클래스마다 각자 존재하는 멤버 함수이다.
* [type] Get() : 서버로부터 얻은 값을 return 한다. 클래스 마다 return 타입이 다름.
* void Set([type]) : 서버로 전송할 값을 설정한다. 클래스 마다 인자의 타입이 다름.

## Usage

각 파생 클래스들은 인자가 없는 형태, 함수를 인자로 받는 두 가지 형태의 생성자를 가지며 호출하는 생성자에 따라 데이터의 전송 방향이 달라진다.

<pre>
class IOTItemBin: public IOTItem
{
    public:
        IOTItemBin();
        IOTItemBin(void (* func)(bool));
        .
        .
        .</pre>

서버에 데이터를 전송하도록 설정하려면

<pre>IOTItemBin item; // Like this, transfer 'item' data to server</pre>

서버로 전송할 데이터를 설정하기 위해서는 `Set()` 함수를 사용한다.

<pre>
void loop()
{
    .
    .
    item.Set([data]);
    .
    .
</pre>

아이템을 서버에서 데이터를 가져오는 용도로 설정하려면
    
<pre>IOTItemBin item(callback_function); // This way, request 'item' data from the server</pre>

데이터를 가져오면 인자로 넘겼던 callback 함수가 호출되어 해당 함수에서 데이터 처리가 가능하다.

<pre>
void callback_function(bool val)
{
    .
    .
    blah blah
    .
    .
}
</pre>

다른 멤버 함수들은 VitconBrokerComm 모듈에서 사용하기 위한 것이며 사용자가 `Set()` 이외의 멤버 함수를 호출할 일은 없다고 봐도 무방하다.
