## 설명
이 센서 모듈은 MQ2라는 부품명을 가지고 있습니다.<br/>
LPG, 프로판, 메테인, 알코올, 수소 등의 가스 누출이나 연기 등을 감지하는 데에 사용됩니다.

## 프로그래밍

### 이벤트 발생 블럭 (Pebble)
* 설명 : 가스 센서의 퍼센트 값에 변동이 있을 경우 이벤트가 발생합니다.

### 생성자
* 기본 <br/>
`GasSensor gs = new GasSensor(int pin);`

### getValue()
* 설명 : 가스 센서의 아날로그 값을 읽어옵니다.
* 인자 : 없음(void)
* 반환 : 0 ~ 1023 (unsigned int)

### getPercent()
* 설명 : 가스 센서의 아날로그 값을 퍼센트로 읽어옵니다.
* 인자 : 없음(void)
* 반환 : 0 ~ 100 (unsigned int)

## 사용 예시
~~~
void setup(){
  GasSensor gs = new GasSensor(A1); //SweetBoard의 Analog 1번 소켓에 모듈 연결, 객체명은 gs로 설정
  Serial.begin(9600);               //연결된 장치와 시리얼 통신 시작
}
void loop() {
  Serial.println(gs.getValue());    //시리얼 통신으로 가스센서의 값을 읽어 보냄
}
~~~