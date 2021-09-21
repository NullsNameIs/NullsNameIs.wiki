21.09.13

# X칸 짜리 변수 []
````
import java.util.Scanner;

public class AMain {
	public static void main(String[] args) {

		Scanner k = new Scanner(System.in);

		int aa[] = new int[4]; // 4칸짜리 변수

		int hap = 0;

		System.out.println("1번 숫자 입력 : ");
		aa[0] = k.nextInt();
		System.out.println("2번 숫자 입력 : ");
		aa[1] = k.nextInt();
		System.out.println("3번 숫자 입력 : ");
		aa[2] = k.nextInt();
		System.out.println("4번 숫자 입력 : ");
		aa[3] = k.nextInt();

		hap = aa[0] + aa[1] + aa[2] + aa[3];
		System.out.println(hap);

	}
}
````

# 배열(참조형)
* 배열의길이, 평균 출력
````
public class AMain2 {
	public static void main(String[] args) {

		// 학생의 일어점수가 90
		int jpScore = 90;
		System.out.println(jpScore);

		// 들어갈값 ( 100,90,... = 값 = 요소 = element ) 모를때
		// 학생 5명의 영어점수 //@주소값
		// 5 칸(인덱스, 색인) 짜리의배열 /모르니까 칸만씀
		int[] engScore = new int[5]; // 5칸 01234
		System.out.println(engScore);

		engScore[0] = 100;
		engScore[1] = 90;
		engScore[2] = 80;
		engScore[3] = 70;
		engScore[4] = 60;

		System.out.println("네번쨰 학생의 점수 : " + engScore[3]);

		System.out.println("-------------------");

		// 값을 알고잇을때 / 변수선언, 초기화를 동시에 하면됨 /10~50까지 시험점수

		// 랭스 길이, 몇칸짜리?
		// int[] engTest = new int[] {10,20,30,40,50};
		int[] engTest = { 10, 20, 30, 40, 50 }; // 선언 초기화 한번에
		System.out.println(engTest[1]);
		System.out.println(engTest.length);

		System.out.println("-------------------");

		// jpTest 5명 학생의 점수 50~90

		// 배열의 길이 출력
		// 전체의 평균계산해서 출력

		int[] jpTest = { 50, 60, 70, 80, 90 };

		System.out.println(jpTest.length);
		int avg = (jpTest[0] + jpTest[1] + jpTest[2] + jpTest[3] + jpTest[4]) / jpTest.length;

		System.out.println(avg);

		// 30명 학생 점수.

		System.out.println("2.-------------------");

		// 01234 5번 반복 ㅜ 5
		for (int i = 0; i < jpTest.length; i++) {
			System.out.println(jpTest[i]);
		}

		System.out.println("------------------");

		// for each 증감 개념 x 순차적
		for (int asd : jpTest) {
			System.out.println(asd);
		}

		System.out.println("------------------");

		// engScore 2번째
		System.out.println(engScore[1]);
		// 그거의길이
		System.out.println(engScore.length);
		// for문 하나로 출력
		for (int i = 0; i < engScore.length; i++) {
			System.out.println(engScore[i]);
		}
		// for each하나씩 출력
		for (int i : engScore) {
			System.out.println(i);
		}
		System.out.println("3.---------------");

		// 김초롱, 재식, 건우

		String[] name = { "김초롱", "재식", "건우" };
		for (String s : name) {
			System.out.println(s);
		}
		System.out.println("4.---------------");

		int[] push = new int[5]; // 5칸
		// i 1++
		// push[0] = 1;
		// push[1] = 2;

		// 만들고 값을 최초로 넣는 것 = 초기화를 안하면 0이 자동으로 들어감
		for (int i = 0; i < push.length; i++) {
			push[i] = i + 1;
			System.out.println(push[i]);
		}

		// 저장된거 다 더하기 push[0] + push[1]..
		int hap = 0;
		// hap (-21억4천7백만 ~ 21억4천7백만 사이 random으로 생성)
		for (int i = 0; i < push.length; i++) {
			hap += push[i];
		}

		System.out.println(hap);

		System.out.println("---------------");

		// 전체의 평균 50명 계산해서 출력

		int jpTestHab = 0;
		int jpTestAvg = 0;
		for (int i : jpTest) { // for(int i = 0; i < jpTest.length; i++)
			jpTestHab += i; // jpTestHap += jpTest[i];
		}
		jpTestAvg = jpTestHab / jpTest.length;
		System.out.println(jpTestAvg);
	}
}
````
# 합계 출력
````
import java.util.Scanner;

public class AMain3 {
	public static void main(String[] args) {

		Scanner k = new Scanner(System.in);

		// 4개입력받음
		int[] aa = new int[4];

		// ㅇㅇ번째 숫자 입력

		for (int i = 0; i < aa.length; i++) {
			System.out.printf("%d번 숫자 입력 : ", i + 1);
			aa[i] = k.nextInt();
		}

		// 다 더한 총 합계 출력

		// f(x) = x + 1, x의 값이 4일 때, f(f(f(f(x))))의 값은?
		// 1 -> 5(4 + 1), 2 -> 6(4 + 1 + 1),
		int hap = 0;
		for (int i = 0; i < aa.length; i++) {
			hap = hap + aa[i];
			// i = 0, hap = 0 + aa[0];
			// i = 1, hap = 0 + aa[0] + aa[1];
			// i = 2, hap = 0 + aa[0] + aa[1] + aa[2];
		}
		System.out.println(hap);

		int hap2 = 0;
		for (int i : aa) {
			hap2 += i;
		}
		System.out.println(hap2);

		/*
		 * int a = 0; for (int i = 1; i <= 10; i++) { a += i; }
		 */
		/*
		int total = 0;
		for (int i = 0; i < aa.length; i++) {
			System.out.print((i + 1) + "번째 숫자를 입력하시오: ");
			aa[i] = k.nextInt();
			total += aa[i];
		}
		System.out.println("총 합계는 " + total);
		*/
		
> plus test 

// 2 * 6 배열에 값을 입력받고, 모든 값을 더한 값을 출력
		/*
		 * int[][] su = new int[2][6]; 
                 * int numm = 1; for (int i = 0; i < 2; i++) { 
                 * for (int j = 0; j < 6; j++) { 
                 * su[i][j] = numm++; 
                 * System.out.print(su[i][j] + " ");
		 */	
	}
}
````
# 반복문 출력
````
public class AMain4 {
	public static void main(String[] args) {

		int aa[] = { 100, 200, 300, 400 };
		int bb[] = new int[] { 100, 200, 300 };

		// 알고잇을때
		int cc[];
		cc = new int[] { 100, 200 };

		// 한칸짜리 0만 가능
		int dd[] = new int[1];
		dd[0] = 100;

		// 결과 출력되게 (반복문)
		// aa[0] = 100 aa[1] = 200 aa[2] = 300 aa[3] = 400
		// bb[0] = 100 bb[1] = 200 bb[2] = 300
		// aa[0] = 100 cc[1] = 200
		// dd[0] = 100

		for (int i = 0; i < aa.length; i++) {
			System.out.printf("aa[%d] = %d\t", i, aa[i]);
		}
		System.out.println();
		for (int i = 0; i < bb.length; i++) {
			System.out.printf("bb[%d] = %d\t", i, bb[i]);
		}
		System.out.println();
		for (int i = 0; i < cc.length; i++) {
			System.out.printf("cc[%d] = %d\t", i, cc[i]);
		}
		System.out.println();
		for (int i = 0; i < dd.length; i++) {
			System.out.printf("dd[%d] = %d\t", i, dd[i]);
		}
		System.out.println();
	}
}
````
# 2차원 배열
( , ) = 행, 열

3차원 배열 = 면, 행, 열 

````
public class AMain5 {
	public static void main(String[] args) {

		// 2차원 배열

		// 학생들의 키, 체중 (한명만 만들게 아님) / 0부터 행,열

		int[][] stud = { { 180, 80 }, { 170, 70 }, { 160, 60 }, };
		/*
		 * 180 80 170 70 160 60
		 */

		// 첫번째 학생의 키
		System.out.println(stud[0][0]);

		// 세번째 학생의 체중
		System.out.println(stud[2][1]);

		// 두번째 학생의 키
		System.out.println(stud[1][0]);

		System.out.println("----------------");

		// 이름, 사는곳
		String[][] ss = { { "건우", "서대문" }, { "재식", "종로" }, { "김초롱", "동대문" } };
		// 두번쨰 사람의 사는곳
		System.out.println(ss[1][1]);
		// 첫번째 사람의 이름
		System.out.println(ss[0][0]);
		// 세번째 사람의 이름과 사는곳
		System.out.println(ss[2][0] + " " + ss[2][1]);

		System.out.println("----------------");

		// 3행 4열짜리
		int[][] ar = new int[3][4];
		// String[][] arr = new String[3][4];
		// int[] array = new int[3];

		// 값을 세팅
		// 이중 for문
		System.out.println("-----JUYOUNG-----");
		int num = 1;
		for (int i = 0; i < 3; i++) { // 행
			for (int j = 0; j < 4; j++) { // 열
				// 값 대입
				ar[i][j] = num++; // ++num , num++
				System.out.print(ar[i][j] + " ");
				/*
				 * System.out.printf("%d\t", num); num++;
				 */
			}
			System.out.println();
		}

		// System.out.printf("%d\t", num);
		// 1증가 시키기

		// 그거 다 출력하기

		for (int i = 0; i < 3; i++) { // 행
			for (int j = 0; j < 4; j++) { // 열
				// 값 대입
				ar[i][j] = num++;
				System.out.println(ar[i][j] + "\t");
			}
		}
		System.out.println();

//[면][행][열] 
		int[][][] aa = { { { 1, 2, 3 }, { 4, 5, 6 }, { 7, 8, 9 } }, { { 10, 11, 12 }, { 13, 14, 15 }, { 16, 17, 18 } }

		};
		System.out.println(aa[0][2][1]);
		System.out.println(aa[1][0][2]);
	}
}
````