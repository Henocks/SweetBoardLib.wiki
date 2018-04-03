# Push Button

## 설명
누를 때만 작동하는 버튼입니다.

## 프로그래밍
### 생성자
* 기본 <br/>
`Button btn = new Button(int num);`
* LED 추가 시 <br/>
`Button btn = new Button(int num, int led);`

### getStatus()
* 설명 : 버튼의 상태를 읽습니다.
* 인자 : 없음(void)
* 반환 : True/False (bool)

### getLEDStatus()
* 설명 : 버튼의 상태를 읽어 내장 LED에 표시합니다.
* 인자 : 없음(void)
* 반환 : True/False (bool)