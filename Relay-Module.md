## 설명
SweetBoard의 작은 전류로 큰 전류를 제어할 수 있는 모듈입니다. <br/>
모듈에 장착된 LED를 통해 켜져 있는지 알 수 있습니다. <br/>

기술적인 사양은 아래와 같습니다.
* Rated through-current : 10A (NO) 5A (NC)
* Maximum switching voltage : 150VAC 24VDC
* Control signal : TTL level
* Rated load : 8A 150VAC (NO) 10A 24VDC (NO), 5A 250VAC (NO/NC) 5A 24VDC (NO/NC)
* Maximum switching power : AC1200VA DC240W (NO) AC625VA DC120W (NC)
* Contact action time : 10ms 

## 프로그래밍

### 이벤트 발생 블록 (Pebble)
* 설명 : 조도 센서의 아날로그 값에 변동이 있을 경우 이벤트가 발생합니다.

### 모듈 객체의 생성
* 기본 : `AmbientLightSensor (객체명);`
* 예시 : `AmbientLightSensor al;`

### 모듈 객체의 연결
* 설명 : 조도 센서 모듈을 해당 소켓에 연결합니다. `void setup()` 내에 작성합니다.
* 인자 : 연결할 아날로그 소켓 번호(int)
* 반환 : 없음(void)
<br/>

* 기본 : `(객체명).attach(아날로그 소켓 번호);`
* 예시 : `al.attach(A1);`

### getValue()
* 설명 : 조도 센서의 아날로그 센서값을 읽어옵니다.
* 인자 : 없음(void)
* 반환 : 0 ~ 1023 (unsigned int)
<br/>

* 기본 : `(객체명).getValue();`
* 예시 : `al.getValue();`

### getPercent()
* 설명 : 조도 센서의 아날로그 센서값을 퍼센트로 읽어옵니다.
* 인자 : 없음(void)
* 반환 : 0 ~ 100 (unsigned int)
<br/>

* 기본 : `(객체명).getPercent();`
* 예시 : `al.getPercent();`


## 사용 예시
~~~
AmbientLightSensor al;            //al이라는 이름의 조도 센서 모듈 객체를 생성함
int data;                         //임시 저장을 위한 변수를 생성함

void setup() {
  gs.attach(A1);                  //SweetBoard의 Analog 1번 소켓에 객체 연결
  Serial.begin(9600);             //연결된 장치와 시리얼 통신 시작
}

void loop() {
  data = al.getValue();           //조도 센서의 값을 읽어 data 변수에 저장함
  Serial.println(data);           //data 변수에 저장된 값을 시리얼 통신으로 보냄
}
~~~