## 설명
이 센서는 움직이는 사람이나 동물에게서 적외선 신호를 탐지합니다. <br/>
인체의 움직임을 감지 할 필요가 있는 다양한 경우에 사용할 수 있습니다. <br/>
감지 거리는 7m 이며 감지 할 수 있는 각도는 100도입니다.

## 프로그래밍

### 이벤트 발생 블록 (Pebble)
* 설명 : 인체 감지 센서의 논리값에 변동이 있을 경우 이벤트가 발생합니다.

### 모듈 객체의 생성
* 기본 : `GasSensor (객체명);`
* 예시 : `GasSensor gs;`

### 모듈 객체의 연결
* 설명 : 가스 센서 모듈을 해당 소켓에 연결합니다. `void setup()` 내에 작성합니다.
* 인자 : 연결할 아날로그 소켓 번호(int)
* 반환 : 없음(void)
<br/>

* 기본 : `(객체명).attach(아날로그 소켓 번호);`
* 예시 : `gs.attach(A1);`

### getValue()
* 설명 : 가스 센서의 아날로그 센서값을 읽어옵니다.
* 인자 : 없음(void)
* 반환 : 0 ~ 1023 (unsigned int)
<br/>

* 기본 : `(객체명).getValue();`
* 예시 : `gs.getValue();`

### getPercent()
* 설명 : 가스 센서의 아날로그 센서값을 퍼센트로 읽어옵니다.
* 인자 : 없음(void)
* 반환 : 0 ~ 100 (unsigned int)
<br/>

* 기본 : `(객체명).getPercent();`
* 예시 : `gs.getPercent();`


## 사용 예시
~~~
GasSensor gs;                     //gs라는 이름의 가스 센서 모듈 객체를 생성함
int data;                         //임시 저장을 위한 변수를 생성함

void setup() {
  gs.attach(A1);                   //SweetBoard의 Analog 1번 소켓에 객체 연결
  Serial.begin(9600);             //연결된 장치와 시리얼 통신 시작
}

void loop() {
  data = gs.getValue();           //가스 센서의 값을 읽어 data 변수에 저장함
  Serial.println(data);           //data 변수에 저장된 값을 시리얼 통신으로 보냄
}
~~~