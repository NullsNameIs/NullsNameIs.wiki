# Constructor EX1
````
public class OMain {
	public static void main(String[] args) {
		
		// 사람
		// 이름, 성별
		
		// 새로운 사람이 태어날때 "응애" 출력
		
		//(자동으로 생성자 호출)
		//2)
		Person p1 = new Person();
		//1)
		Person p2 = new Person("건우", "남");	
	}
}
````

# Person

* 기본 생성자 : 생성자를 전혀 안건드리면 자동으로 만들어줌
* (같은이름 메서드 = )오버로딩 생성자를 만들었다면 자동으로 안만들어줌. 안보여도 있으나, " xx "를 넣어야 되니까 기사화 시킴
* 자동완성 > constructor > 출력문 확인

* 주의사항: String 등 자바 객체를 자동으로 만들어주는 등의 일을 할때 기본 생성자 사용
* 이 기본생성자를 빼면 에러. JAVA 상의 문제는 없지만
* 다른 프로그램 해주는? 이유들 때문에! 그냥 만드는걸 습관화!

````
public class Person {
	String name;
	String gender;

	public Person() {
		System.out.println("응애");
	}
	public Person(String name, String gender) {
		super();
		this.name = name;
		this.gender = gender;
		System.out.println("응애");
	}
}
````

# EX2
* 오버로딩 생성자, 외부에서 직접 접근 못하게함
````
public class OMain2 {
	public static void main(String[] args) {
                // 이름 :
		// 나이 :
		// 야근 : true		
                // p1.work
		// p1.work("일") //코딩하기
		// p1.work("퇴근") //감사요
		// 기능
		// 일
		Programmer p1 = new Programmer("허돌", 27, true);

		System.out.println(p1.work("일"));
		System.out.println(p1.work("퇴근"));
		// p1.work();
	}
}
````
# Programmer
* 값 설정 > 오버로딩 생성자 or setter (constructor)
````
public class Programmer {

	private String name;
	private int age;
	private boolean nightWork;

	public Programmer() {
		System.out.println("이름: " + "나이: " + "야근: ");
	}
	public Programmer(String name, int age, boolean nightWork) {
		super();
		this.name = name;
		this.age = age;
		this.nightWork = nightWork;
	}
	public String work(String str) {
		if (str.equals("일")) {
			return "코딩하기";
		} else if (str.equals("퇴근")) {
			return "감사요";
		}
		return "";
	}
}
````