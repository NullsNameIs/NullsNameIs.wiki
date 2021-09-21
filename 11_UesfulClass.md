21.09.15

# 삼항식
````
public class AA {

	// 월급을 넣으면 연봉을 구해서 '출력'해주는 함수를 만들기
	// 월급*12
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
Test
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
//			if (a < b) {
//				return b;
//			} else {
//				return a; // return 특징 때문에 else가 필요없음
		// 삼항식 -> (조건) ? (true):(false);
//			int c = 5;
//			int result = a < b ? b : (a < c ? c : a);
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
}
````