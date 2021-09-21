21.09.14

# 함수
* 관련잇는 작업을 한데 묶어 정의해놓고 필요할때 불러씀
* 함수(기능 = 메서드) 정의
```` 
	public static void 함수명(){
	    내용
	}
````
1.  함수의 인자(argument), 매개변수(parameter) : 함수 수행에 필요한 것들 /
  	public static void 함수명 (자료형 변수명, 자료형 변수명, ... (parameter)){
  	}
  	
2. 함수명(2) --> 숫자 2가 인자(argument) : 실제 그 값

````
public class FMain {
	/*
	 * public static int plus3minus2(int a, int b, int c, int d, int e) { int result
	 * = a + b + c - d- e;
	 * 
	 * return result; }
	 */

	public static void info(String name, int age) {
		System.out.println(name);

		System.out.println(age);
		// int value = plus3minus2(1, 2, 3, 4, 5);
	}

	public static void pushUp(int cnt) {
		System.out.println("엎드려");

		System.out.println("----------------");

		for (int i = 0; i < cnt; i++) { // 0,1,2 3번
			System.out.println("팔 굽혀");
			System.out.println("팔 펴");
		}
	}

	public static void sport(String what) {
		System.out.println("창고가서(공가지러)");

		if (what.equals("농구")) { // !()
			System.out.println("농구공가지고 강당가");
		} else if (what.equals("축구")) {
			System.out.println("축구공가지고 운동장가");
		}

		System.out.println("체육시간끝나면 공은 제자리에");

	}

	public static void main(String[] args) {
		info("혜수", 27);

		System.out.println("-----------");
		sport("축구");

		pushUp(3); // 여기 쓴 숫자 3이 인자 (argument)

		System.out.println("-----------");
		sport("농구");
		// Test
		// 농구 축구 입력에 따라 다른처리
		// sca xxxxx arg에 글자를 적기
		// 창고가서(공가지러)

		// 농구공가지고 강당가
		// 축구공가지고 운동장나가

		// 체육시간끝나면 공은 제자리에

		System.out.println("-----------");
		pushUp(2);
		sport("축구");

		System.out.println("-----------");
		// add(1,2); 1,2 넣어서 부름.

		System.out.println(add(1, 2));
	}
	/*
	 * public static void add(int a, int b) { System.out.println(a+b);
	 */
	public static int add(int a, int b) {
		return a + b;
	}
}
````