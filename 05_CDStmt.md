21.09.06
# 조건식 if

Conditional Statement (조건문 if)
````
	// if(조건식){
//		조건이 참일때 실행 될 문장
	// }
````

# if-else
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


````
public class CDmain2 {
	public static void main(String[] args) {
		if (true) {
		System.out.println("ok");
		}
		System.out.println("ok");
		if (false) {
			System.out.println("ok2");
		}
		int a = 9;
		if (a % 2 == 0) {
			System.out.println(a + "는 짝수다");
			System.out.println(a + "는 2의 배수다");
		}
		if (a % 3 == 0) {
			System.out.println(a + "는 3의 배수다");
		}
		if (a % 4 == 0) {
			System.out.println(a + "는 4의 배수다");
		}
	}
}
````
# if, else if, else
````
public class CDMain3 {
	public static void main(String[] args) {

// if, else if, else (여러 조건 중 하나만)

		int age = 12;	
//1. 나이가 20살이면 "어서오세요"
//2. 15 <= 나이 < 20 이면 "더 크면 오세요"
//3. 10 <= 나이 < 15 면 "나가"
//4. 나머지는 "귀엽네"

		if (age >= 20) {
			System.out.println("어서오세요");
		} else {
			if (age >= 15) {
				System.out.println("더크면오세요");
			} else {
				if (age >= 10) {
					System.out.println("나가");
				} else {
					System.out.println("귀엽네");
				}
			}
		}
		System.out.println("---------------");

		if (age >= 20) {
			System.out.println("어서오세요");
		} else if (age >= 15) {
			System.out.println("더크면와라");
		} else if (age >= 10) {
			System.out.println("나가");
		} else {
			System.out.println("귀엽네");
		}
		System.out.println("------------------");
		
		//Test
		int height = 120;
		
		if (height >= 150) {
			System.out.println("welcome");
		}else if (height >= 130) {
			System.out.println("welcome friend");
			
		}else if (height >= 100) {
			System.out.println("welcome boy");
		}else {
			System.out.println("get out");
		}	
	}
}
````

# 다중 if

````
public class CDMain4 {
	public static void main(String[] args) {

		int a = 5;

// if, else if (여러개 조건 중 하나만)

		// 1. 5배수 조건 "a는 5의 배수" 출력
		// 2. 2배수 조건 "a는 2의 배수" 출력
		// 3. 4배수 조건 "a는 4의 배수" 출력
		// 나머지는 해당 없음

		/*
		 * if (a % 5 == 0) { System.out.println("a는 5의 배수"); } else if (a % 2 == 0) {
		 * System.out.println("a는 2의 배수"); } else if (a % 4 == 0) {
		 * System.out.println("a는 4의 배수"); } else { System.out.println("해당 없음"); }
		 */
		// 1. 사용자가 a라는 값을 입력했을 때, a의 값이 몇의 배수인지

		if (a % 5 == 0) {
			System.out.println(a + "는 5의 배수");
		} else if (a % 2 == 0) {
			System.out.println(a + "는 2의 배수");
		} else if (a % 4 == 0) {
			System.out.println(a + "는 4의 배수");
		} else {
			System.out.println("해당 없음");
		}
		System.out.println("------------");

		// 다중 if문
		if (a % 2 == 0) {
			System.out.println("a는 2의 배수");
		}
		if (a % 4 == 0) {
			System.out.println("a는 4의 배수");
		}
		// 중첩 if문 : 두 조건이 모두 참 일때 모두 실행
		// 첫번째 if문이 참일때 실행

		int b = 10;

		if (b % 2 == 0) {
			System.out.println(b + "는 2배수");

			if (b % 5 == 0) {
				System.out.println(b + "는 5배수");
			}
		}
		int c = 12;

		if (c % 3 == 0) {
			System.out.println(c + "는 3배수");

			if (c % 4 == 0) {
				System.out.println(c + "는 4배수");
			} else {
				System.out.println("3배수라 첫문장은 실행됐지만 4배수는 아님");
			}

		} else {
			System.out.println("c에 4가 있지만 중첩이라 안에꺼 실행 안됨");
		}
	}
}
````
# Switch case

* 중첩 if문 : 두 조건이 모두 참 일때 모두 실행
* 첫번째 if문이 참일때 실행

````
public class CDMain4 {
	public static void main(String[] args) {
		int a = 5;

// if, else if (여러개 조건 중 하나만)
		// 1. 5배수 조건 "a는 5의 배수" 출력
		// 2. 2배수 조건 "a는 2의 배수" 출력
		// 3. 4배수 조건 "a는 4의 배수" 출력
		// 나머지는 해당 없음
		/*
		 * if (a % 5 == 0) { System.out.println("a는 5의 배수"); } else if (a % 2 == 0) {
		 * System.out.println("a는 2의 배수"); } else if (a % 4 == 0) {
		 * System.out.println("a는 4의 배수"); } else { System.out.println("해당 없음"); }
		 */
		// 1. 사용자가 a라는 값을 입력했을 때, a의 값이 몇의 배수인지

		if (a % 5 == 0) {
			System.out.println(a + "는 5의 배수");
		} else if (a % 2 == 0) {
			System.out.println(a + "는 2의 배수");
		} else if (a % 4 == 0) {
			System.out.println(a + "는 4의 배수");
		} else {
			System.out.println("해당 없음");
		}
		System.out.println("------------");

		// 다중 if문
		if (a % 2 == 0) {
			System.out.println("a는 2의 배수");
		}
		if (a % 4 == 0) {
			System.out.println("a는 4의 배수");
		}
	
		int b = 10;

		if (b % 2 == 0) {
			System.out.println(b + "는 2배수");

			if (b % 5 == 0) {
				System.out.println(b + "는 5배수");
			}
		}
		int c = 12;

		if (c % 3 == 0) {
			System.out.println(c + "는 3배수");

			if (c % 4 == 0) {
				System.out.println(c + "는 4배수");
			} else {
				System.out.println("3배수라 첫문장은 실행됐지만 4배수는 아님");
			}

		} else {
			System.out.println("c에 4가 있지만 중첩이라 안에꺼 실행 안됨");
		}
	}
}
````
# 연산(+, -, *, /) 출력

* String + ? = String
* String total = x + opeator(+) + y;

````
import java.util.Scanner;

public class ex11 {
	public static void main(String[] args) {
		Scanner k = new Scanner(System.in);
	
		// 3개의 값을 입력받아(x, y, operator)
		// operator에 따른 x, y의 연산 결과를 출력하세요(operator는 합, 차, 곱, 나)
		
		System.out.println();
		int x = k.nextInt();
		System.out.println();
		String operator = k.next();  
		System.out.println();
		int y = k.nextInt();
		int total = 0;
	
		if (operator.equals("합")) {
			total = x + y;
			System.out.println(x + " + " + y + " = " + x + y);
		}else if (operator.equals("차")) {
			total = x - y;
			System.out.println(x + " - " + y + " = " + total);
		}else if (operator.equals("곱")) {
			total = x * y;
			System.out.println(x + " * " + y + " = " + total);
		}else if (operator.equals("나")) {
			total = x / y;
			System.out.println(x + " / " + y + " = " + total);	
		}
	} 			
}
````
# Random
````
import java.util.Random;
import java.util.Scanner;

public class NGame {
	public static void main(String[] args) {

		// Number Game (Up Down) 
		Scanner k = new Scanner(System.in);
		Random r = new Random();

		// 랜덤 숫자 뽑기
		int conNum = r.nextInt(3) + 1; // 3개중에 랜덤, 0부터 시작
		System.out.println(conNum); // 컴퓨터가 뽑은 랜덤 숫자(개발자 확인용)

		// 사용자가 대답
		System.out.println("Num : ");
		int myNum = k.nextInt();

		// 판정
		if (conNum == myNum) {
			System.out.println("Correct");
		} else if (conNum < myNum) {
			System.out.println("Down");
		} else if (conNum > myNum) {
			System.out.println("Up");
		}
	}
}
````
# 무한반복 While 
````
import java.util.Random;
import java.util.Scanner;

public class NGame2 {
	public static void main(String[] args) {
                Scanner k = new Scanner(System.in);
                Random r = new Random();

		// 랜덤 숫자 뽑기
		int conNum = r.nextInt(99) + 1;
		System.out.println(conNum); // 컴퓨터가 뽑은 랜덤 숫자(개발자 확인용)

		// 언제 끝? -> 맞추면
		// 몇 번 시도에 정답을 맞췄는지 안내
		// ex) oo번 만에 정답!
		// @1~100이 아닌 숫자를 입력하면 어쩔건지?
		int turn = 0;
		while (true) {
			turn++;

			// 사용자가 대답
			System.out.println("Num(1~100) : ");
			int myNum = k.nextInt();

			// if (myNum > 100 || myNum <= 0) {
			// System.out.printf("입력 오류, 범위를 확인하세요");
			// continue;

			// 판정
			if (conNum == myNum) {
				System.out.printf("Correct you tried %d times", turn);
				break;
			} else if (myNum > 100 || myNum <= 0) {
				System.out.println("입력 오류, 범위를 확인하세요");
			} else if (conNum < myNum) {
				System.out.println("Down");
			} else {
				System.out.println("up");
				turn++;
			}
		}
	}
}
````

# Test 
* 등급 산정, 평점 구하기
````
import java.util.Scanner;

public class Test_Avg {
	public static void main(String[] args) {

		// 성적 평균점수 등급

		// 입력 받기 중간 기말, 평점 구하기

		// 90점 이상 A (훌륭합니다)
		// 90점 이상 B (대단합니다)
		// 90점 이상 C (조금 더 노력해)
		// 90점 이상 D (공부좀해)
		// 나머지 F (그래.)
		// ctrl + shift + +,- 요

		Scanner k = new Scanner(System.in);

		System.out.println("중간점수 : ");
		double mid = k.nextDouble();
		System.out.println("기말점수:");
		double last = k.nextDouble();

		System.out.printf("중간점수 : %.1f 기말점수 : %.1f", mid, last);
//평점 구하기
		double avg = (mid + last) / 2;

		System.out.println("평점:" + avg);
		if (avg >= 90) {

			System.out.println("등급:A");

		} else if (avg >= 80) {

			System.out.println("등급:B");
		} else if (avg >= 70) {

			System.out.println("등급:C");
		} else if (avg >= 60) {

			System.out.println("등급:D");
		} else {

			System.out.println("등급:F");
		}
	}
}
````
# Test1-2
````
import java.util.Scanner;

public class Test_Avg2 {
	public static void main(String[] args) {

		Scanner k = new Scanner(System.in);

		System.out.println("중간점수:");
		double mid = k.nextDouble();
		System.out.println("기말점수:");
		double last = k.nextDouble();

//평점 구하기
		double avg = (mid + last) / 2;

		System.out.println("평점:" + avg);
		String grade = "F";

		if (avg >= 90) {
			grade = "A";
			System.out.println("등급: " + grade);
		} else if (avg >= 80) {
			grade = "B";
			System.out.println("등급: " + grade);
		} else if (avg >= 70) {
			grade = "C";
			System.out.println("등급: " + grade);
		} else if (avg >= 60) {
			grade = "D";
			System.out.println("등급: " + grade);
		} else {
			grade = "F";
			System.out.println("등급: " + grade);
		}
		System.out.println("평점:" + avg);
		System.out.println("등급:" + grade);
	}
}
````
# Test - MoneyProgram
````
import java.util.Scanner;

public class Test_ChangeMoney {
	public static void main(String[] args) {

		// 잔돈 계산 해주는 프로그램

		// 이렇게 입력하면
		// 137894

		// 5만원 : 2장
		// 1만원 : 3장
		// 5천원 : 1장
		// 1천원 : 2장
		// 500원 : 1개
		// 100원 : 3개
		// 50원 : 1개
		// 10원 : 4개
		// 1원 단위: 잔돈 불가 금액 : 4원

		Scanner k = new Scanner(System.in);
		// 137894
		System.out.println("거스름돈 계산");
		int myMoney = k.nextInt();

		if (myMoney >= 50000) {
			int fw = myMoney / 50000;
			System.out.println("5만원권 : " + fw + "장");
			myMoney %= 50000;// myMoney = myMoney % 50000; // --> 34894 원
		}
		if (myMoney >= 10000) {
			int ow = myMoney / 10000;
			System.out.println("1만원권 : " + ow + "장");
			myMoney %= 50000;// 7894원
		}
		if (myMoney >= 5000) {
			int ffw = myMoney / 5000;
			System.out.println("5천원권 : " + ffw + "장");
			myMoney %= 5000;// 2894원
		}
		if (myMoney >= 1000) {
			int oow = myMoney / 1000;
			System.out.println("1천원권 : " + oow + "장");
			myMoney %= 1000;// 894원
		}
		if (myMoney >= 500) {
			int ooow = myMoney / 500;
			System.out.println("500원 : " + ooow + "개");
			myMoney %= 500;// 394원
		}
		if (myMoney >= 100) {
			int oooow = myMoney / 100;
			System.out.println("100원 : " + oooow + "개");
			myMoney %= 500;// 94원
		}
		if (myMoney >= 50) {
			int ooooow = myMoney / 50;
			System.out.println("50원 : " + ooooow + "개");
			myMoney %= 50;// 44원
		}
		if (myMoney >= 10) {
			int oooooow = myMoney / 10;
			System.out.println("10원 : " + oooooow + "개");
			myMoney %= 10;// 4원
		}
	}
}
````
# Test - MoneyProgram 2
````
import java.util.Scanner;

public class Test_ChangeMoney2 {
	public static void main(String[] args) {
		Scanner k = new Scanner(System.in);
		// 137894
		System.out.println("거스름돈 계산");
		int myMoney = k.nextInt();
		int count = 0;

		if (myMoney >= 50000) {
			count = myMoney / 50000;
			System.out.println("5만원권 : " + count + "장");
			myMoney %= 50000;// myMoney = myMoney % 50000; // --> 34894 원
		}
		if (myMoney >= 10000) {
			count = myMoney / 10000;
			System.out.println("1만원권 : " + count + "장");
			myMoney %= 50000;// 7894원
		}
		if (myMoney >= 5000) {
			count = myMoney / 5000;
			System.out.println("5천원권 : " + count + "장");
			myMoney %= 5000;// 2894원
		}
		if (myMoney >= 1000) {
			count = myMoney / 1000;
			System.out.println("1천원권 : " + count + "장");
			myMoney %= 1000;// 894원
		}
		if (myMoney >= 500) {
			count = myMoney / 500;
			System.out.println("500원 : " + count + "개");
			myMoney %= 500;// 394원
		}
		if (myMoney >= 100) {
			count = myMoney / 100;
			System.out.println("100원 : " + count + "개");
			myMoney %= 500;// 94원
		}
		if (myMoney >= 50) {
			count = myMoney / 50;
			System.out.println("50원 : " + count + "개");
			myMoney %= 50;// 44원
		}
		if (myMoney >= 10) {
			count = myMoney / 10;
			System.out.println("10원 : " + count + "개");
			myMoney %= 10;// 4원
		}
	}
}
````
# Test_login
````
import java.util.Scanner;

public class Test_login {
	public static void main(String[] args) {

		Scanner k = new Scanner(System.in);

		// id.pw

		System.out.println("ID 입력:");
		String id = k.next();
		System.out.println("PW 입력:");
		String pw = k.next();

		// id-hs
		// pw-1004
		// id가 틀리면 "id"에러 출력
		// pw가 틀리면 "pw"에러 출력

		// 둘 다 맞으면 "로그인 성공"출력

		if (id.equals("hs")) {
			if (pw.equals("1004")) {
				System.out.println("로그인 성공");
			} else {
				System.out.println("pw 에러");
			}
		} else {
			System.out.println("id 에러");
		}
	}
}
````
# Test_홀짝
````
import java.util.Random;
import java.util.Scanner;

public class Test_OE {
	public static void main(String[] args) {

		// Odd Even - 홀짝 게임

		// 컴터 랜덤 숫자

		// 내가 입력 답
		// Test_Q 참고해서
		// 홀, 짝 or 1, 2 알아서

		// 판정
		// 만약 내가 홀인데 컴퓨터도 홀이면 정답.
		// 만약 내가 짝인데 컴퓨터도 짝이면 정답.
		// 만약 내가 짝인데 컴퓨터도 홀이면 오답.
		// 만약 내가 홀인데 컴퓨터도 짝이면 오답.
		Random r = new Random();
		Scanner k = new Scanner(System.in);

		int conNum = r.nextInt(2) + 1; // 1.2중
//		System.out.println(conNum); 
		int turn = 0; // 1.2중
		while (true) {
			conNum = r.nextInt(2) + 1;
			System.out.println(conNum);// 개발자확인용

			System.out.println("1.홀 2.짝");
			int num = k.nextInt();

			if (conNum % 2 == 1 && num % 2 == 1) {
				System.out.printf("Correct you tried %d times", turn);
				break;
			} else if (conNum % 2 == 0 && num % 2 == 0) {
				System.out.printf("Correct you tried %d times", turn);
				break;
			} else if (conNum % 2 == 1 && num % 2 == 0) {
				System.out.println("오답");
			} else if (conNum % 2 == 0 && num % 2 == 1) {
				System.out.println("오답");
			}
		}
	}
}
````
# Test_Q
````
import java.util.Scanner;

public class Test_Q {
	public static void main(String[] args) {

		// 문제

		Scanner k = new Scanner(System.in);

		System.out.println("어려워요 ?? ");

		System.out.println("가. 그렇다    나. 아니다");
		String ans = k.next();

		if (ans.equals("가")) {
			System.out.println("힘내세요");
		} else if (ans.equals("나")) {
			System.out.println("좋네요");
		} else {
			System.out.println("입력 오류");
		}

		System.out.println("--------------------------------");

		System.out.println("````````어려워요 ??");

		System.out.println("1. 그렇다\t\t2. 아니다");
		int ans2 = k.nextInt();

		if (ans2 == 1) {
			System.out.println("힘내세요");
		} else if (ans2 == 2) {
			System.out.println("좋네요");
		} else {
			System.out.println("입력 오류");
		}
		System.out.println("--------------------------------");
	}
}
````
# Test_SwitchCase
````
public class Test_SwitchCase {
	public static void main(String[] args) {

		// Test

		// 각월이 몇일까지잇는지알려주는프로그램
		// ex)1입력하면> "31일까지" 출력

		// 31)1,3,5,7,8,10,12
		// 30)4,6,9,11
		// 28)2

		int day = 5;
		switch (day) {
		case 1, 3, 5, 7, 8, 10, 12:
			System.out.println(31 + "일까지");
			break;
		case 4, 6, 9, 11:
			System.out.println(30 + "일까지");
			break;
		case 2:
			System.out.println(28 + "일까지");
			break;
		default:
			break;
		}
	}
}
````
# 파일 배포 
1. import 하기 (프로젝트 가져오기)
file > import > general > existing Projects into workspace

2. 소량의 파일만 가져가거나 단순히 볼때
workspace > project > src > .java파일(메모장열림)
		           또는 이클립스 프로젝트에 복사

3. jar파일 배포하기
file > export > java > runnable jar file > *배포 프로젝트 선택*

4. bat 파일 만들기 (jar파일 실행)

메모장을 열고 아래의 명령어를 작성한 후, 
'다른이름으로 저장'  에서 파일형식을 '모든파일'로 선택 후
파일명.bat로 저장

	>  경로가 같이 있는 경우
		java -jar 파일명.jar

	> 경로가 다른경우 jar파일의 경로를 기입
		java -jar (.jar경로)\파일명.jar
