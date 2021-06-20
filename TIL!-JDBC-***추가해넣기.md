oracle, mysql 등 원격지 연결

jdbc 드라이버 셋팅

Connection, Statement, PreparedStatement, ResultSet

데이터 핸들링

# JDBC란? 
* java와 DB가 서로 통신할수 있게 해주는 API
* 자바와 오라클 연동하려면 자바에는 오라클 API가 없으므로 오라클 파일 폴더에서 찾아서 이클립스에 넣어줘야함.
* 특징 : 오라클DB API찾기: (C:\oraclexe\app\oracle\product\11.2.0\server\jdbc\lib)에 있는 'ojdbc6_g'파일
* 이클립스에서는 JAVA Project마다 라이브러리 설정을 다르게 할 수있는데, 새 JAVA Project에는 항상 자동추가 설정되어있는 jre만 포함이 되어있으므로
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

## 드라이버 로딩

## 커넥션

## 쿼리문 작성

## preparedStatement

## run