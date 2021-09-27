2021.09.27

# Main

* 정의
* 이름넣어서 값생성하기위해, overload -> 기본생성자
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

