
# Is A

````
public class ICMain {
	public static void main(String[] args) {

		SportCar sportCar = new SportCar("람보르기니", "123조 1234");
		sportCar.info();

		Taxi taxi = new Taxi("주황택시", "아바사자", 3333);
		taxi.info();
	}
}
````

# SuperClass

* 상위 개념의 슈퍼클래스 생성
````
public class Car {
	private String model;
	private String num;

	public Car() {

	}
	public Car(String model, String num) {
		super();
		this.model = model;
		this.num = num;
	}
	void info() {
		System.out.println(model);
		System.out.println(num);
	}
}
````


# 상속 extends 

* 생성자는 상속불가
* Override

````
	void info() {
		super.info();
	}
````

````
public class SportCar extends Car {

	public SportCar() {
		// TODO Auto-generated constructor stub
	}

	public SportCar(String model, String num) {
		super(model, num);
	}

	@Override
	void info() {
		super.info();
	}
}
````
# Taxi
````
public class Taxi extends Car {

	private int basicfee;
	public Taxi() {

	}
	public Taxi(String model, String num, int basicfee) {
		super(model, num);
		this.basicfee = basicfee;
	}

	@Override
	void info() {

		super.info();
		System.out.println(basicfee);
	}
}
````