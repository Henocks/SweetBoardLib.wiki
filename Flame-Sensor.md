## 설명
이 센서 모듈은 760 nm ~ 1100 nm의 빛에서 화재나 다른 파장을 감지하는데 사용할 수 있습니다.<br/>
화염 센서의 작동 온도는 섭씨 -25도에서 85도이며 화염의 진행 과정에서 화염으로부터의<br/>
탐지 거리는 손상을 피하기 위해 너무 가깝지 않아야합니다.

## 프로그래밍

### 이벤트 발생 블럭 (Pebble)
* 설명 : 화염 센서의 감지 상황에 변동이 있을 경우 이벤트가 발생합니다.

### 생성자
* 기본 <br/>
`FireSensor fr = new FireSensor(int pin);`

### getValue()
* 설명 : 화염 센서의 아날로그 값을 읽어옵니다.
* 인자 : 없음(void)
* 반환 : 0 ~ 1023 (unsigned int)

### isFire(int value)
* 설명 : 전달한 값을 기준으로 화염 감지 여부를 확인합니다.
* 인자 : 화염 판단 기준값(int)
* 반환: 0, 1 (boolean)

## 사용 예시
~~~
void setup(){
   FireSensor fr = new FireSensor(A1);  //SweetBoard의 Analog 1번 소켓에 모듈 연결
   Serial.begin(9600);     //PC와 시리얼 통신 시작
}
void loop(){
   Serial.println(fr.getValue());   //시리얼 통신으로 가스센서의 값을 읽어 보냄
}
~~~