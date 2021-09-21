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
# 클래스의 유용한 기능

* (s.equals( )); 문자의 비교시 equals 사용
* 문자열 분리, split : 나눠주는거, token : 잘라주는칼

````
import java.util.StringTokenizer;

public class UCMain {
	public static void main(String[] args) {
		String s = "안녕";
		String ss = new String("와우 곧 점심"); // 3번째 글자 빈칸

//		System.out.println(s = ss);
//		System.out.println(s.equals(sss)); //문자의 비교

		// ss의 두번째 글자 출력
		System.out.println(ss.charAt(1));
		// ss의 세번째 글자 출력
		System.out.println(ss.charAt(2));
		// ss의 전체 글자 수 출력
		System.out.println(ss.length());
		System.out.println("----------");

		// ss에서 '곧'이라는 글자가 몇 번째에 있나? =>3번째 // 컴퓨터 인덱스 카운트> 0123 곧 3번째
		System.out.println(ss.indexOf("곧"));
		// ss가 '와'로 시작하는가? =>t
		System.out.println(ss.startsWith("와"));
		// ss가 '음'으로 끝나는가? =>f
		System.out.println(ss.endsWith("음"));
		// ss가 '심'으로 끝나는가? =>t
		System.out.println(ss.endsWith("심"));

		System.out.println("----------");

		// 구글링
		// ss에 '곧'을 '이제'로 바꾸기 -> 자바 문자 바꾸기c
		System.out.println(ss.replace("곧", "이제"));
		ss = ss.replace("곧", "이제");

//		String a = "곧";
//		a = a.replace("곧", "이제");
//		System.out.println(a);

		// ss에 2~4번째 글자 까지 출력 -우 이/ 우 곧 / 두번째 세번째 네번째글자 /우 이제/
//		String ss1 = "와우 곧 점심";
//		String piece1 = ss1.substring(1,4);		
//		System.out.println(piece1);

//		or  System.out.println(ss.substring(1, 4));

		System.out.println(ss.replace("곧", "이제").substring(1, 4));

		System.out.println("-------------");

		String sss = "사과,딸기,바나나";

// 회원가입> 상세주소
		String[] sss2 = sss.split(",");

		for (String sss3 : sss2) {
			System.out.println(sss3);
		}
		System.out.println("----");

		StringTokenizer st = new StringTokenizer(sss, ",");
		System.out.println(st.nextToken());
		System.out.println(st.nextToken());
		System.out.println(st.nextToken());

		StringTokenizer st2 = new StringTokenizer(sss, ",");
		// 횟수 모르니까 -> 잘라진 조각이 잇으면true
		while (st2.hasMoreTokens()) {
			System.out.println(st2.nextToken());
		}
		System.out.println("---------");
		
		//문자열 붙이기 문자 +로 붙일수잇음.
		
		//안좋은 방법.
		String s1 = "곧";
		s1 += "끝";
		s1 += "나";
		s1 += "네";
		s1 += "요";
		
		System.out.println(s1);
		
		//좋은 방법.
		StringBuffer sb = new StringBuffer();
		
		String s2 = "곧";
		sb.append(s2);
		sb.append("끝");
		sb.append("나");
		sb.append("네");
		sb.append("요");
		System.out.println(sb);	
	}
}
````