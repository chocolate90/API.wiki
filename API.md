### API

* API는 프로그램 개발에 자주 사용되는 클래스 및 인터페이스의 모음을 말한다.
* 자바 표준 API 문서 주소: https://docs.oracle.com/javase/8/docs/api

#### java.lang 패키지

* 자바 프로그램의 기본적인 클래스들을 담고 있는 패키지
* java.lang 패키지에 있는 클래스와 인터페이스는 import 구문 없이 사용할 수 있다.

#### java.lang 패키지의 주요 클래스

1. Object: 자바 클래스의 최상위 클래스
2. System: 표준 입력장치(키보드)로부터 데이터를 입력받거나 표준 출력장치(모니터)로 출력하기 위해 사용
3. Class: 클래스를 메모리에 로딩할 때 사용
4. String: 문자열을 저장하고 문자열의 여러가지 정보를 얻을 때 사용
5. StringBuffur, StringBuilder: 문자열을 저장하고 내부 문자열을 조작할 때 사용
6. Math: 수학 함수를 이용할 때 사용
7. Wrapper: 기본 데이터 타입의 객체를 만들 때 사용

#### Object 클래스

* 다른 클래스를 상속하지 않으면 묵시적으로 Object 클래스를 상속받는다.   
따라서 모든 자바의 클래스는 Object 클래스의 자식이거나 자손클래스다.
* 모든 클래스가 Object를 상속하기 때문에 Object 메서드는 모든 클래스에서 사용이 가능하다.

```
API 예제 Object or api.lang.obj 패키지 참조
```

#### System 클래스

* System 클래스를 이용하면 운영체제의 일부 기능을 이용할 수 있다.
* 프로그램 종료, 키보드로 입력, 모니터로 출력, 메모리 정리, 현재 시간 읽기 등이 가능하다.
* System 클래스의 모든 멤버는 static으로 구성되어 있어 클래스 이름으로 바로 접근이 가능하다.

#### System 클래스의 주요 메서드

1. exit(): 현재 실행하고 있는 프로세스를 강제 종료시킨다.   
정상 종료일 경우 매개값으로 0을주고, 비정상 종료인 경우 0 이외의 다른 값을 준다.
2. currentTimeMillis(): 컴퓨터의 시계로부터 현재 시간을 읽어서 long값을 리턴한다.   
주로 프로그램의 실행 소요 시간 측정으로 성능을 테스트할 때 사용한다.
3. getProperty(): JVM이 시작할 때 자동 설정되는 시스템의 속성값을 구한다.
4. gc(): garbage collector를 실행시킨다.

```
API 예제 System or api.lang.sys 패키지 참조
```

#### String 클래스 - 문자열

* String은 생성자를 사용해서 객체를 만들 필요 없이 기초 데이터를 사용할 때처럼   
바로 초기화 해서 사용할 수 있다.

#### String 클래스의 주요 메서드

1. charAt(): 특정 인덱스의 글자를 리턴
2. indexOf(): 특정 문자열의 시작 인덱스 값을 반환한다.
3. length(): 문자열의 길이를 알려준다.
4. replace(): 특정 문자열을 변경한다.
5. substring(): 인덱스를 기준으로 그 앞의 문자열을 잘라준다.
6. toUpperCase(): 문자열을 대문자로 치환한다.
7. toLowerCase(): 문자열을 소문자로 치환한다.
8. trim(): 문자열의 앞, 뒤 공백을 제거한다.
9. equals(): 문자열의 값을 비교한다.
10. valueOf(): 기본 데이터 타입의 값들을 문자열로 변환한다.
11. split(): 특정 문자열 기준으로 잘라서 베열에 리턴

```
package api.lang.str;

import java.util.Arrays;

public class StrMain {

	public static void main(String[] args) {
		
		/*
		
		char[] arr = {'안', '녕', '하', '세', '요', '~'};
		
		String str1 = new String(arr);
		
		String str2 = new String("안녕하세요~");
		
		System.out.println(str1);
		System.out.println(str2);
		*/
		
		// length - 문자열 길이
		String str = "안녕하세요";
		System.out.println(str.length()); // 5
		
		// charAt - 문자열을 인덱스 번호 1글자 자르기
		
		char c = str.charAt(2);
		
		System.out.println(c); // 하
		
		// indexof - 문자열을 찾아서 위치 인덱스 반환
		int i1 = str.indexOf("안녕");
		System.out.println("'안' 이 있는 위치: " + i1 ); // 0
		
		int i2 = str.lastIndexOf("안녕");
		System.out.println("'안' 이 있는 위치: " + i2 ); // 0
		
		// replace - 특정 문자 변경(중요)
		String str1 = "자바는 재밌습니까? 자바는 커피집 이름인데 말이죸ㅋ";
		
		String result = str1.replace("자바", "java"); 
		System.out.println(result); // java는 재밌습니까? java는~~
		System.out.println(str1); // 바뀌지 않음
		
		// replace를 이용한 공백 제거
		
		str1 = str1.replace(" ", "");
		System.out.println(str1); // 자바는재밌습니까?자바는커피집이름인데말이죸ㅋ
		
		// substring - 문자열 자르기(중요)
		
		String str3 = "123123-4567890";
		
		String result3 = str3.substring(7); // 매개값을 1개 주면 앞 문자열을 절삭
		System.out.println(result3); // 4567890
	
	        // 매개값을 2개 주면 첫번째매개값 이상~ 두번째 매개값 미만 추출 
		String result4 = str3.substring(7, str3.length()); 
     
		System.out.println(result4); // 4567890

		// toUpperCase, toLowerCase
		
		String str4 = "hello world";
		
		String result5 = str4.toUpperCase();
		System.out.println(result5); // HELLO WORLD
		
		// trim - 문자열 앞 뒤의 공백만 제거
		
		String str5 = "     홍길 동  ";
		String result6 = str5.trim();
		System.out.println(str5);
		System.out.println(result6); // 홍길 동
		
		
		// valueOf - 숫자를 -> 문자로 변경
		int a = 1;
		int b = 2;
		System.out.println(a + "");
		
		System.out.println(String.valueOf(a) + String.valueOf(b)); // 12
		
		// split - 문자열 자르기(특정 문자 기준) (중요)
		
		String str6 = "010-1234-5678";
		String[] arr = str6.split("-");
		System.out.println(Arrays.toString(arr)); // [010, 1234, 5678]
		
		 String[] arr2 = str6.split("-", 2); // 잘린 배열의 최대크기 2
		 System.out.println(Arrays.toString(arr2));  // [010, 1234-5678]
		
		// contains - 특정 문자가 포함되어 있다면 true
		 
		 String str7 = "우리집 강아지 이름은? 없습니다.";
		 if(str7.contains("강아지")) { // true
			 System.out.println("강아지가 포함되어 있습니다.");
		 }
		 
		
		
	}
}

```