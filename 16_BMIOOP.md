21.09.17
# 객체지향

현실반영 객체지향 설계

````
public class BMIMain {
	public static void main(String[] args) {
		Doctor d = new Doctor();
		Guest g = new Guest();
		d.act1(g);
	}
}
````

# Doctor

if 와 try catch 사용 정보 산출

* g.act2(); -> 손님이 두번째 행동을 하도록함
* act3(g); -> bmi 수치 구하기
* act4(g); -> 판정 및 안내

Thread.sleep(300); : 출력 늦춰주는 역할
````
public class Doctor {
	public void act1(Guest g) {
		g.act2(); // 손님이 두번째 행동을 하도록함
		act3(g); // bmi 수치 구하기
		act4(g); // 판정 및 안내
	}

	public void act3(Guest g) {
		// bmi
		if (g.height > 3) {
			g.height /= 100;
		}
		g.bmi = g.weight / (g.height * g.height);
	}

	public void act4(Guest g) {
		try {
			String result = "비만";
			if (g.bmi < 20) {
				result = "저체중";
			} else if (g.bmi < 25) {
				result = "정상";
			} else if (g.bmi < 30)
				result = "과체중";
			System.out.print("음...");
			Thread.sleep(300);
			System.out.print(".");
			Thread.sleep(300);
			System.out.print(".");
			Thread.sleep(300);
			System.out.print(".");
			Thread.sleep(300);
			System.out.print(".\n");
			System.out.printf("bmi 수치 : %.2f\n", g.bmi);
			System.out.printf("%s님, 당신은 %s입니다\n", g.name, result);
		} catch (Exception e) {
			e.printStackTrace();
		}
	}
}
````
# Guest
````
import java.util.Scanner;

public class Guest {
	String name;
	double height;
	double weight;
	Scanner mouth;

	double bmi;

	public void act2() {
		System.out.println("이름:");
		System.out.println("키:");
		System.out.println("체중:");
	}
}
````




