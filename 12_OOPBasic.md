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