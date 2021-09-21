21.09.17

# OMain

* Static
````
public class OMain {
	public static void main(String[] args) {

		// 품명: 아이폰 가격이: 120 제조사:애플
		// 품명: 아이패드 가격이: 80 제조사:애플
		// 품명: 에어팟 가격이: 20 제조사:애플
		// 상품 정보 출력 기능(공통)
		// - 제조사는 정해져 있음
		// - 품명, 가격 등 직접 접근 못하게
		// Plus@ 한번 생성한 제품은 이름과 가격을 수정x

		Goods iphone = new Goods("아이폰", 120);
		iphone.info();

		Goods ipad = new Goods("아이패드", 80);
		ipad.info();

		Goods airpot = new Goods("에어팟", 20);
		airpot.info();

		System.out.println("-------------");
		System.out.println(Goods.getMaker());
	}
}
````

# Goods
* 값을 설정하는 방법 2가지 (1. 만들때쓰는것 2. setter수정)
* JavaBean
````
public class Goods {
	private String name;
	private int price;
	private static final String MAKER = "애플";
	// --->상수 화

	public Goods() {
	}
	public Goods(String name, int price) {
		super();
		this.name = name;
		this.price = price;
	}
	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	}
	public int getPrice() {
		return price;
	}
	public static String getMaker() {
		return MAKER;
	}
	public void info() {
		System.out.println(name);
		System.out.println(price);
		System.out.println(MAKER);
	}
}
````