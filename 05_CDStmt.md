# 조건식 if

Conditional Statement (조건문 if)
````
	// if(조건식){
//		조건이 참일때 실행 될 문장
	// }
````

````
import java.util.Scanner;

public class CDmain1 {
	public static void main(String[] args) {
		/*
		 * if-else문 나이가 70 이상이면 "안녕하십니까", 아니면 "어리시네요"
		 */
		int age = 65;
		if (age >= 70) {
			System.out.println("안녕하십니까");
		} else {
			System.out.println("어리시네요");
		}

		//// 위 if-else를 삼항 연산자를 사용해 나타냈을 때
//			String message = age >= 70 ? "안녕하십니까" : "어리시네요";
//			System.out.println(message);

		// 나이가 홀수이고, 10살 미만이면 "ㅋㅋㅋ" 아니면 "ㅎㅎㅎ" 출력
		int age2 = 3;
		double a1 = 5.9;
		String a2;
		boolean a3 = true;

		a2 = "shinhyesoo";

		if (age2 % 2 == 1 && age2 < 10) {
			System.out.println("ㅋㅋㅋ");
		} else {
			System.out.println("ㅎㅎㅎ");
		}

		// 나이가 1살 초과, 5살 미만이면 "ㅎㅅㅎ" (age2 활용)

		if (age2 > 1 && age2 < 5) {
			System.out.println("ㅎㅅㅎ");

			  /*
				 * Scanner keyboard = new Scanner(System.in);
				 * 
				 * int Capital = keyboard.nextInt(); 
				 * int people = keyboard.nextInt(); int rich =
				 * keyboard.nextInt(); 
				 * boolean result = false;
				 * 
				 * if ((Capital == 1 && people > 100 )|| rich >= 5 ){ 
				 * result = true;
				 * }
				 * System.out.println(result);

				 * // 선언 int a =30;
				 * 
				 * Scanner k = new Scanner(System.in); 
				 * int first = k.nextInt(); int second =
				 * k.nextInt(); int 
				 * result = first - second;
				 * System.out.println(result);
				 * 
				 * first = k.nextInt(); 
				 * second = k.nextInt(); 
				 * result = second - first;
				 * System.out.println(result); 
				 */	

			int height = 100;
			if (age > 20 || age2 >= 3 && height > 80) {
				System.out.println("동반탑승 가능");
			} else
				System.out.println("동반탑승 불가");
		}
		/*
		 * t || t && t = t >t t || t && f = f >t t || f && t = t >t t || t && t = f >
		 */
	}
}
````