### Set (순서 x, 중복 x)

* Set 컬렉션은 저장 순서를 보장하지 않고, 객체의 중복 저장을 허용하지 않는다.
* Set 컬렉션은 인덱스로 관리하지 않으며 들어갈 때의 순서와 나올 때의 순서가 다를 수도 있다.
* Set 컬렉션은 인덱스로 객체를 검색하는 기능이 없고 전체 객체를 대상으로 한번씩 반복해서   
객체의 값을 가져오는 반복자(Iterator)를 제공한다.

#### Iterator 인터페이스의 주요 메서드

1. hasNext(): 가져올 객체가 있으면 true 없으면 false 리턴
2. next(): Set 컬렉션에서 하나의 객체를 가져온다.
3. remove(): Set 컬렉션에서 객체를 제거한다.

#### Set 계열 컬렉션의 주요 메서드

* 객체 추가 기능
1. add(E e): 주어진 객체를 저장, 성공적으로 저장되면 true, 중복 객체를 저장하면 false 리턴

* 객체 검색 기능
1. contains(Object o): 주어진 객체가 저장되어 있는지 여부를 판단
2. isEmpty(): 컬렉션이 비어있는지 조사
3. iterator(): 저장된 객체를 한번씩 가져오는 반복자 객체를 리턴
4. size(): 저장되어 있는 전체 객체 수를 리턴

* 객체 삭제 기능
1. clear(): 저장된 모든 객체를 삭제
2. remove(Object o): 주어진 객체를 삭제

* HashSet
```
package collection.set;

import java.util.HashSet;
import java.util.Iterator;
import java.util.Set;

public class HashSetEx {

	public static void main(String[] args) {
		
		// set 계열은 순서(index) X, 중복 X
		
//		HashSet<String> set = new HashSet<>();
		
		Set<String> set = new HashSet<>();
		
		// set에 추가 add()
		set.add("JAVA");
		set.add("JSP");
		set.add("SPRING");
		set.add("ORACLE");
		set.add("JAVA");
		
		// set에 저장된 크기 size();
		System.out.println("크기:" + set.size());
		
		System.out.println(set.toString());
		
		// set에 들어있는 객체를 찾으려면, 반복자를 통해서 하나씩 순서대로 확인한다.
		
		Iterator<String> iter = set.iterator();
		
//		System.out.println(iter.next());
//		System.out.println(iter.next());
//		System.out.println(iter.next());
//		System.out.println(iter.next());
//		System.out.println(iter.next());
		
		while(iter.hasNext()) { // 다음이 있다면 t 없다면 f
			System.out.println(iter.next());
		}
		
		// set의 검색(포함여부) - contains();
		
		if(set.contains("JAVA")) System.out.println("자바가 포함되어 있음");
		
		// set의 삭제 remove(값)
		
		set.remove("ORACLE");
		System.out.println(set.toString());
	}
}

```

* TreeSet (자동 정렬 기능)

```
package collection.set;

import java.util.TreeSet;

public class TreeSetEx {

	public static void main(String[] args) {
		
		// 중복 X,  순서 X , 오름차순 정렬 
		TreeSet<String> set = new TreeSet<>();
		
		set.add("망아지");
		set.add("송아지");
		set.add("강아지");
		set.add("하마");
		set.add("강아지");
		
		System.out.println(set.toString());
		
		TreeSet<Integer> set1 = new TreeSet<>();
		
		set1.add(100);
		set1.add(34);
		set1.add(1);
		set1.add(50);
		
		System.out.println(set1.toString());
	}
}

```