21.09.16

# Class
* 숫자를 넣으면 그 숫자로 속도를 세팅해주는 메서드
````
	void upSpeed(int value) {
		speed = speed + value;
````
# EX1
````
class Car {
	String color;
	int speed;
	void upSpeed(int value) {
		speed = speed + value;
	}
	void downSpeed() {
	}
}

public class EX01_01 {
	public static void main(String[] args) {
		
		Car myCar1 = new Car(); // 실제 자동차를 생성
		myCar1.color = "빨강";
		myCar1.speed = 0;

		Car myCar2 = new Car();
		myCar2.color = "파랑";
		myCar2.speed = 0;

		Car myCar3 = new Car();
		myCar3.color = "노랑";
		myCar3.speed = 0;

		myCar1.upSpeed(30000);
		System.out.println("자동차 1의 색상은 " + myCar1.color);
		System.out.println("자동차 1의 속도는 " + myCar1.speed);

		myCar2.upSpeed(60);
		System.out.println("자동차 2의 색상은 " + myCar2.color);
		System.out.println("자동차 2의 속도는 " + myCar2.speed);

		myCar3.upSpeed(0);
		System.out.println("자동차 3의 색상은 " + myCar3.color);
		System.out.println("자동차 3의 속도는 " + myCar3.speed);
	}
}
````
# EX2
* Generate getters and setters 
````
class Car02 {
	String color;
	int speed;

	// 숫자를 넣으면 그 숫자로 속도를 세팅해주는 메서드
	void upSpeed(int value) {
		speed = speed + value;
	}

	void downSpeed(int value) {
		speed = speed - value;
	}

	// source Getters> gerColor, getSpeed
	public String getColor() {
		return color;
	}

	public int getSpeed() {
		return speed;
	}

}

public class EX01_02 {
	public static void main(String[] args) {
		// 클래스 정의
		// 자동차
		Car02 myCar1 = new Car02(); // 실제 자동차를 생성
		myCar1.color = "빨강"; // 1.컬러는 빨강 2.getColor
		myCar1.speed = 0;

		// 겟컬러는 빨강
//		System.out.println(myCar1.getColor());

		System.out.println(myCar1.color);
		System.out.println(myCar1.getColor());
		System.out.println(myCar1.getSpeed());
	}
}
````
# EX3
````
class Car03 {
	private String color;
	private int speed;
	void upSpeed(int value) {
		speed = speed + value;
	}
	void downSpeed(int value) {
		speed = speed - value;
	}
	public String getColor() {
		return color;
	}

	public int getSpeed() {
		return speed;
	}
	public void setColor(String color) {
		this.color = color;
	}
	public void setSpeed(int speed) {
		this.speed = speed;
	}
}
public class EX01_03 {
	public static void main(String[] args) {
		Car03 myCar1 = new Car03();
		myCar1.setColor("빨강");
		myCar1.setSpeed(0);
		
		myCar1.upSpeed(3000);
		System.out.println(myCar1.getColor());
		System.out.println(myCar1.getSpeed());	
	}
}
````
# EX4
````
class Car04 {
	private String color;
	private int speed;
	void upSpeed(int value) {
		speed = speed + value;
	}
	void downSpeed(int value) {
		speed = speed - value;
	}
	public String getColor() {
		return color;
	}
	public void setColor(String color) {
		this.color = color;
	}
	public int getSpeed() {
		return speed;
	}
	public void setSpeed(int speed) {
		this.speed = speed;
	}
}
public class EX01_04 {
	public static void main(String[] args) {

		Car04 myCar1 = new Car04();
		myCar1.setColor("노랑");
		myCar1.upSpeed(0);

		System.out.println(myCar1.getColor());
		System.out.println(myCar1.getSpeed());
		// 노랑, 0

		// 색, 속도 출력
	}
}
````
# EX5
* 문제인식 / 속도증가= 증가속 기준 속도 +
````
class Car05 {
	private int speed = 0;
	void upSpeed(int value) {
		if (speed + value > 300) {
			speed = 300;
		} else {
			speed = speed + value;
		}
		System.out.println("현재 속도 --> " + getSpeed());
	}
	void downSpeed(int value) {
		if (speed - value < 0) {
			speed = 0;
		} else {
			speed = speed - value;
		}
		System.out.println("현재 속도 --> " + getSpeed());
	}
	public int getSpeed() {
		return speed;
	}
}
public class EX01_05 {
	public static void main(String[] args) {

		Car05 myCar1 = new Car05();
		System.out.println(myCar1.getSpeed());
		// 만들어졋을땐0 증가시키고 나서는 100
		myCar1.upSpeed(100);
		myCar1.upSpeed(150);
		myCar1.upSpeed(1000);

		myCar1.downSpeed(200);
		myCar1.downSpeed(200);
	}
}
````

# EX6
* private : getter 를 씌우지 않으면 메인값을 볼수없음

````
class Car06 {
	private String color;
	private int speed;
	public Car06() { // 생성자
		color = "빨강";
		speed = 0;
	}
	public String getColor() {
		return color;
	}
	public int getSpeed() {
		return speed;
	}
}
public class EX01_06 {
	public static void main(String[] args) {

		Car06 myCar1 = new Car06();
		Car06 myCar2 = new Car06();
		System.out.println("자동차 1 : " + myCar1.getColor() + " 속도는 " + myCar1.getSpeed());
		System.out.println("자동차 2 : " + myCar1.getColor() + " 속도는 " + myCar1.getSpeed());
	}
}
````
# EX7
* 값을 초기화하는 방법
````
class Car07 {
	private String color;
	private int speed;
	public Car07(String color, int speed) {
		super();
		this.color = color;
		this.speed = speed;
	}	
	public String getColor() {
		return color;
	}
	public int getSpeed() {
		return speed;
	}	
}
public class EX01_07 {
	public static void main(String[] args) {

		Car07 myCar1 = new Car07("빨강", 0);
		Car07 myCar2 = new Car07("파랑", 0);
		
		System.out.println("자동차 1 : " + myCar1.getColor() + " 속도는 " + myCar1.getSpeed());
		System.out.println("자동차 2 : " + myCar1.getColor() + " 속도는 " + myCar1.getSpeed());		
	}
}
````
# EX8
````
class Car08 {
	private String color;
	private int speed;
	public Car08() {
	}
	public Car08(String color) {
		this.color = color;
	}
	public Car08(String color, int speed) {
		super();
		this.color = color;
		this.speed = speed;
	}
	public String getColor() {
		return color;
	}
	public int getSpeed() {
		return speed;
	}
}
public class EX01_08 {
	public static void main(String[] args) {

		Car08 myCar1 = new Car08();
		Car08 myCar2 = new Car08("빨강");

		Car08 myCar3 = new Car08("파랑", 0);

		System.out.println("자동차 1 : " + myCar1.getColor() + " 속도는 " + myCar1.getSpeed());
		System.out.println("자동차 2 : " + myCar3.getColor() + " 속도는 " + myCar1.getSpeed());
	}
}
````

# EX10
* 생성자 자동호출
````
	public Car10() {
		count++;
````
````
class Car10 {
	String color;
	int speed;
	static int count = 0;
	static String Car_Type = "승용차";

	public Car10() {
		count++;
	}
}
public class EX01_10 {
	public static void main(String[] args) {
		Car10 myCar1 = new Car10();
		System.out.println(myCar1);
		System.out.println("현재까지 생성된 차 => " + myCar1.count);

		Car10 myCar2 = new Car10();
		System.out.println(myCar2);
		System.out.println("현재까지 생성된 차 => " + myCar2.count);

		Car10 myCar3 = new Car10();
		System.out.println(myCar3);
		System.out.println("현재까지 생성된 차 => " + myCar3.count);

		System.out.println(myCar1.count);

		System.out.println(Car10.count);// 클래스명.
		System.out.println(Car10.Car_Type);
	}
}
````

