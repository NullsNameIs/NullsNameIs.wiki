21.09.14

# 함수
* 관련잇는 작업을 한데 묶어 정의해놓고 필요할때 불러씀
* 함수(기능 = 메서드) 정의
```` 
  	public static void 함수명 (자료형 변수명, 자료형 변수명, ... (parameter)){
        내용
  	}
````

1.  함수의 인자(argument), 매개변수(parameter) : 함수 수행에 필요한 것들 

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
# 함수 출력
````
import java.util.Scanner;

public class FMain2 {
	public static void getSalary(int month) {
		System.out.println("연봉 : " + (month * 12));
	}
	// 월급을 넣으면 연봉을 구해주는 함수
	public static int getSalary2(int month) {
		// int salary = month * 12;
		// return salary;
		return month * 12;
	}
	// 상품가격을 넣으면 부가세를 구해주는 함수
	public static int getVat(int price) {
		/*
		 * int vat = price /10; return vat;
		 */
		return price / 10;
	}
	// 상품가격을 넣으면 부가세를 출력해주는 함수
	public static void getVat2(int price) {
		System.out.println(price * 0.1);
	}

	/*
	 * public static double price(double plus) { double vat = plus * 0.1; return
	 * vat;
	 * 
	 * public static void price2(double plus) { System.out.println("상품가격 : " + (plus
	 * * 0.1)); }
	 */

//Test
	// 1.중간 기말 점수를 넣으면 평균 구해주는return 함수/ scann으로 중간기말입력

	/* double avg = mid + finale / 2; */

	public static int getAvg(int mid, int last) {

		return (mid + last) / 2;
	}
	// 2.나이를 넣으면 인사말을 출력해주는 함수 메서드 만들기 /scann 나이입력
	// 10대 : 안녕
	// 20대 : 안녕하세요
	// 그 이상 : 안녕하십니까

	// 숫자 2개를 넣으면 더 큰 숫자를 구해주는 함수
	// 10, 20
	public static int getBigger(int a, int b) {
//		if (a < b) {
//			return b;
//		} else {
//			return a; // return 특징 때문에 else가 필요없음
		// 삼항식 -> (조건) ? (true):(false);
//		int c = 5;
//		int result = a < b ? b : (a < c ? c : a);
		return (a < b) ? b : a; // 삼항식
	}
	public static void say(int age) {// 나이를 넣으면

		// age>=30 안녕하십니까, age>=20안녕하세요 , 10안녕
		if (age >= 10 && age < 20) {
			System.out.println("안녕");
		} else if (age >= 20 && age < 30) {
			System.out.println("안녕하세요");
		} else if (age >= 30)
			System.out.println("안녕하십니까");
	}
	public static String makeFullName(String name) {
		String result = "신" + name;

		return result;
	}
	public static void main(String[] args) {
		// String fullName = makeFullName("혜수");
		// System.out.println(fullName);
		getSalary(100);
		System.out.println("-------------");
		System.out.println(getSalary2(200));
		System.out.println("-------------");
		getVat(1000);

		Scanner k = new Scanner(System.in);

		System.out.println("중간점수 : ");
		int mid = k.nextInt();
		System.out.println("기말점수 : ");
		int last = k.nextInt();

		System.out.println(getAvg(mid, last));

		Scanner k2 = new Scanner(System.in);
		System.out.println("나이대 입력 : ");
		int age = k2.nextInt();

		say(age); // 10 >age

		System.out.println(getBigger(10, 20));
	}
}
````