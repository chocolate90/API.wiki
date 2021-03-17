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