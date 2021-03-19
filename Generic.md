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

