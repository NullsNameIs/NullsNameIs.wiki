# Printf 출력
* printf : 출력 형식 잡을때 사용
1. %d : 정수형 변수 값 들어올 자리 - %03d : 3자리 수로 출력 ex) 001
2. %f : 실수형 변수 값 들어올 자리 - %.2f : 소수점 2자리로 출력 ex) 1.23
3. %s : String 변수 값 들어올 자리

* 결과 출력하기 & 탭키, 줄바꿈
탭 : \t ,  줄 바꾸기: \n , Carriage return (커서를 맨 앞으로) : \r\n



````
import java.util.Scanner;

public class Printf {
	public static void main(String[] args) {
		int a = 1;
		double b = 1.23456;
		String c = "abc";

		System.out.printf("%03d\n", a);
		System.out.printf("%.1f\n", b);
		System.out.printf("%s", c);

		// a는 o고 b는 o고 c는 o다.
		System.out.println("a는" + a + "이고 b는" + b + "이고, c는" + c + "이다");
		System.out.printf("a는 %d이고 b는 %f이고 c는 %s이다", a, b, c);

		// a는 2자리수로, b는 소수점 이하 1자리
		System.out.printf("a는 %02d이고 b는 %.1f이고 c는 %s이다\n", a, b, c);
	
// Test

		Scanner keyboard = new Scanner(System.in);

		// 결과출력
		// 이름 : ㅇㅇ
		// 나이 : ㅇㅇ
		// 키 : ㅇㅇ 소수1자리
		// 체중 : ㅇㅇ 소수2자리

		// 조건
		// 신장과 체중은 소수점 몇자리를 입력하든,
		// 신장은 소수점 1자리, 체중 소수점2자리

		
		//출력 결과
		/*
		 * 003) --------- 
		 * Model : i6 
		 * Cost : 1200$ 
		 * Weight : 120.5g
		 * 
		 * Designed By "Apple"
		 */ 		// @ 회사가 ""로 묶여있는데 알아서 처리(구글링)

		// 제품번호는 그냥 int num = 3; 넣어서 시작
                // 입력받는 내용 (모델, 가격, 무게, 회사)

		
		String name = keyboard.next();
		int cost = keyboard.nextInt();
		double Weight = keyboard.nextDouble();
		String company = keyboard.next();

//println		
		System.out.println("003) ---------");
		System.out.println("Model: "+ name);
		System.out.println("Cost: "+ cost +"$");
		System.out.println("weight : " + Weight + "g");
		System.out.println("Designed By " + company);

	
//prinf		
/*
		System.out.println("모델명 : ");
		String model = k.next();
		System.out.println("가격 : ");
		int price = k.nextInt();
		System.out.println("무게 : ");
		double weight2 = k.nextDouble();
		System.out.println("회사 : ");
		String comp = k.next();
		
		// 결과 출력
		System.out.printf("%03d)---------\n", num);
		System.out.printf("Model	: %s\n", model);
		System.out.printf("Price	: %d$\n", price);
		System.out.printf("Weight	: %.1fg\n", weight2);
		System.out.printf("Designed By \"%s\"\n", company);		
*/	
	}
}
````
