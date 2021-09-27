2021.09.23

# Enemy

````
import java.util.Random;

public class Enemy extends Random {
	public int ChoosN() {
		return super.nextInt(99) + 1;
	}
}
````
# Judge

* e = 랜덤숫자
* 개발자 테스트용 -> System.out.println(comNum); 
* 판단, 결과 안내 -> result();
* continue break는 반복문 안에 있어야함.
* true false return -> 자료형 boolean
````

import java.util.Iterator;

public class Judge {
	public void play(Enemy e, Player p) {
		int comNum = e.ChoosN();
		System.out.println(comNum); 

		int playerNum = 0;
		boolean isOver = false;

		for (int turn = 1; true; turn++) {
			System.out.println("뭐 : ");
			playerNum = p.say();

			result(comNum, playerNum, turn);
			if (isOver == true) {
				break;
			}
		}
	}
	private boolean result(int comNum, int playerNum, int turn) {

		if (comNum == playerNum) {
			System.out.printf("Correct! you tried %d times!", turn);
			return true;
		} else if (comNum < playerNum) {
			System.out.println("Down");
			turn++;
		} else {
			System.out.println("Up");
			turn++;
		}
		return false;
	}
}
````


# Player
````
import java.util.Scanner;

public class Player {

	Scanner mouth;

	public Player() {
		mouth = new Scanner(System.in);
	}

	public int say() {
		return mouth.nextInt();
	}
}
````

# UpdownMain

* 심판이 게임 진행 -> play();
````
public class UpDownMain {
	public static void main(String[] args) {
		// up down - oop

		// player enemy judge

		Player p = new Player();
		Enemy e = new Enemy();
		Judge j = new Judge();

		j.play(e, p);
	}
}
````








