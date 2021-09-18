# 연산자

* import 단축키 : ctrl + shift + o

1. 대입 연산자 : = 오른쪽껄 왼쪽에 담았다. // 같다 : ==
2. 산술 연산자 : + - x / %
3. 증감 연산자 : +=, -=, *=, /=, %=
4. 전위 후위 연산자
x++; // 1증가 , x--; // 1감소

````
import java.util.Scanner;

public class Operator {
	public static void main(String[] args) {
		Scanner keyboard = new Scanner(System.in);
		int x = 10;		
		System.out.println("y값 :");
		int y = keyboard.nextInt();
		// System.out.println(y);
		/*
		 * int hab = x + y; int cha = x - y; int gob = x * y; int mok = x / y;
		 * 
		 * int p = x % y;
		 * 
		 * System.out.println(hab); System.out.println(cha); System.out.println(gob);
		 * System.out.println(mok);
		 * 
		 * System.out.println(p);
		 */
		System.out.println("-----------");
		System.out.println(x);
		x = x + 1; // x에 x + 1을 담음 = 11
		System.out.println(x);
		x += 1; // x = x + 1;
		System.out.println(x);
		x -= 2; // x = x -2;
		System.out.println(x);
		x *= 2; // x = x * 2;
		System.out.println(x);
		x /= 2; // x = x / 2;
		System.out.println(x);
		System.out.println(x);
	}
}
````
# 비교 연산

* 논리(비교) 연산자 : 결과로 boolean 나오는거 (참/거짓) : >(초과), < (미만) , >=(이상), <=(이하), ==(같다), !=(다르다)

* 결합 연산자(논리 연산자 여러개 묶는거)
 
1. 숫자 7 특수문자  &&(AND) : A && B : A랑 B를 모두 만족하면 true

2. 특수문자 ||(OR) : A || B: A나 B를 만족하면 true  / (XOR) : A ^ B : A나 B 둘 중 하나만 만족해야 true

* 단항 연산자 : ! (NOT) : !A : A의 결과를 반대로

* 짝수 a % 2 == 0 홀수 a % 2 == 1

````
public class Operator2 {
	public static void main(String[] args) {
		int x = 10;
		int y = 20;
		boolean a = x > y;
		System.out.println(a);
		System.out.println("--------------");

		// x가 5보다 크고, y가 10보다 작나?
		boolean b = x > 5 && y < 10;
		System.out.println(b);

		// x가 5보다 크거나, y가 10보다 작나?
		boolean c = x > 5 || y < 10;
		System.out.println(c);

		// x가 y랑 같거나, x는 0 이 아니니?
		boolean d = x == y || x != 0;
		System.out.println("---------------");


		// 놀이기구를 타도 되는지 안되는지 체크하는 프로그램 // 키, 나이

		int height = 180;
		int age = 30;

		// 나이가 10살 이상이고, 키가 200 넘으면 타도 됨
		boolean ok = age >= 10 && height > 200;

		// 키가 200 넘고, 나이가 10살 이상이면 타도됨.
		boolean ok2 = height > 200 && age >= 10;

		// 확률이 낮은것을 앞으로 배치하면 연산 횟수를 줄일 수 있다.
		System.out.println(ok + " " + ok2);

		// 나이가 10살 이상이거나, 키가 200 넘으면 타도 됨
		// boolean okk = age >= 10 || height > 200;
		// 확률이 높은걸 앞으로 배치
		boolean okk = height > 200 || age >= 10;

		System.out.println(okk);
		height = 220;

		// 키가 200이 넘으면 타면 안됨
		boolean ok3 = !(height > 200);
		System.out.println(ok3);

		System.out.println("--------------");
		// 삼항 연산자 - 그거 아님 이거

		// 조건식 ? 조건 만족시 값(true) : 조건 불만족시 값(false)

		// 나이가 8살이 넘으면 Welcome, 안넘으면 Go home
		String msg = age > 8 ? "Welcome" : "Go Home";
		System.out.println(msg);

		// 입장료
		// 키가 200 넘거나 나이 20 이상이면 10000원, 아니면 5000원
		int ticket = height > 200 || age >= 20 ? 10000 : 5000;
		System.out.println(ticket);

		// 할인
		// 나이가 짝수면 1000원, 아니면 500원
		int dc = age % 2 == 0 ? 1000 : 500;
		System.out.println(dc);

		// 총요금 구하기
		// 입장료 - 할인

		int price = ticket - dc;

		System.out.println("입장료 : " + ticket);
		System.out.println("할인금액 : " + dc);
		System.out.println("당신의 입장료는 " + price + "입니다.");

		int total = ticket - dc;
		System.out.println("입장료 : " + ticket);
		System.out.println("할인 : " + dc);
		System.out.println("총 요금 : " + total);
	}
}
````

# 입, 출력

* 숫자 4개를 하나씩 입력 ex) 입력1 =
* 사용자가 숫자 하나 입력 ex) 입력2 = x ... 2개 더
* 총 합 = 입력값1 + 입력값2 + 입력값3 + 입력값4
* int a, b, c, d, result;

````
import java.util.Scanner;

public class Problem01 {
	public static void main(String[] args) {
		/*
		 * Scanner vvv = new Scanner(System.in); 
		 * a = vvv.nextInt(); 
		 * b = vvv.nextInt(); 
		 * c = vvv.nextInt(); 
		 * d = vvv.nextInt(); 
		 * 
		 * System.out.println(a + b + c + d);
		 * 
		 * System.out.println("첫 번째 숫자를 입력하세요 : "); 
		 * a = vvv.nextInt();
		 * 
		 * System.out.println("두 번째 숫자를 입력하세요 : "); 
		 * b = vvv.nextInt();
		 * 
		 * System.out.println("네 번째 숫자를 입력하세요 : "); 
		 * c = vvv.nextInt();
		 * 
		 * System.out.println("네 번째 숫자를 입력하세요 : "); 
		 * d = vvv.nextInt();
		 * 
		 * result = a + b + c + d; System.out.println("합계: " + result);
		 * System.out.println("상세 결과: " + a + " + " + b + " + " + c + " + " + d + " = "
		 * + result);
		 * 
		 * System.out.printf("상세 결과: %d + %d + %d + %d = %d", a,b,c,d,result);
		 * 
		 */	
	
		Scanner vvv = new Scanner(System.in);
		// 입력 1, 2 = int , 입력 3, 4 = double , result =double 로 5개 출력
		
		int a = vvv.nextInt();
		int b = vvv.nextInt();
		double c = vvv.nextDouble();
		double d = vvv.nextDouble();
		double result = a+b+c+d;
	
		System.out.println(a);
		System.out.println(b);
		System.out.println(c);
		System.out.println(d);
		System.out.println(result);
	}
}
````