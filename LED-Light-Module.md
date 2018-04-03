## 설명
제어에 따라 빛을 내는 단색의 LED 모듈입니다.

## 프로그래밍
### 생성자
* 기본 <br/>
`LED led = new LED(int num);`

### on()
* 설명 : LED를 켭니다.
* 인자 : 없음 (void)
* 반환 : 없음 (void)

### on()
* 설명 : LED를 끕니다.
* 인자 : 없음 (void)
* 반환 : 없음 (void)

### change()
* 설명 : LED의 상태를 반전합니다.
* 인자 : 없음 (void)
* 반환 : 없음 (void)

### getStatus()
* 설명 : LED의 상태를 반환합니다.
* 인자 : 없음 (void)
* 반환 : True/False (bool)

## 사용 예시
~~~
LED led = new LED(1);  // SweetBoard의 1번 소켓에 LED 모듈을 장착함
void setup() {
  
}
void loop() {
  led.on();  // LED를 켬
  delay(500);  // 500ms 기다림
  led.off();  // LED를 끔
  delay(500);  // 500ms 기다림
}
~~~