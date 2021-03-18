#### Generic

* 제네릭이란 클래스나 인터페이스 선언에 유형 매개변수가 들어있는 클래스를 뜻한다.
* 제네릭 타입은 클래스 또는 인터페이스 이름 뒤에 <> 부호가 붙고, 사이에 파라미터가 위치한다.
* 제네릭은 형 안정성(type safety)를 위해 사용한다.

##### 라이브러리 클래스

```
package generic.good;

public class ABC<T> { // 꺽쇠가 붙은 제네릭클래스 (T는 미정)

	private T t;

	public T getT() {
		return t;
	}

	public void setT(T t) {
		this.t = t;
	}
	
	
}

```

##### 메인클래스

```
package generic.good;

public class genericMain01 {

	public static void main(String[] args) {
		
		/*
		 *  제네릭을 사용하면, 객체를 생성할 때 사용할 타입을 저장할 수 있고,
		 *  다양한 값을 저장하도록 생성해서 사용이 가능하다.
		 */
		
		ABC<String> abc = new ABC<String>();
		
		abc.setT("홍길동"); // 저장
		String str = abc.getT(); // 사용
		
		ABC<DEF> abc2 = new ABC<>(); //생성자의 타입 생략 가능
		
		abc2.setT(new DEF());
		DEF def = abc2.getT();
		
//		ABC<int> a = new ABC<>(); // 제네릭은 기본형이 저장될 수 없다.
		
	}
}

```

#### Collection

* 컬렉션은 배열과 유사하지만 데이터를 저장, 조회, 수정, 삭제하는 작업을 쉽게 처리할 수 있다.
* 동적인 크기를 갖는다는 장점이 있다.
* Set/ List/ Map 등의 인터페이스가 있으며 이를 구현한 클래스를 이용하면 객체들을 모음 저장할 수 있다.

#### List 계열 (순서 O, 중복 O)

* List 컬렉션은 객체를 인덱스로 관리하기 때문에 객체를 저장하면 자동으로   
인덱스 번호가 부여되고 인덱스를 통해 객체를 검색, 삭제할 수 있다.
* List는 객체를 순서대로 저장하며 동일한 객체를 중복 저장할 수 있다.

#### List 계열 주요 메서드

* 객체 추가 기능
1. add(E e): 주어진 객체를 List의 맨 끝 부분에 추가
2. add(index, E e): 주어진 인덱스에 객체를 추가
4. set(index, E e): 주어진 인덱스에 저장된 객체를 주어진 객체로 바꾼다

* 객체 검색 기능
1. contains(Object o): 주어진 객체가 저장되어 있는지 여부를 판단한다.
2. get(int index): 주어진 인덱스에 저장되어 있는 객체를 리턴
3. isEmpty(): 컬렉션이 비어 있는지 여부를 판단한다.
4. size(): 저장되어 있는 전체 객체수를 리턴

* 객체 삭제 기능
1. clear(): 저장된 모든 객체를 삭제
2. remove(int index): 주어진 인덱스에 저장된 객체를 삭제
3. remove(Object o): 주어진 객체를 삭제 

```
package collection.list;

import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class ArrayListEx {

	public static void main(String[] args) {
		// List - 순서(index), 중복을 허용한다.
		
		// ArrayList 생성
		
		//ArrayList<String> list = new ArrayList<>();
		
		List<String> list = new ArrayList<>();
		
		// list에 추가 add();
		
		list.add("JAVA");
		list.add("JSP");
		list.add("DB");
		list.add("SPRING");
		list.add("JAVA");
		
		// list의 크기 size()
		
		System.out.println("리스트의 크기:" + list.size());
		
		// list에 저장된 값을 문자열로 확인 toString()
		System.out.println(list.toString());
		
		// list 중간에 추가 add(인덱스, 값)
		
		list.add(3, "ORACLE");
		
		System.out.println(list.toString());
		
		// list 값의 수정 set(인덱스, 값)
		
		list.set(3, "MYSQL");
		
		System.out.println(list.toString());
		
		// list의 값 얻기 get(인덱스)
		
		String str = list.get(3);
		System.out.println( "3번쨰 인덱스의 값은: " + str);
		
		// list의 값의 포함 여부 contains()
		
		if(list.contains("JAVA")) { // 하나라도 포함되어 있다면 true, 아니면 false
			System.out.println("포함");
		}
		
		// list의 삭제 remove(값), remove(인덱스) 
		
		list.remove("JSP");
		System.out.println(list.toString());
		
		// list의 전체삭제 clear() 
		
		list.clear();
		System.out.println(list.toString());
	
		// addAll - collection을 통째로 마지막에 추가해 준다.
		
		List<String> list2 = new ArrayList<>();
		
		list2.add("홍길동");
		list2.add("이순신");
		
		list.addAll(list2);
		System.out.println(list.toString());
		
		// 배열을 리스트로 바꾸는 방법
		
		String[] arr = {"박찬호", "이순신"};
		
		List<String> list3 = Arrays.asList(arr);
		System.out.println(list3.toString());
		
		
	}
	
}

```

