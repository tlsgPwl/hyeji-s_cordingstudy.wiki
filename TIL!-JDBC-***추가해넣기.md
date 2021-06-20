oracle, mysql 등 원격지 연결

jdbc 드라이버 셋팅

Connection, Statement, PreparedStatement, ResultSet

데이터 핸들링

# JDBC란? 
* java와 DB가 서로 통신할수 있게 해주는 API
* 자바와 오라클 연동하려면 자바에는 오라클 API가 없으므로 오라클 파일 폴더에서 찾아서 이클립스에 넣어줘야함.
* 특징 : 오라클DB API찾기: (C:\oraclexe\app\oracle\product\11.2.0\server\jdbc\lib)에 있는 'ojdbc6_g'파일
* 이클립스에서는 JAVA Project마다 라이브러리 설정을 다르게 할 수있는데, 새 JAVA Project에는 항상 자동추가 설정되어있는 jre만 포함이 되어있으므로 외부라이브러리인 ojdbc6_g파일은 
* 우클릭 - properties - JAVA BuildPath - Library - Add Library - userLibrary - (오라클DB API파일경로) - 추가 Apply를 통해 추가 해주어야한다.

# JDBC의 실행순서
* PreparedStatement를 사용시 다음과 같다.
* **드라이버로딩 - 커넥션 -쿼리문 작성 - PreparedStatement - run**
* Statment를 사용시에는 다음과 같다
* **드라이버로딩 - 커넥션 -Statement - 쿼리문 작성 - run**
* pstmt의 경우에는 쿼리문 작성이 앞서지고, sm의 경우에는 statement를 불러오는 것이 앞서진다.
* pstmt의 사용: statement와 기능이 똑같지만 **사용법이 다르다**. statment는 SQL문을 그냥 쓰는게 아니라 java에서 읽어서 조정 할 수 있도록 ''를 굉장히 많이 써야 한다는 단점이있는데, pstmt를 쓰는 pstmt의 경우에는 SQL문에 대입할 변수값을 ?를 통해서 (?의 순서를 통해 정해진 인덱스순서를 사용해서) 쉽게 지정할 수 있어지기때문에 **평소 쓰던 SQL문을 String으로 그대로 사용해서 필요한 위치에 ?를 대치시키면 된다**
> ex)sql="INSERT INTO X1 VALUES(X1_sunser_seq.nextval, ?,?,?) "  
* 그러므로 앞으로는 계속 pstmt를 사용할 것이다. 

### JDBC와 pstmt API 를 통한 JAVA-ORACLE간의 연동과 통신 5 단계
* 각 단계는 캡슐화해서 분리해주는 것이 좋다. 그래야 수정이 편리하다.

## 드라이버 로딩
* 드라이버로딩이란 간단하게 이 명령어 하나면 된다.
*** Class.forName("oracle.jdbc.driver.OracleDriver"); **
> *  설명: 위의 Class.forName은 java.lang.Class의 static forName()문을 사용하는 것이다 java.lang포함 static 클래스라서 임포트가 필요없다.
> *  쓰는 이유: 오라클의 jdbc드라이버 클래스를 가져오기 위해서. new연산자를 사용해서 인스턴스를 생성한 것과 마찬가지이다. 
**(포함관계같은거다.. 현재 사용할 수 있도록 힙 영역에 가져와서 저장해주는 것. static이라서 프로그램 종료시까지 살아있다.)**
* oracle.jdbc.driver.OracleDriver는 아까 가져온 ojdbc6_g파일안에 있는 패키지,클래스명의 이름이다.
* 특징 : 99%의 드라이버,통신 관련 명령문은 매번 try-catch문에 넣어줘야하고(큰문제생기니까) 예외처리해줘야한다(ClassNotFoundException)
* 그리고 다른 얘기지만 이렇게 가져온 인스턴스들은 매번 사용후에는 닫아줘야한다. (스캐너를 비롯한 Connection, PreparedStatement,ResultSet 등등)

## 커넥션
* 요약: (try-catch문 안에 4개)1. url(포트번호와아이피정보) 2. id 3.pw 4.자바와 db를 연동하는 메소드. 
코드(ConnectionProvider.java)

public class ConnectionProvider {

	private static Connection conn=null;
	public static Connection getConnection() {
	
	try {
		String url="jdbc:oracle:thin:@localhost:1521:xe";
		String id="java";
		String pw="1234";
		
		conn=DriverManager.getConnection(url,id,pw);
	}catch(SQLException e) {
		e.printStackTrace();
	}
		return conn;
	}
}


4.연동의 conn=DriverManager.getConnection(url,id,pw);부분 추가설명 
1. 커넥션은 뭔가? 2.1번의 커넥션을 리턴받는 메소드인 getConnection은 뭔가?

## 쿼리문 작성

## preparedStatement

## run
