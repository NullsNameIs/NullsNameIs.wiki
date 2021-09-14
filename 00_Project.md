2021.08.31


# 실행 Key

*  폰트 : 키보드 왼쪽에 ctrl+shift 키보드 오른쪽에 +, -
*  실행 : ctrl + f11
*  코드정렬 : ctrl + shift + f
*  중괄호는 범위, 세미콜론은 문장의 마침.

```
public class Project {
	public static void main(String[] args) {
		System.out.println("Hi~" + "there");
		System.out.println("How r u?");
		System.out.println("asd");

		String aa = "Hi";
		String bb = "there";
	}
}
```
___

# 자동완성


* 주석(comment) : 메모처럼 쓰는거
* ==> 컴파일(번역) 할 때 무시
* 한줄 주석 : ctrl + /
```
public class Project2 {              // 범위
	// 자동완성 : ctrl + space
	// ma 자동완성
	public static void main(String[] args) {
		// 출력하는 코드를 작성하시오
		// syso 치고 자동완성
		System.out.println("자동완성 마스터");
	}
}
```
___

# 단축키

* 정말 유용한 단축키

* 코드 이동 : alt + 방향키 (위, 아래)
* 코드 복사 : ctrl + alt + 방향키 (위, 아래)
* 코드 한줄 삭제 : ctrl + d
````
public class Project3 {
// perspective : 모드 (java, jsp, python .. )
	// 이 부분은(main) 무조건 필요 : JVM만 여기서 찾아서 실행
	public static void main(String[] args) {                // 모든 소스코드는 이 안에 있어야 함.
		System.out.println("123");
		System.out.println("123");
		System.out.println("123");
	}
}
````
# 출력 Practice

````
public class Test {
	// 자기소개

	// 콘솔에 다음을 출력 하시오
	// 가능하면 : 을 정렬 해보세요

	public static void main(String[] args) {

		// 콘솔창 (표준출력공간)

		// System.out : 표준 출력공간
		// System.in : 표준 입력공간

		// println : 출력 후 줄 바꿔줌
		// print : 출력 (줄 안바꿔줌)
		// printf : 출력 형식 잡을때 사용

		System.out.println("둘 \t");
		System.out.println("셋 \t");

		// \n(enter-> 줄이 바뀜), \t(tab -> 4칸)

		// **************
		// * 이름 : ㅇㅇ *
		// * 나이 : 20 *
		// * 사는곳 : 종로 *
		// **************
		System.out.println("*****************\n* 이름\t: 엠지\t*\n* 나이\t: 20\t*\n* 사는곳\t: 종로\t*\n*****************");
		System.out.println("*****************\n* 이름\t: 엠지\t*\n* 나이\t: 20\t*\n* 사는곳\t: 종로\t*\n*****************");

		// *
		// ***
		// *******
		// *********

		System.out.println("     *     ");
		System.out.println("    ***    ");
		System.out.println("  *******  ");
		System.out.println(" ********* ");
	}
}
````







