# Object Class
자바의 모든 클래스는 최상위 클래스로 Object클래스를 상속받기때문에 Object클래스 안의 메소드는 모든 객체가 자유로이 이용 가능하다. (여기서 드는 의문 상속도 그러할까?)
## toString()
* tOString은 객체가 가지고 있는 정보들을 자유로이 문자열로 만들어 리턴 할 수있다. String,File 자료형인 객체는 이미 내부에 메소드가 재정의(Overrides) 되어있어서 값을 리턴 해 줄 수 있다. 
* String : Tostring사용하면 자신이 가진 값을 그대로 리턴해줌*
* File : File클래스 객체는 자신이 가진 경로값을 리턴 해줌  
* 이처럼 내부에 이미 재정의 되어있는 클래스 말고도 내 클래스도 재정의 할 수 있는데, 
* @Override public String toString(){ return "나는" + A(getter,setter나 생성자로 던져준 값) +"입니다"; }  이런식으로 정보를 던져줄 수 있다. 
* Date클래스에 생성된 날짜데이터객체도 toString을 통해서 출력이 가능하다. 


## equals()
* equals()는 객체가 가진 실제 값을 비교 할 수 있다.
* 숫자로는 ==과 활용이 같지만 특이하게도 String은 '=='는 String객체의 주소값(힙영역에 저장됨)을 비교한다. 반해 e.equals(m)과 같이 사용하면 값비교를 한다. 
* 이유: 후에도 설명할거지만 String객체는 주소값안에다가 문자열을 +=연산하는것이기 때문에 참조변수의 주소값을 비교를 반환하는것이다.
* + 그런데 프리미티브 타입처럼 씌여지고, 문자열이 같은 String끼리는 ==을 써도 true가 나온다. 참조변수값을 비교하게되는데 문자열이 같다면 스택에 저장된 참조변수 2개, 힙영역에 문자열 1개 해서 이름만 다른데 같은 주소값의 참조변수를 가지게 되는것이다. 가비지 컬렉터가 처리하겠지만.. 
> 참고로 두개 비교 가능하다. 둘중하나만 달라도 false를 반환한다. 



# String Class
* String Class는 프리미티브타입처럼 활용되지만 엄연히 참조형 클래스객체이며, 메소드가 있다. 
### .length()
* 문자열 길이를 반환함. INT로 반환한다.
### .isEmpty()
* 해당변수가 비어있는지 아닌지 확인해준다. Boolean으로 반환한다. (String a="";는 빈 스트링이 생기는데 여기에 isEmpty()를 쓰면 true가 나올것이다.
### .indexOf()
* 해당문자가 시작되는 위치의 인덱스를 알려준다. INT로 알려주고 없으면 -1을 리턴해준다. 
### .toUpperCase(), .toLowerCase() 
* 해당문자열을 전부 대문자로, 소문자로 교체해준다.
### .equalsIgnoreCase()
* 대소문자를 구분하지 않고 해주는 .equals()
### .trim() 
* 문자열 앞뒤 공백 전부 제거
### .charAt(int index)
* 괄호 안의 문자 위치에 있는 문자 하나를 char로 반환해준다.
### .valueOf();
* 기본자료형을 모두 인자로 받을 수 있는 toString이다.
* System.out.println(String.valueOf(a)); <=a의 자료형이 뭐든 상관없음
### .getBytes();
* 문자를 byte배열로 저장한다. 
### .toCharArray()
* 문자를 한글자씩 찢어서 Char[]에 반환해준다. 
### .split(String 문자)
* 문자 기준으로 문자열을 찢어서 String배열로 반환한다. 
### parseInt()
* 문자열을 INT형으로 변환해준다. byte 등등 많은데, 특징은 문자열이 모두 순수하게 숫자, char, byte로 구성되어있어야한다는 점이다. 숫자형변환에 문자가끼어져있으면 안된다.  

# StringBuffer(Java.lang package제공)
* StringBuffer은 불변인 String과 달리 가변입니다. 
*  그 안의 인스턴스의 값을 변경,추가 할 수 있다. 
* 이유 : buffer라는 여유 공간을 독립적으로 가지고 있어서.
### append()메소드
*  인수로 전달된 값을 뒤에 붙혀서 반환해준다. 글자에 추가가 가능한 것이다. 
### capacity()메소드
* 버퍼크기 반환함.
### .delete()
* 인덱스를 전달하면 해당하는 문자열을 제거할 수 있다. 
* .delete(3,4)이면 3번째 순서부터 4개를 제거한다. 공백포함이다. 
### .insert()
* 인수로 전달된 값을 문자열로 변환한후 해당 인덱스 위치에 끼워넣는다. 

***
* getProperty는 자바버전, os명, 사용자명을 출력할 수 있다. 

### PrintStream 
* PrintStream은 우리가 콘솔창에 출력하기 위에 써왔던 것이다. 
* 즉 System.out.print()을 통해 써왔던 것을 PrintStream에 객체를 생성하고 콘솔창에 띄워주는 명령인 System.out으로 받으면 println메서드를 사용 가능하다 
* 이것은 그냥 System.out.println()과 동일하다.

WrappreClass 
MathClass 
DateClass 
Decimal Class 
CollectionClass - arrayList - Vector - hashMap Class -hashSet 
Class IO 
Class Buffered InputStream Thread
