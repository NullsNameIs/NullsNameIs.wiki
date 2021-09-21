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
# 중첩for
````
public class RSMain3 {
	public static void main(String[] args) 
		for (int dan = 2; dan < 10; dan++) {
			System.out.printf("%d단\n", dan);

			for (int j = 1; j < 10; j++) {
				System.out.printf("%d x %d = %d\n", dan, j, dan * j);
			}
			System.out.println();
		}

		// for(int connectedPort = 0; connectedPort < 12; connectedPort++)

		System.out.println("-----------");
		System.out.println("구글링 x");

		// z
		// zz
		// zzz
		// zzzz
		// zzzzz

		for (int i = 1; i <= 5; i++) {

			for (int j = 0; j < i; j++) {
				System.out.print("z");
			}
			System.out.println();
                        
//정리
			// 첫번째 실행 : i , j -> z 몇번 출력 ? i, j = 0 , z출력 > 안됨.
			// 두번째 실행 : i , j -> z 몇번 출력 ? i = 1 , j = 0 , 0 < 1 z
			// 세번째 실행 : i , j -> z 몇번 출력 ? i = 1 , j = 1 ,
			// 네번째 실행 : i , j -> z 몇번 출력 ? i = 2 , j = 0 , 0 < 2 z
			// 다섯번 실행 : i , j -> z 몇번 출력 ? i = 2 , j = 1 , 1 < 2 zz
		}

		// zzzz
		// zzz
		// zz
		// z
		// 4부터 1까지 i를 빼기

		for (int i = 4; i >= 1; i--) {
			for (int j = 0; j < i; j++) {
				System.out.println("z");
			}
			System.out.println();
		}

		for (int i = 1; i < 5; i++) {
			for (int j = 4; j >= i; j--) {
				System.out.println("z");
			}
			System.out.println();
		}
		System.out.println("----------");

		/*
		 * int a[5] = {5, 4, 3, 2, 1}; a[0] = 5, a[1] = 4, ... , a[4] = 1
		 */

		System.out.println("허돌");
		for (int i = 1; i <= 5; i++) {
			for (int j = 0; j < i; j++) {
				System.out.print(" ");
			}
			System.out.println("z");
			System.out.println("");
		}
		System.out.println("--------------");

		for (int i = 1; i <= 5; i++) {
			for (int j = 1; j <= i; j++) {
				if (j % 2 == 1) {
					System.out.print("z");
				}
				if (j % 2 == 0) {
					System.out.print(" ");
				}
			}
			System.out.println();
		}

		for (int i = 1; i <= 5; i++) {
			for (int j = 1; j <= i; j++) {
				if (j % 2 == 1) {
					System.out.print("z ");
				}
			}
			System.out.println();
		}

		for (int i = 0; i < 5; i++) {
			for (int j = 0; j < i + 1; j++) {
				if (j % 2 == 1) {
				} else {
					System.out.print("z ");
				}
			}
			System.out.println();
		}
	}
}
````
# while
````
import java.util.Scanner;

public class RSMain4 {
	public static void main(String[] args) {

		// 1+2+3+4+5...+10 = 55
		// 횟수를 알고 있음
		// a 입력받음, 1000-(1+2+...+a)=?

		Scanner k = new Scanner(System.in);
		int a = k.nextInt();

		int total = 0;
		for (int i = 0; i < a + 1; i++) {
			total += i;
		}
		System.out.printf("%d\n", 1000 - total);
		// System.out.println(1000 - total);

		int i;

		for (i = 1; i < 11; i++) {
			// total += i;
		}
		System.out.println(total);

		System.out.println("-------------");

		// for (반복횟수)
		// while (반복 조건)
		// 1234..몇까지 더해야 1000넘나요?
		// 몇ㄲㅏ지더해야 10이상?

		int b = 0;
		int step = 0;
		while (b < 10) {
			b += step;
			if (b >= 10)
				break;
			step++;
		}
//정리
		// 1번 실행. b = 0, step = 0 , step -> 1로 바뀜
		// 2번 실행. b = 1, step = 1 , step -> 2로 바뀜
		// 3번 . b = 3, step = 2 , step -> 3로 바뀜
		// 4번 . b = 6, step = 3 , step -> 4
		// 5번 . b = 10, step = 4, step -> 5로 바뀜
		// 6번 . b = 10이여서 while 문이 수행되지 않음. 이때, step = ? 5

		System.out.println(b);
		System.out.println(step); // 하나가 더해진 상태로 빠져나왓기 때문에 그걸빼줌
		// 몇까지 더해야 50이넘나요? 10

		System.out.println("--------");

		// 입력
		// 0넣으면 stop == 0이 아니면 계속 동작

		int c = 1;

		while (c != 0) {
			System.out.println("f : ");
			c = k.nextInt();
		}
		while (true) {
			System.out.println("c : ");
			c = k.nextInt();
			if (c == 0) {
				break;
			}
		}
		int aaa = 0;
		while (true) {
			System.out.println(aaa);
			if (aaa == 10) {
				break;
			}
			aaa++;
		}
		// 몇까지 더해야 500이넘나?
		int d = 0;
		int ii = 1;
		while (true) {
			d += ii;
			ii++;
			if (d >= 500) {
				break;
			}
		}
		System.out.println(ii - 1);

		// do - while
		// 조건 여부와 상관없이 한번은 실행 보장
		int kk = 0;
		int ll = 0;
		do {
			kk += 2;
			ll++;
		} while (kk < -100);

		System.out.println(kk);
		System.out.println(ll);
	}
}
````
# Test
````
import java.util.Random;
import java.util.Scanner;

import com.sun.source.tree.WhileLoopTree;

public class RSMain4_Test {
	public static void main(String[] args) {

		// 컴퓨터 0~3사이의 랜덤 값 // 4는 갯수표시
		Random r = new Random();
		Scanner k = new Scanner(System.in);
		int com = r.nextInt(4); // 0에서 3까지.

		int myNum = 5; // 컴퓨터 숫자 피해서 선언

		// 내가 입력한게 컴 숫자랑 일치할때까지 반복 (맞추면 끝)/같을때브레이크

		while (com != myNum) {
			com = r.nextInt(); // 랜덤 다음의 정수 다시셋팅
			System.out.println(com); // 개발자 확인용
			System.out.println("숫자를 입력하세요");
			myNum = k.nextInt();
		}
		/*
		while (true) {
			System.out.println(com); //개발자 확인용
			System.out.println("숫자를 입력하세요");
			myNum = k.nextInt();	
			if (com == myNum) {
				break;
			}
		}
		*/
                System.out.println("정답!");

		// 1 .홀짝 - 텀마다 다시

		// 2. 업다운게임 - 고정
	}
}
````
# continue
````
import java.util.Scanner;

public class RSMain5 {
	public static void main(String[] args) {

		// break /현재 위치에서 가장 가까운 switch문 또는 반복문 탈출
		// continue/ 현재 수행 건너뛰고 증감식으로넘어감(다음반복을진행)

		for (int i = 1; i < 11; i++) {

			if (i % 2 == 1) {
				continue;
			}
			System.out.println(i);
		}
		// 레이블(기능은 좋음, 사람들이 안씀)
		Scanner k = new Scanner(System.in);
		int ans = 0;
		// for 문 3번 - 4, 3번써야 탈출
		aaa: for (int i = 0; i < 3; i++) {

			bbb: while (true) {

				System.out.println("정답은 ?");
				ans = k.nextInt(); // 입력받기
				switch (ans) {
				case 1:
					System.out.println("1번");
					break;
				case 2:
					System.out.println("2번");
					break;
				case 3:
					System.out.println("3번");
					break;
				case 4:
					System.out.println("4번. 종료");
					// break bbb; while 문 탈출인데 for문 때문에 3번 종료해야됨
					break aaa; // for문 종료
				default:
					System.out.println("입력 오류");
					break;
				}
				// if(ans == 4) break;

			} // switch case가 끝나는곳
		}
	}
}
````
# Test2
````
import java.util.Scanner;

public class RSMain5_Test {
	public static void main(String[] args) {

		// IF
		/*
		 * 1.상품등록 2. 상품검색 3. 상품삭제 4. 종료
		 * 
		 * 몇번? : (사용자가 여기 입력)
		 * 
		 * 1번 입력하면 '등록합니다' 출력, 2번이면 '검색합니다'
		 * 
		 * 3번 입력하면 '삭제합니다' 출력, 4번 프로그램종료
		 * 
		 * 그 외 번호 입력시 '입력 오류' 출력
		 */
		while (true) {
			Scanner k = new Scanner(System.in);
			System.out.println("1.상품등록 2. 상품검색 3. 상품삭제 4. 종료");
			System.out.println("몇 번? : ");
			int num = k.nextInt();
			
			switch (num) {
			case 1:
				System.out.println("1.상품등록");
				break;
			case 2:
				System.out.println("2.상품검색");
				break;
			case 3:
				System.out.println("3.상품삭제");
				break;
			case 4:
				System.out.println("4.종료");
				break;
			default:
				break;
			}		
                        System.out.println("------------");
						
/*
			if (num == 1) {
				System.out.println("등록합니다");
			} else if (num == 2) {
				System.out.println("검색합니다");
				System.out.println("품명 : ");
				k.next();
			} else if (num == 3) {
				System.out.println("삭제합니다");
			} else if (num == 4) {
				System.out.println("프로그램종료");
				break;
			} else {
				System.out.println("입력 오류");
			}
*/
````

# 구구단
* 가로출력
````
import java.util.Iterator;

public class RS_Practice {
	public static void main(String[] args) {

		//

		// 2중 for문 사용 구구단 (연습_세로)

		for (int dan = 2; dan < 10; dan++) {
			System.out.printf("%d단\n", dan);
			for (int j = 1; j < 10; j++) {
				System.out.printf("%d x %d = %d\n", dan, j, dan * j);
			}
			System.out.println();
		}

		// 저건데 (가로로)
		for (int i = 1; i < 10; i++) {
			for (int j = 2; j < 10; j++) {
				System.out.printf("%d x %d = %d\t", j, i, i * j);
			}
			System.out.println();
		}
	}
}
````
# 달력 
* 세로출력
* 이중 for문 switch case로 값 조절 or if문 사용
````
import java.util.Iterator;

public class RS_Practice2 {
	public static void main(String[] args) {
		int dayMax = 0;
		for (int month = 1; month <= 12; month++) {
			switch (month) {
			case 1, 3, 5, 7, 8, 10, 12:
				dayMax = 31;
				break;
			case 4, 6, 9, 11:
				dayMax = 30;
				break;
			case 2:
				dayMax = 28;
				break;
			}

			for (int day = 1; day <= dayMax; day++) {
				System.out.printf("%d월 %d일\n", month, day);
			}
		}

//세로
		for (int day = 1; day < 32; day++) {
			for (int month = 1; month < 13; month++) {
				if ((month == 2 && day > 28) || 
						((month == 4 || month == 6 || month == 9 || month == 11) && day > 30)) {
					System.out.print("\t\t|");
					continue;
				}
				System.out.printf("  %d월 %d일 \t|", month, day);
			}
			System.out.println();

		}
//첫번째 day= 1, month = 1, 

/*
  	for (int day = 1; day < 32; day++) {
		for (int month = 1; month < 13; month++) {
			switch (month) {
			case 2: {
				if (day > 28) {
					System.out.println("\t");
				continue;	
				}
			}
			case 4, 6, 9, 11: {
				if (day > 30) {
					System.out.println("\t");
				continue;	
				}
			}
			default;
			}
			System.out.printf(" %d월 %d일\t", month, day);
		}
		System.out.println();
	}
*/				
    }
}
````
