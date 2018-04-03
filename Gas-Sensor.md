# Gas Sensor

## 설명
이 센서 모듈은 MQ2라는 부품명을 가지고 있습니다.<br/>
LPG, 프로판, 메테인, 알코올, 수소 등의 가스 누출이나 연기 등을 감지하는 데에 사용됩니다.

## 프로그래밍
### 생성자
* 기본 : gasSensor gs = new gasSensor();
### getValue()
* 설명 : 가스 센서의 아날로그 값을 읽어옵니다.
* 인자 : 없음(void)
* 반환 : 0 ~ 1023 (unsigned int)
### getPercent()
* 설명 : 가스 센서의 아날로그 값을 퍼센트로 읽어옵니다.
* 인자 : 없음(void)
* 반환 : 0 ~ 100 (unsigned int)

## 사용 예시
`void setup(){
ddd`