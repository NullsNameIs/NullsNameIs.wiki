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