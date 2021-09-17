21.09.01

# 변수


* 변수 : 프로그램 진행 중 발생하는 데이터의 임시저장
1. 데이터 담는 그릇
2. 데이터는 수정 가능
3. 변수 만들기
자료형(그릇) 변수명(그릇 이름); 
int a;

* 변수명
1. 자유롭되, 몇가지 제한. 자바 문법 X (예약어)
2. 숫자로 시작 X 소문자로 시작 O, 띄어쓰기 대신 _ 또는 낙타체
3. 특수문자는 _만 ($도 가능) 자바문법을 꼭 써야되면 앞에 _


````
public class Variable1 {
	public static void main(String[] args) {      
                // 내 나이를 저장
		int myAge; // myAge라는 그릇을 만든거
		myAge = 20; // myAge에 20을 담음
		System.out.println(myAge);
		System.out.println("aasdcsadgqergqerg");

		int _int;

		// 핸드폰 가격(1000) 저장하기 - phoneCost
		int phoneCost; // 변수 선언
		phoneCost = 1000; // 초기화
		System.out.println(phoneCost);

		phoneCost = 2000;
		System.out.println(phoneCost);

		int phoneCost2 = 5000; // 36, 37 줄 한번에 (선언 초기화 한번예)

		System.out.print("폰 가격 : ");
		System.out.print(phoneCost2);
		System.out.println("$");

		int phoneCost3 = 2000;
		System.out.println(phoneCost3);


> Test 
		// 신발 사이즈 : 260mm

		int shoesSize = 260;
		System.out.println("신발사이즈 : ");
		System.out.println(shoesSize);
		System.out.println("mm");

		// 한줄만 써서 나오게
		System.out.println("신발사이즈 :" + shoesSize + "mm");

		shoesSize = 280;
		System.out.println("신발사이즈 :" + shoesSize + "mm");

		int The_number_of_my_hair = 2000000;
		System.out.println(The_number_of_my_hair);

		int TheNumberOfMyFinger = 10;
		System.out.println(TheNumberOfMyFinger);

		int SHOESIZE; // 상수 // 변수
						

		// 옷 사이즈 : 30inch;

		int clothsize = 30;
		int clothsize222 = 32;
		System.out.println("옷 사이즈 : " + clothsize + "inch");

	}
}
````
# 선언 

* 자료형

 1. 기본형
* int, double, char, boolean, ....
* 메모리 공간중 stack영역에 실제 데이터가 저장
* stack영역의 데이터들은 프로그램 종료시 자동처리됨

2. 참조형
* 객체의 참조 값을 나타내는 자료형, string
* 실제 값 head영역에, stack에는 값이 있는 heap영역의 번지수가 저장
* heap 영역은 수동으로 정리 해줘야함
* 자바는 자동 정리됨 => GC(Garbage collection) , (C언어 등은 수동 정리 필수)

````
public class Variable2 {

	public static void main(String[] args) {

		// 1. 정수형(소수점 없는 숫자)
		// byte 127까지, short 32222까지, int 21억.., long..
		// 보통 int (default)

		byte aa = 127;

		long myAge = 2200000000L; // long 예시

		byte myAge1 = 100;

		int myAge2 = 100;

		System.out.println(123);

		// 2. 실수형(소수점 있는 숫자)
		// float, double
		// 보통 double (default)

		float eye = 0.5f;

		double eyeSight = 0.6;
		System.out.println(eyeSight);

		// 3. 글자 (한 글자) - 알긴 알아야됨. 안쓸거
		// 나중에 ' 아스키 코드 '

		char gender = '남';
		System.out.println(gender);

		// 4. 문자 / 문자열 (여러 자)
		// String

		// 이름 저장
		String name = "mz";
		System.out.println(name);

		/*
		 * 정수에 int 실수에 double 글자에 String
		 * 
		 */

		// 5. 논리형 (참/거짓)
		// boolean : 2개 중 하나만 입력 가능
		// 값 : true, false

		boolean soldOut = false;
		System.out.println(soldOut);

		int a = 10;
		int b = 20;
		boolean judge = a < b;
		System.out.println(judge);
		System.out.println(a > b);

		int c, d, e;
		// int c=1, d=2, e=3;

		c = 1;
		d = 2;
		e = 3;

		// 6. 아무것도 없다
		// void
	}
}
````

# Profile

* 출력 연습
* 개인정보
(이름 / 나이 / 키)
````
public class Variable3 {
	public static void main(String[] args) {
		String name = "mz";
		int age = 20;
		double height = 160.5;

		System.out.println(name);
		System.out.println(age);
		System.out.println(height);

>  Test

		/*
		 * 핸드폰 정보 ********* 
		 * 모델명 - i6s 
		 * 제조사 - Apple 
		 * 디스플레이 - 5.6 inch 
		 * 가격 - 1000 $ 
		 * 재고유무 - true
		 *******************
		 */

		 String modelname = "i6s"; 
		 String company = "Apple"; 
		 double display = 5.6; int
		 price = 1000; 
		 boolean stock = true; 
		 
		 System.out.println("모델명 - " + modelname); 
		 System.out.println("제조사 - " + company); 
		 String size = "centimeter"; 
		 System.out.println("디스플레이 - " + display + size); 
		 System.out.println("가격 - " + price + "$");
		 System.out.println("재고유무 - " + stock);
		 System.out.println("*******************");
		 
> Self-test

		/*
		 * 핸드폰 정보 ********* 
		 * 모델명 : i12 
		 * 제조사 : Apple 
		 * 디스플레이 : 5.8 inch 
		 * 가격 : 1200 $ 
		 * 재고확인 : true
		 *******************
		 */

		 String modelname1 = "i12";
		 String company1 = "Apple";
		 double display1 = 5.8;
		 int price1 = 1200;
		 boolean stock1 = true;

		 System.out.println("핸드폰 정보 *********");
		 System.out.println("모델명 : " + modelname1);
		 System.out.println("제조사 : " + company1);
		 System.out.println("디스플레이 : " + display1 + "inch");
		 System.out.println("가격 : " + price1 + "$");
		 System.out.println("재고확인 : " + stock1);
		 System.out.println("*******************");
	}
}
````

# 입력 준비 Scanner

* 키보드 입력 받을 준비 - Scanner
* string 은 next();
* 다른건 각각의 자료형이 뒤로, ex) nextXXX();
 
````
import java.util.Scanner;

public class Variable4 {
	public static void main(String[] args) {

		Scanner keyboard = new Scanner(System.in);

		// 이름을 입력 받기 -> 뭘 입력하지 표시
		System.out.println("이름 : ");
		String name = keyboard.next();

		System.out.println("나이 : ");
		int age = keyboard.nextInt();


		// 나이를 입력 받기 -> XX님 당신은 XXX살입니다.
		// System.err.println(name + "님 당신은" + age + " 살입니다.");

		System.out.println("대학 : ");
		String name1 = keyboard.next();
		System.out.println("등록금 : ");
		String money = keyboard.next();

		System.out.println(name1 + "의 등록금 은 " + money + "원 입니다.");
	}
}
````