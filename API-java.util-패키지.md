### API java.util 패키지

#### java.util 패키지

* java.util 패키지는 자바 프로그램 개발에 보조역할을 하는 클래스들을 담고 있다.   
주로 컬렉션 관련 클래스들을 담고 있다.

#### java.util 패키지의 주요 클래스

1. Arrays: 배열을 조작할 때 사용한다.
2. Date: 날짜와 시간 정보를 저장하는 클래스
3. Calendar: 운영체제의 날짜와 시간을 얻을 때 사용한다.
4. Random: 난수를 얻을 때 사용한다.

#### Arrays 클래스

* Arrays 클래스는 배열의 복사, 항목 정렬, 항목 검색과 같은 기능을 가지고 있다.
* 모든 메서드는 정적 메서드이다. (static) 

#### Arrays 클래스의 주요 메서드

1. binarySearch(배열, 찾는 값): 전체 배열 항목에서 찾는 값이 있는 경우 인덱스를 리턴.
2. copyOf(원본 배열, 복사할 길이): 원본 배열의 0번 인덱스부터 복사할 인덱스까지 복사한 뒤 리턴
3. copyOfRange(원본 배열, 시작 인덱스, 끝 인덱스): 시작과 끝 인덱스까지 복사한 배열 리턴 (시작~끝 미만)
4. sort(배열): 배열의 전체 항목을 오름차순으로 정렬
5. toString(배열): 배열의 값들을 문자열 형식으로 리턴

```
package api.util.array;

import java.util.Arrays;

public class ArrayEx {

	public static void main(String[] args) {
		
		int[] arr = {4 ,3 ,6 ,3 ,1 ,7};
		
		// sort
		
		Arrays.sort(arr); // [1, 3, 3, 4, 6, 7]
		
		// toString
		
		System.out.println(Arrays.toString(arr));
		
		// binarySearch - 값의 유무 확인 (선행조건: 정렬)
		
		int a = Arrays.binarySearch( arr , 7);
		System.out.println("7이 있는 인덱스 위치" + a); // 없는 값이면 음수값을 반환 //5
		
		// copyOf, copyOfRange
		
		int[] arr1 = Arrays.copyOf( arr , arr.length); 
		
		System.out.println(Arrays.toString(arr1)); // [1, 3, 3, 4, 6, 7]
		
		int[] arr2 = Arrays.copyOfRange( arr , 3, 5); // 3~5미만 인덱스 까지만
		System.out.println(Arrays.toString(arr2)); // [4, 6]
		
		// equals - 배열의 내부요소가 동일한지 확인
		
		if(Arrays.equals(arr, arr1)) { // true
			System.out.println("내부 값이 동일함"); 
		}
	}
}

```

#### Date 클래스

* date 클래스는 날짜를 표현하는 클래스이다.
* 객체 간에 날짜 정보를 주고 받을 때 사용한다.
* date 객체를 기본 생성자로 생성하면 컴퓨터의 혀재 날짜를 읽어 객체로 만든다.
* date 클래스의 toString() 메서드는 영문으로 된 날짜를 문자열로 리턴하는데   
만약 특정 문자열 포맷으로 얻고 싶다면 SimpleDateFormat 클래스를 이용한다.

#### SimpleDateFormat

* SimpleDateFormat 클래스는 날짜를 원하는 형식으로 표현하기 위한 클래스이다.   
java.text 패키지에 구성되어 있는 API다.
* 패턴을 사용하여 생성자의 매개값으로 표현형식을 지정하여 객체를 생성한 후   
format() 메서드를 호출하여 패턴이 적용된 문자열을 얻을 수 있다.

```
package api.util.date;

import java.text.SimpleDateFormat;
import java.util.Date;

public class DateEx {

	public static void main(String[] args) {
		
		// 날짜 클래스
		Date date = new Date(); // import 유틸 패키지
		
		// 날짜 포멧클래스
		/*
		 * MM - 월
		 * mm - 분
		 * 
		 * HH - 24시 형식으로
		 * hh - 12시 형식으로
		 */
		
		SimpleDateFormat sim = new SimpleDateFormat("yyyy년 MM월 dd일 hh시  mm분 ss초");
		String result = sim.format(date);
		
		System.out.println(result);
		
		sim = new SimpleDateFormat("yyyyMMdd");
		
		String result1 = sim.format(date);
		
		System.out.println(result1);
		
	}
}

```
#### Random 클래스

* random 클래스는 난수를 얻어내기 위한 다양한 메서드를 제공하며   
Math클래스의 random보다 다양한 난수값을 얻을 수 있게 해준다.

* Random 클래스의 주요 메서드

1. nextBoolen(): boolean 타입의 난수를 리턴(true or false)
2. nextDouble(): double 타입의 난수를 리턴 (0.0 <= ~ < 1.0)
3. nextInt(): int 타입의 난수를 리턴 (int 범위)
4. nextInt(int n): int 타입의 난수를 리턴(0 <= ~ < n)

```
package api.util.random;

import java.util.Random;

public class RandomEx {

	public static void main(String[] args) {
		
		Random ran = new Random();
		
		double r1 = ran.nextDouble();
		
		System.out.println(r1); // 0~1미만의 랜덤수
		
		int r2 = ran.nextInt();
		
		System.out.println(r2); // 정수범위 랜덤
		
		int r3 = ran.nextInt(10); // 0~10미만
		
		System.out.println(r3);
		
		int r4 = ran.nextInt(10) + 1;
		
		System.out.println(r4); // 1~10
		
		
	}
}

```

#### Token 클래스

```
package api.util.token;

import java.util.StringTokenizer;

public class TokenEx {

	public static void main(String[] args) {

		String str = "오늘 날씨는 맑고, 매우 추워용";
		String str1 = "2021/03/17";

		StringTokenizer token = new StringTokenizer(str); // 공백을 기준으로 자름

		System.out.println("잘린 토큰의 개수: " + token.countTokens());

//		System.out.println(token.nextToken());
//		System.out.println(token.nextToken());
//		System.out.println(token.nextToken());
//		System.out.println(token.nextToken());
//		System.out.println(token.nextToken());
//		System.out.println(token.nextToken());


		while(token.hasMoreTokens()) { // 다음 토큰이 있다면 T, 없다면 F
			System.out.println(token.nextToken());

		}

		System.out.println("---------------------------------------");

		StringTokenizer token2 = new StringTokenizer(str1, "/");

		System.out.println("잘린 토큰의 개수:" + token2.countTokens());
		
		while(token2.hasMoreTokens()) { // 다음 토큰이 있다면 T, 없다면 F
			System.out.println(token2.nextToken());

		}
	}
}

```