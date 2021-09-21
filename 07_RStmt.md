# for 반복문

* Repeat Stmt (반복문)
* fbr(초기화; 조건; 증감){ 반복될 문장 }
* for(첫번째 조건(a부터); 두번째조건(b까지); 증가 혹은 감소)
* 반복 횟수가 명확하지 않으면 while

````
import java.math.BigInteger;
import java.util.Iterator;
import java.util.Random;

public class RSMain1 {
	public static void main(String[] args) throws InterruptedException {
		
		// 반복 횟수가 명확하면 for // true/ 조건맞으면 ㅎㅎ출력
		for (int i = 0; i < 5 && i % 2 == 0; i += 2) {
			System.out.println("ㅎㅎ");
		}
		int z = 0;
		while (z < 5) {
			System.out.println("ㅋㅋ");
			z++; // 증감식 없으면 무한루프
		}
		// zzz를 콘솔로 3번 출력하시오
		for (int i = 0; i < 3; i++) {
			System.out.println("zzz");
		}
		for (int i = 0; i < -1; i++) {
			System.out.println("1");
			// 첫번째 수행 : i = 0, 0 > -1 -> 조건 만족 X 수행되지 않음.
		}
		for (int i = 0; i < 2; i += 2) {
			System.out.println("2");
			// 첫번째 수행 : i = 0, 0 < 2 -> 조건 만족 O 수행됨
			// 두번째 수행 : i = 2, 2 = 2 -> 조건 만족 X 수행되지 않음.
		}
		System.out.println("1.------------");
		// 0 2 4 6 출력
		for (int i = 0; i <= 6; i += 2) {
			System.out.print(i + " ");
		}
		System.out.println("");

		for (int i = 0; i <= 6; i++) {
			if (i % 2 == 0) {
				System.out.print(i + " ");
			}
		}
		System.out.println("");
		System.out.println("2.---------");

		// 0 2 4 6 8출력 1초에하나씩
		for (int i = 0; i <= 8; i += 2) {
			// System.out.println();
			Thread.sleep(1000); // 1초이따나옴
			System.out.println(i + " ");
		}
		System.out.println("");

		// 1~ 10 더하기
		int a = 0;
		for (int i = 1; i <= 10; i++) {
			a = a + i;
		}
		System.out.println();
		System.out.println("1~10까지 더한 값 : " + a);

		// 1~ 295 다 더하면 얼마?
		int b = 0;
		for (int i = 0; i < 296; i++) {
			b = b + i;
		}
		System.out.println();
		System.out.println("1~10까지 더한 값 : " + b);

		// 1~5곱하면 몇? 1*2*3*4*5 120
		// 1~20곱하면 몇?

		int c = 1;
		for (int i = 1; i < 21; i++) {
			c *= i;
		}
		System.out.println();
		System.out.println("1~10까지 곱한 값 : " + c);

		// 구구단 2단 뽑기
		// 2 x 1 = 2
		// 2 x 2 = 4
		// 2 x 3 = 6
		// 2 x 4 = 8

		for (int i = 1; i < 10; i++) {
			System.out.printf("2 x %d = %d\n", i, i * 2);
		}

// Test
		// 1.
		// 3단인데 홀수를 곱한것만
		// 3 x 1 = 3
		// 3 x 3 = 9
		// 3 x 5 = 15

		for (int i = 1; i < 10; i += 2) {
			System.out.printf("3 x %d = %d\n", i, i * 3);
		}
		for (int i = 1; i < 10; i++) {
			if (i % 2 == 1)
				System.out.printf("3 x %d = %d\n", i, i * 3);
		}

		// 2.
		// 아래 3개만 나오게
		// 4 x 9 = 36
		// 4 x 6 = 24
		// 4 x 3 = 12

		for (int i = 9; i > 2; i -= 3) {
			System.out.printf("4 x %d = %d\n", i, i * 4);
		}
	}
}
````

# break
* break: 현재 위치에서 가장 가까운 switch문 또는 반복문 탈출
* 무한루프 빠져나오려면 break

````
public class RSMain2 {
	public static void main(String[] args) {
		// for (int i = 0; true; i++) {
		// System.out.println(i);
		// }
//		for (;;) {
//			System.out.println("test");
//		}
		for (int i = 0; i < 3;) {
			i++;
			System.out.println(i);
		}
//		while (true) {
//		System.out.println("dd");
//}
		int a = 0;
		for (;;) {
			System.out.println("for문 무한루프 : " + a);
			a++;

			if (a > 10) {
				break; // for문 탈출
			}
		}
		int b = 0;
		while (true) {
			System.out.println("while문 무한루프 : " + b);
			b++;

			if (b > 5) {
				break; // while문 탈출
			}
		}
	}
}
````