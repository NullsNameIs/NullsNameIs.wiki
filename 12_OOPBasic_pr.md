21.09.16

# Class
* 숫자를 넣으면 그 숫자로 속도를 세팅해주는 메서드
````
	void upSpeed(int value) {
		speed = speed + value;
````
````
class Car {
	String color;
	int speed;

	// 숫자를 넣으면 그 숫자로 속도를 세팅해주는 메서드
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


