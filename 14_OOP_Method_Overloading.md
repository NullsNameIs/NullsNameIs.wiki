2021.09.17

# 오버로딩
````
public class Cal {
	public static void add(int a, int b) {
		System.out.println(a + b);
	}
	public static void add(int a, int b, int c) {
		System.out.println(a + b + c);
	}
	public static void add(int a, int b, int c, int d) {
		System.out.println(a + b + c + d);
	}
	public static void add(double a, double b) {
		System.out.println(a + b);
	}
	public static void add(double a, double b, double c) {
		System.out.println(a + b + c);
	}
	// 배열
	public static void add_free(int... a) {
		System.out.println(a);

		int hab = 0; 
		for (int i = 0; i < a.length; i++) {
			hab += a[i];
		}
		System.out.println("총합 : " + hab);
	}
	public static void gob_free(int... a) {
		int gob = 1;
		for (int i = 1; i < a.length; i++) {
			gob *= a[i];
		}
		System.out.println("총곱 : " + gob);
	}
}
````
# 합 출력
* 정수 넣으면 합 출력
* 정수를 몇개 넣든 다 더해주는 메소드 
> Cal.add_free( , , ,... );

````
public class MOMain {
	public static void main(String[] args) {
		Cal c = new Cal();
		c.add(10, 20);
		// 정수 2개 넣으면 합 출력
		Cal.add(10, 20);
		System.out.println("---------------");

		// 정수 3개 넣으면 합을 출려해주는
		Cal.add(10, 20, 30);

		// 정수 4개 넣으면 합
		Cal.add(10, 20, 30, 40);
		// 실수 2개 넣으면 합 출력
		Cal.add(1.5, 1.5);
		// 실수 3개 넣으면 합 출력
		Cal.add(0.1, 0.2, 0.3);

		// 정수를 몇개 넣든 다 더해주는 메소드
		Cal.add_free(1, 2, 3, 4, 5);
	}
}
````