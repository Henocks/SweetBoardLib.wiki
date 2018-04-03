## 설명
이 센서 모듈은 LM35라는 부품명을 가지고 있습니다.<br/>
온도 측정에 사용되며 0도부터 150도까지 측정할 수 있습니다.

## 프로그래밍

### 이벤트 발생 블록 (Pebble)
* 설명 : 온도 센서의 온도 값에 변동이 있을 경우 이벤트가 발생합니다.

### 생성자
* 기본 <br/>
`TempSensor::TempSensor(int pin);`

### getTemp()
* 설명 : 온도 센서의 온도 값을 읽어옵니다.
* 인자 : 없음(void)
* 반환 : 0.0 ~ 150.0 (float)

### getValue()
* 설명 : 온도 센서의 아날로그 값을 읽어옵니다.
* 인자 : 없음(void)
* 반환 : 0 ~ 1023 (unsigned int)

## 사용 예시
~~~
void setup()
{
    Serial.begin(9600); // 보율을 9600으로 설정합니다.
}

void loop()
{ 
    uint16_t val;
    double dat;

    val=analogRead(A0); // 온도 센서를 아날로그 0번 핀에 연결합니다.
    dat = (double) val * (5/10.24); 

    Serial.print("Temp:"); // 시리얼 모니터에 출력합니다.
    Serial.print(dat);
    Serial.println("C");

    delay(500);
}
~~~