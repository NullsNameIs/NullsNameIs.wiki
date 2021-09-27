# 상속 Is A


* Is A = 상속관계, 상위 하위관계 발생
* 상위- 슈퍼클래스 생성
//이름, 나이, 자기소개 (정보출력)
````
public class IAMain {
	public static void main(String[] args) {
		Human h1 = new Human();
		h1.name = "병관";
		h1.age = 25;

		h1.info();
		System.out.println("--------");

		Student s = new Student();
		s.name = "건우";
		s.age = 20;
		s.jpScore = 99;
		s.info();

		Teacher t = new Teacher();
		t.name = "mz";
		t.age = 27;
		t.subject = "java";
		t.info();
	}
}
````
# Human

* 공통분모 Human 클래스 생성
````
public class Human {
	String name;
	int age;

	public void info() {
		System.out.println(name);
		System.out.println(age);
	}
}
````


# Private, Overload

* 기본생성자, 오버로딩 생성자 생성
* Private -> 필드에 직접 접근 못하게 함
* 공통점 한데묶어 슈퍼클래스에 정리(상위개념)
* info(); 출력
* 슈퍼클래스 필드가 private걸리면 상속이 안됨. 
하지만 슈퍼클래스에 있는 필드를 제외한 나머지(Setter)는 상속받았으니 사용가능
		

		
````
public class IAMain2 {
	public static void main(String[] args) {
		Computer c1 = new Computer(2.5, 8, 256);
		c1.setName("내컴");
		c1.setCost(100);
	}
}
````

# Computer

* 오버라이딩, 재정의

````
public class Computer extends Product {

	private double cpu;
	private int ram;
	private int hdd;
	public Computer() {

	}
	public Computer(double cpu, int ram, int hdd) {
		super();
		this.cpu = cpu;
		this.ram = ram;
		this.hdd = hdd;
	}
	public double getCpu() {
		return cpu;
	}
	public void setCpu(double cpu) {
		this.cpu = cpu;
	}
	public int getRam() {
		return ram;
	}
	public void setRam(int ram) {
		this.ram = ram;
	}
	public int getHdd() {
		return hdd;
	}
	public void setHdd(int hdd) {
		this.hdd = hdd;
	}
	@Override
	void info() {
		super.info();
		System.out.println(cpu);
		System.out.println(ram);
		System.out.println(hdd);
	}
}
````
# Product
* 슈퍼클래스
* Private -> getter and setter 생성.
````
public class Product {
	private String name;
	private int cost;
	
	public Product() {
		// TODO Auto-generated constructor stub
	}
	public Product(String name, int cost) {
		super();
		this.name = name;
		this.cost = cost;
	}
	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	}
	public int getCost() {
		return cost;
	}
	public void setCost(int cost) {
		this.cost = cost;
	}	
	void info() {
		System.out.println(name);
		System.out.println(cost);
	}
}
````

# Notebook, Override
* 추가정보 -> 오버라이딩(재정의로)
````
public class Notebook extends Product {
	int gram;
	int capacity;
	
	@Override
	public void info() {
		super.info();
		System.out.println("무게 : " + gram);
		System.out.println("배터리용량 : " + capacity);
	}
}
````

# Random
* 랜덤 숫자 (짝수만) --> (a % 2 == 0)
* 짝수만 랜덤으로 뽑아주는 박스
````
import java.util.Random;

public class IAMain3 {
	public static void main(String[] args) {

		// 랜덤 숫자 (짝수만)
		Random r = new Random();
		int a = r.nextInt(5);
		if (a % 2 == 0) {
			System.out.println(a);
		}
		System.out.println("--------");
		Box b = new Box();
		System.out.println(b.nextInt(3));
	}
}
````
# Box
* 오버라이드 재정의 for 원하는대로 사용
* 다시한번 부름 : return nextInt();
````
import java.util.Random;

public class Box extends Random {

	@Override
	public int nextInt(int value) {
		int temp = super.nextInt(value);
		if (temp % 2 == 0) {
			return temp;
		}
		return nextInt(value);
	}
}
````

