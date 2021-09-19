21.09.07

# BMI Program

````
import java.util.Scanner;

public class BMIMain {
	public static void main(String[] args) throws InterruptedException {
		// BMI 프로그램

		// 1.필요한게 뭐?
		// 이름, 키, 체중

		// 2.bmi계산식 - 구글링

		// 3.판정

		// 4.결과
		// ex)BMI : 20.14
		// ㅇㅇㅇ님, 당신은 'ㅇㅇ' 입니다. 정상-저체중

		// 5. 확인 (테스트가 잘 됏다)

		// 6. 배포 ==> cmd로 시행 해보기

		Scanner k = new Scanner(System.in);

		System.out.println("이름 :");
		System.out.println("키 :");
		System.out.println("체중 :");
		String name = k.next();
		double height = k.nextDouble();
		double weight = k.nextDouble();

		Thread.sleep(1000);

		// 계산식
		// m cm 둘다 되게
		if (height > 10) { // 현실적으로 키가 10m 안넘음
			height /= 100;
		}

		System.out.print("계산중.");
		Thread.sleep(300);
		System.out.print(".");
		Thread.sleep(300);
		System.out.print(".");
		Thread.sleep(300);
		System.out.print(".");
		Thread.sleep(300);
		System.out.print(".\n");

		double bmi = weight / (height * height);
		System.out.println(bmi);
		if (bmi > 30) {
			System.out.println(name + "님 당신은 '비만'입니다.");
		} else if (bmi > 25) {
			System.out.println(name + "님 당신은 '과체중'입니다.");
		} else if (bmi > 18.5) {
			System.out.println(name + "님 당신은 '정상'입니다.");
		} else {
			System.out.println(name + "님 당신은 '저체중'입니다.");
		}
		k.next();
	}
}
````