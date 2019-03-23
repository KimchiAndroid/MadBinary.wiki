# Activity와 Fragment의 사용성에 관하여
## 1. Activity란?
유저가 어플리케이션을 사용할 시에 보게되는 View. 이때 유저는 여러 액티비티의 상호작용을 통해 어플리케이션을 사용 가능하다.

## 2. Fragment란?
액티비티에 종속되는 하나의 객체. onCreate()내에 특정 메소드 사용을 통하여 프로그램 내에서 global한 dataset 혹은 logic을 생성 및 사용 가능하다. 필요에 따라서는 UI의 객체로 혹은 non-UI 객체로 사용 가능하다.

* reference : [프래그먼트 정리](https://tristan91.tistory.com/80)

## 3. non-UI Fragment의 사용의의
[Android non-UI Fragment usage](https://stackoverflow.com/questions/21335796/android-non-ui-fragment-usage)

## 4. Fragment set in MadBinary
* 연산별로 fragment를 하나씩 생성한다. 이때, 디자인 정책이 바뀌는 것에 유연하게 대비하기 위하여, 디자인 정책 객체를 상속받아 생성하도록 한다.
* 숫자키들은 하나의 fragment에 의해 관리된다.
* 상단의 hex / oct / bin / dec는 하나의 fragment에 의해 관리된다. 또한 해당 fragment에는 mode에 대한 flag 값이 포함된다.
* 위에서 언급한 fragment들은 buffer fragment에 결과 값을 저장하며 프로그램을 수행한다.