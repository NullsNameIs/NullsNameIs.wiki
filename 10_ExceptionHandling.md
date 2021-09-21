21.09.14

* 0으로 나눌 수 없음 > 오류발생 > try catch 사용

1. 에러 error : 자바 문법 안맞는거 컴파일 못함, 프로그램 완성 안됨, 개발자 잘못 경고 warning : 뒷정리 덜햇거나 사용하지않는자원.. 개발자 잘못
2. 예외처리* exception handling 예외 exception : 프로그램은 정상 작동 실행할 때 발생하는 예외상황 때문에 정상적인
3. 실행이 안되는거 개발자 잘못 x , 대비책 세워두기.

````
import java.util.Scanner;

public class EHMain {
	public static void main(String[] args) {
		Scanner k = new Scanner(System.in);
		while (true) {

			System.out.println("x : ");
			int x = k.nextInt();
			System.out.println("y : ");
			int y = k.nextInt();
			try {
				System.out.println(x / y);
			} catch (Exception e) {
				System.out.println("0으로 나눌 수 없어요");
				// e.printStackTrace();                       //개발자 확인용
			}
		}
	}
	public static void test() {
		int a = 1;
		int b = 0;
		int c = a / b;
	}
}
````