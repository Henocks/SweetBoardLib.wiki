## 설명
누를 때만 작동하는 버튼입니다.

## 프로그래밍
### 이벤트 발생 블록 (Pebble)
* 설명 : 버튼의 디지털 상태가 변경될 때 이벤트가 발생합니다.

### 생성자
* 기본 <br/>
`Button btn = new Button(int num);`
* 내장 LED 연동 시 <br/>
`Button btn = new Button(int num, int led);`

### getStatus()
* 설명 : 버튼의 상태를 읽습니다.
* 인자 : 없음(void)
* 반환 : True/False (bool)

### getLEDStatus()
* 설명 : 버튼의 상태를 읽어 내장 LED에 표시합니다.
* 인자 : 없음(void)
* 반환 : True/False (bool)

## 사용 예시
~~~
Button btn = new Button(3);         // SweetBoard의 3번 소켓에 모듈 연결, 객체명 btn
void setup() {
  Serial.begin(9600);               // 연결된 장치와 시리얼 통신 시작
}
void loop() {
  bool buttonStatus;                // 버튼의 상태를 저장하기 위한 변수
  Serial.println(btn.getStatus());  // 버튼의 상태를 읽어 연결된 장치에 전송
}
~~~