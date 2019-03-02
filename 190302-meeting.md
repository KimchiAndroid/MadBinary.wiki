# 3월 2일 회의록

## 1. converter 버튼 레이아웃

* 5 X 5 크기

  | Empty | Empty |  Empty   | Empty |    Empty     |
  | :---: | :---: | :------: | :---: | :----------: |
  |   E   |   F   |    7     |   8   |      9       |
  |   C   |   D   |    4     |   5   |      6       |
  |   A   |   B   |    1     |   2   |      3       |
  | Empty | Empty | 보수처리 |   0   | 한칸씩지우기 |

* 오른손잡이 / 빈도수 기준 정렬한 결과

## 2. edit text를 어떻게 활성화 시킬지

* TODO

  * 방법을 찾아보기로 하자

* Reference

  * [Android: Force Hide System Keyboard While Retaining EditText’s Focus](https://medium.com/@martinsuchen3557/android-force-hide-system-keyboard-while-retaining-edittexts-focus-9d3fd8dbed32)


## 3. portrait / landscape의 레이아웃 

* 일단 portrait만 진행
  * 차후에 landscape 지원할 수도 있음
* 4-1
  * 유저가 입력했던 숫자는 위에서부터 binary - octa - dec - hex으로 보여짐
  * 또한 이 숫자는 어떤 모드를 선택했느냐에 종속되지 않고 binary - octa - dec - hex 모두를 보여줌



## 4. 숫자 버퍼 선언부

```java
class buf{
    buf(mode_flag, user_input){
    	// in here, convert user_input except mode_flag
        mode_flag = mode_flag;
        bin_user_input = my_mode_to_bin(user_input);
        octa_user_input = my_mode_to_octa(user_input);
        dec_user_input = my_mode_to_dec(user_input);
        hex_user_input = my_mode_to_hex(user_input);
    }
}
```

## 5. 버튼 레이아웃 밑에 남는 공간에 대한 아이디어
  * 기존 LinearLayout 대신 RelativeLayout 으로 해보는 방법이 있다.
  * [android:layout_alignParentBottom="true"](https://www.concretepage.com/android/android-scrollview-with-fixed-header-and-footer-layout-example)