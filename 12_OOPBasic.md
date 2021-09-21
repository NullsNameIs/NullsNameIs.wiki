# 객체지향 OOP

````
public class OMain {
	public static void main(String[] args) {

		// dog 강아지
		// 나이가 3살
		int age = 3;
		// 이름이 초코
		String name = "초코";
		// 체중이 3.5
		double weight = 3.5;

		System.out.println("강아지의 나이가 " + age);
		System.out.println("강아지의 이름이 " + name);
		System.out.println("강아지의 체중이 " + weight);

		System.out.println("---------------------");

		// 나이가 3살이고, 이름이 초코, 체중이 3.5인 강아지
		// 객체 : 존재하는 모든 것
		// 객체 만들려면? : 클래스 생성이 먼저

		// 실체화(인스턴스, 객체)
		// 클래스명 변수명 = new 클래스명();
		Dog d1 = new Dog(); // d1 강아지 (객체) 생성
		d1.name = "초코";
		d1.age = 3;
		d1.weight = 3.5;
		d1.printInfo();

		System.out.println("-----");
		// 2번째 강아지
		// 이름이 요미, 나이가 1살, 체중이 1.5
		// 그렇게 생성된 요미가 1번 짖고, 그 강아지 정보 나오게.

		Dog d2 = new Dog(); // d2 강아지 생성
		d2.name = "요미";
		d2.age = 1;
		d2.weight = 1.5;

		d2.bark();
		d2.printInfo();

		System.out.println("---------------------");

		// 컴퓨터 cpu 2.5, ram 8, hdd 256
		// printInfo() 하면 그 컴터 정보 다 나오게

		Computer com1 = new Computer(); // 컴퓨터생성 실체화

		com1.cpu = 2.5;
		com1.ram = 8;
		com1.hdd = 256;

		// System.out.println(com1.cpu);
		com1.printInfo();

		System.out.println("-------------");

		// 커피
		// 가격, 종류(맛)
		// 2000, 아메리카노
		// 정보출력
		// 3000 카페라떼
		Coffee americano = new Coffee();
		americano.price = 2000;
		americano.taste = "아메리카노";
		americano.printInfo();

		Coffee cafeLatte = new Coffee();
		cafeLatte.price = 3000;
		cafeLatte.taste = "카페라떼";
		cafeLatte.printInfo();
	}
}
````

# EX1
````
public class OMain2 {
	public static void main(String[] args) {
		
		//사람
		//속성 : 이름, 나이
		//자기 소개 기능
		
		//재식,25살 만들어서 자기소개
		
		Human h1 = new Human();
		h1.name = "재식";
		h1.age = 25;
		h1.printInfo();
		System.out.println("-----------");
		System.out.println(h1);
		
		Human h2 = h1;
		System.out.println(h2);
		h2.name = "건우";
		h2.printInfo();
		h1.printInfo();
		
		h2 = null;//참조형 변수속에 있는 번지 값 지움
		System.out.println(h2);
		
		h1.printInfo();
		
		h1 = null; //GC발동
		//garbage collector
		//heap 영역 자동정리
		//더이상 그 번지수를 가르키는 변수가없을때	
	}
}
````
# Human
````
public class Human {
	String name;
	int age;
	
	public void printInfo() {
		System.out.println(name);
		System.out.println(age);	
	}
}
````
# EX2
````
public class OMain3 {
	public static void main(String[] args) {

		// 쇼핑몰(제품)

		// 품명, 가격, 원산지
		// 상품정보 출력 가능

		// 1.품명이 형광펜, 가격이500원, 원산지가 중국
		// 2.품명이 보드마카, 가격이1000원, 원산지가 한국

		Product pen = new Product();
		pen.name = "형광펜";
		pen.price = 500;
		pen.printInfo();

		Product bm = new Product();
		bm.name = "보드마카";
		bm.price = 1000;
		bm.printInfo();
	}
}
````

# Product
````
public class Product {
	String name;
	int price;
	
	public void printInfo() {
		System.out.println(name);
		System.out.println(price);		
	}
}
````

#Practice 
````
class Pet {
	String type;
	int age;
	void move() {
		System.out.println(type + "가 움직 입니다");
	}
	void info() {
		System.out.printf("%s는 %d개월 입니다\n", type, age);
	}
}

public class Practice {
	public static void main(String[] args) {
          	Pet dog = new Pet();
		dog.type = "강아지";
		dog.age = 8;

		Pet cat = new Pet();
		cat.type = "고양이";
		cat.age = 13;

		dog.move();
		cat.move();

		dog.info();
		cat.info();
//		System.out.println(dog.type + "는 " + dog.age);
//		System.out.println(cat.type + "는 " + cat.age);

		/*
		 * public class Practice { public static void main(String[] args) {
		 * 
		 * Animal dog = new Animal(); dog.name = "강아지"; dog.month = 8; dog.printInfo();
		 * 
		 * Animal cat = new Animal(); cat.name = "고양이"; cat.month = 13; cat.printInfo();
		 */
	}
}
````
# Animal
````
public class Animal {

	String name;
	int month;

	public void printInfo() {
		System.out.println(name + "가 움직입니다.");
		System.out.println(name + "는 " + month + "개월 ");
	}
}
````
# Private 
* 은닉화 , 같은 클래스 안에서만 사용 가능 - 필드에 직접 접근하지 못하도록 막아줌
* 간접 접근, 우회 방법 : getter setter

````
class Pet02 {
	private String type;
	private int age;

	void move() {
		System.out.println(type + "가 움직입니다");
	}
	public String getType() {
		return type;
	}
	public void setType(String type) {
		this.type = type;
	}
	public int getAge() {
		return age;
	}
	public void setAge(int age) {
		if (age > 100) { // 몇살인지만
			this.age = 99;
		} else {
			this.age = age;
		}
	}
}
public class Practice02 {
	public static void main(String[] args) {
		Pet02 dog = new Pet02();
		dog.setType("강아지");
		dog.setAge(8);
		
		Pet02 cat = new Pet02();
		cat.setType("고양이");
		cat.setAge(13);

		dog.move();
		cat.move();
		
		System.out.println(dog.getType());
		System.out.println(dog.getAge());
		System.out.println(cat.getType());
		System.out.println(cat.getAge());
	}
}
````
