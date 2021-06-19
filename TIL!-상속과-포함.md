상속과 포함은 모두 클래스를 재활용 하는 방법니다. 

상속 : 부모클래스(슈퍼클래스,상위클래스)와 자식(서브클래스,하위클래스)클래스간의 관계. 자식클래스가 사용하고싶은 객체를 가진 부모 클래스를 선택 할 수 있다.
특징 : 부모 클래스 안에 것이 private와 defalut일 경우 불가능 상속시 자식 클래스 안에 부모 클래스의 객체가 생성되어진다. 
부모=자신, 자식=자신+부모, 자식이 가진 객체가 더 다양하니 자식에 인스턴스화하는것이 효율적이며 부모는 다수의 클래스에게 상속해주는 것이 가능하다.
같은 이름의 클래스에서는 자식의 것을 더 우선한다.
자식에서 오버라이드한 메서드가 부모의 것이면 부모도 사용이 가능하다.
상속의 장점: 유지보수가 편함 다형성 구현 가능 통일성 가지게됨
언제 필요한지:B is - a A 관계로 B(자식)는 A(부모)가 가능해야함
ex) 사과는 과일이다. 우리집주소는 엄마집주소이다. 버스는 자동차이다. 헬스장에 다니는 사람은 회원이다.

상속하는 방법:
class Mom{
...부모요소
}
class Jasik extends Mom{
...자식요소
}

포함 : 클래스에서 멤버변수로 다른 클래스의 객체를 가지는 것. 
특징 : new연산자를 사용하며 스택영역에서 정보를 받아서 힙영역에 넘겨줘서 객체들을 멤버변수로가지게되며, 스택에는 참조변수만 남는다. 그래서 참조변수를 언급해주며 힙영역에 있는 객체들의 주소값을 가져와서 사용할 수 있다.
포함의 장점 : 재사용성,유지보수가 편리함
언제사용하는지?: B has-  a A 관계 B는 A를 가지고있다.  
ex) 자동차는 엔진을 가지고 있다. 컴퓨터는 CPU를 가지고있다. 헬스장회원관리메뉴에는 회원등록메서드를 가지고있다.


포함하는 방법
class student{
 person p=new person();
 p.age();
 p.name();
}
class person{
 int age;
 String name;
}


포함과 상속을 두개다 써보는 메서드 
class Mom{
	String living = "청담동";
	int age = 51;
	String firstname="육";
	String job="하나투어지부장";
}

class Jasik extends Mom{
	int age =26;
	String firstname="조";
	String job="가수";
}
public class sangsok {

	public static void main(String[] args) {
		Jasik jasik = new Jasik();
		System.out.println("이 사람은 "+jasik.firstname+"군입니다 직업은"+jasik.job+"입니다.거주지는 "+jasik.living+"입니다.나이는 "+jasik.age+"입니다.");
	}

}
결과:
이 사람은 조군입니다 직업은가수입니다.거주지는 청담동입니다.나이는 26입니다.


설명:

자식(조승연)은 엄마(육여사)의 집에 살고 있다.
main에서 가지고 있는 jasik 참조변수는 어머니의 living을 상속받아서 jasik.living에서 출력한다.
하지만 jasik.job했을때 조승연의 직업을 출력한다. 
