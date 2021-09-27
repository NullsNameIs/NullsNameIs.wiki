2021.09.27

# Main

* 이름 넣어서 값 생성하기 위해, overload, 기본생성자 
````
public class OAMain {
	public static void main(String[] args) {

		SuperMan superMan = new SuperMan("슈퍼맨");
		superMan.attack();

		IronMan ironMan = new IronMan("아이언맨");
		ironMan.attack();

		Hulk hulk = new Hulk("헐크");
		hulk.attack();
	}
} 
````
# Abstract

* 추상 클래스 : 실체 클래스들의 공통적 특성을 추출해서 선언한 클래스(실체 클래스와 상속의 관계)
필드, 생성자, 메소드 선언 가능

1. 실체 클래스들의 공통된 필드와 메소드의 이름을 통일시켜줌 
2. 실체 클래스를 작성할 때 시간 절약 (실체 클래스마다 다른점만 실체 클래스에 선언하기때문)

* 상속 extends
* 재정의 override
````
public abstract class Hero {
	String name;

	public Hero() {
		// TODO Auto-generated constructor stub
	}

	public Hero(String name) {
		super();
		this.name = name;
	}

	abstract void attack();
}

class SuperMan extends Hero {
	public SuperMan() {

	}

	public SuperMan(String name) {
		super(name);
	}

	@Override
	void attack() {
		System.out.println("레이저 빔 공격!");
	}
}
class IronMan extends Hero {

	public IronMan() {
		// TODO Auto-generated constructor stub
	}

	public IronMan(String name) {
		super(name);
	}

	@Override
	void attack() {
		System.out.println("손 레이저 빔 공격!");
	}
}
class Hulk extends Hero {

	public Hulk() {
		// TODO Auto-generated constructor stub
	}

	public Hulk(String name) {
		super(name);
	}

	@Override
	void attack() {
		System.out.println("아이 레이저 빔 공격!");
	}
}
````

