INSERT문의 View, SELECT문의 DAO와 View, DELETE문의 DAO와 View, UPDATE문의 DAO와 View를 작성하는거 남음
다른글에다가 옮길까 글이 너무길어지네..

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

### 중요: DB와 통신할때마다 매번 1 부터 5까지의 절차가 이루어진다. (팁 : 1,2단계는 3,4,5 단계와 조금 입장이 다르다)
* 매 통신마다 반복되기 때문에 인스턴스화 하여 작성하는 것이 중요하다. 여기서는 디자인 패턴 DTO,DAO(VO)를 사용하여 절차가 효율적이고 수정이 쉽도록 한다. 
* 드라이버로딩단계, 커넥션단계는 매번 똑같은 반복이기때문에 그 다음단계인 쿼리문작성,PreparedStatement단계에서 불러와져서 실행된다( 그 단계는 인스턴스화되어서 DTO,DAO,View로 실현된다.) DAO,View는 요구사항에 따른 분리를 해준다.
* **한마디로 3,4,5단계에서 매서드 분리해줘야해서 매 매서드안에서 1,2단계 불러오는걸로 실현.** 
* 예시 나. 치킨집배달직원.
* 1단계에서 치킨받고(sql로딩) 
* 2단계에서 주소확인하고(오라클아뒤비번확인) 
* 3단계에서 치킨을 오토바이에 태우고 오디로갈지 네비킨다(커넥션과(2단계에서 이미 주소확인했지만 내가 오토바이 타면 또 봐야하자나...그래서 DAO에서 커넥션한번더적어주는거다.)그리고 쿼리문작성도해야함) 
* 4단계에서 달려가고(빨대같이 pstmt쓰자나) 
* 5단계에서 치킨주는 그런거. 
* 그리고다시 1단계 2단계는 항상 똑같잖아.. 3단계 부터는 경로에 따라 뭔가 좀 다르고.. 이런거다. 그래서 3~5단계는 매서드를 각각 만들어준다. 치킨집배달아저씨는 경로설정으로 통일되지만 경로가 매번 다르듯이.. 이 다른 경로는 CRUD에 따라 다르게 작성된 매서드를 사용하는 것으로 실현되어진다.   
* 하지만 DB통신은 1~5단계 매번 이런 행위를 반복한다.

## 1 드라이버 로딩
* 드라이버로딩이란 간단하게 이 명령어 하나면 된다.
*** Class.forName("oracle.jdbc.driver.OracleDriver"); **
> *  설명: 위의 Class.forName은 java.lang.Class의 static forName()문을 사용하는 것이다 java.lang포함 static 클래스라서 임포트가 필요없다.
> *  쓰는 이유: 오라클의 jdbc드라이버 클래스를 가져오기 위해서. new연산자를 사용해서 인스턴스를 생성한 것과 마찬가지이다. 
**(포함관계같은거다.. 현재 사용할 수 있도록 힙 영역에 가져와서 저장해주는 것. static이라서 프로그램 종료시까지 살아있다.)**
* oracle.jdbc.driver.OracleDriver는 아까 가져온 ojdbc6_g파일안에 있는 패키지,클래스명의 이름이다.
* 특징 : 99%의 드라이버,통신 관련 명령문은 매번 try-catch문에 넣어줘야하고(큰문제생기니까) 예외처리해줘야한다(ClassNotFoundException)
* 그리고 다른 얘기지만 이렇게 가져온 인스턴스들은 매번 사용후에는 닫아줘야한다. (스캐너를 비롯한 Connection, PreparedStatement,ResultSet 등등)

## 2 커넥션
* 요약: (try-catch문 안에 4개)1. url(포트번호와아이피정보) 2. id 3.pw 4.자바와 db를 연동하는 메소드. 
코드(ConnectionProvider.java){
<div class="colorscripter-code" style="color:#f0f0f0;font-family:Consolas, 'Liberation Mono', Menlo, Courier, monospace !important; position:relative !important;overflow:auto"><table class="colorscripter-code-table" style="margin:0;padding:0;border:none;background-color:#272727;border-radius:4px;" cellspacing="0" cellpadding="0"><tr><td style="padding:6px;border-right:2px solid #4f4f4f"><div style="margin:0;padding:0;word-break:normal;text-align:right;color:#aaa;font-family:Consolas, 'Liberation Mono', Menlo, Courier, monospace !important;line-height:130%"><div style="line-height:130%">1</div><div style="line-height:130%">2</div><div style="line-height:130%">3</div><div style="line-height:130%">4</div><div style="line-height:130%">5</div><div style="line-height:130%">6</div><div style="line-height:130%">7</div><div style="line-height:130%">8</div><div style="line-height:130%">9</div><div style="line-height:130%">10</div><div style="line-height:130%">11</div><div style="line-height:130%">12</div><div style="line-height:130%">13</div><div style="line-height:130%">14</div><div style="line-height:130%">15</div><div style="line-height:130%">16</div></div></td><td style="padding:6px 0;text-align:left"><div style="margin:0;padding:0;color:#f0f0f0;font-family:Consolas, 'Liberation Mono', Menlo, Courier, monospace !important;line-height:130%"><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#ff3399">private</span>&nbsp;<span style="color:#ff3399">static</span>&nbsp;Connection&nbsp;conn<span style="color:#0086b3"></span><span style="color:#ff3399">=</span><span style="color:#4be6fa">null</span>;</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#ff3399">public</span>&nbsp;<span style="color:#ff3399">static</span>&nbsp;Connection&nbsp;getConnection()&nbsp;{</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;&nbsp;&nbsp;&nbsp;</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#ff3399">try</span>&nbsp;{</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#4be6fa">String</span>&nbsp;url<span style="color:#0086b3"></span><span style="color:#ff3399">=</span><span style="color:#ffd500">"jdbc:oracle:thin:@localhost:1521:xe"</span>;</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#4be6fa">String</span>&nbsp;id<span style="color:#0086b3"></span><span style="color:#ff3399">=</span><span style="color:#ffd500">"java"</span>;</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#4be6fa">String</span>&nbsp;pw<span style="color:#0086b3"></span><span style="color:#ff3399">=</span><span style="color:#ffd500">"1234"</span>;</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;conn<span style="color:#0086b3"></span><span style="color:#ff3399">=</span>DriverManager.getConnection(url,id,pw);</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;&nbsp;&nbsp;&nbsp;}<span style="color:#ff3399">catch</span>(SQLException&nbsp;e)&nbsp;{</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;e.printStackTrace();</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;&nbsp;&nbsp;&nbsp;}</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#ff3399">return</span>&nbsp;conn;</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;&nbsp;&nbsp;&nbsp;}</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;</div></div><div style="text-align:right;margin-top:-13px;margin-right:5px;font-size:9px;font-style:italic"><a href="http://colorscripter.com/info#e" target="_blank" style="color:#4f4f4ftext-decoration:none">Colored by Color Scripter</a></div></td><td style="vertical-align:bottom;padding:0 2px 4px 0"><a href="http://colorscripter.com/info#e" target="_blank" style="text-decoration:none;color:white"><span style="font-size:9px;word-break:normal;background-color:#4f4f4f;color:white;border-radius:10px;padding:1px">cs</span></a></td></tr></table></div>


### 연동 (conn=DriverManager.getConnection(url,id,pw);) 추가설명 
* 두가지 의문: 
* **1. Connection은 뭔가?**
* 설명: Connection은 java.sql.Connection 클래스의 객체이다. 임포트로 불러와서 객체생성하면된다. IO와 같은 통로 기능을 가지고 있다. 
*  **2. 1번의 커넥션을 리턴받는 메소드인 getConnection은 뭔가?**
* 설명: java.sql이 가장 기본으로 지원하는 메서드 java.sql.DriverManager 은 우리가 아까 연결한 class.forName("jdbc..")로 바로 로드되어진 아이다. 
* 그 안의Connection을 반환값으로가지는 getConnect(url,id,pw) 매서드가 지원되어서 언제든 DB와 연결 할 수 있게 해준다. 따로불러올필요가없다 이미 class.forName으로 생성되었음.**단지 getConnection 앞에 DriverManager.를 명시해주면 된다.**
> sql에서 지원되는 설명은 다음과같다.
> * 반환형 : static Connection
> * 매서드 : getConnection (String  url, String  user, String  password)
> * 디스크립션 : 지정된 데이타베이스의 URL 에의 접속을 시도합니다.
* 요약 :Connection을 가져와서 Connection 객체를 생성하고, 아까 1번에서 만든 만든 class.forName으로 생성된 드라이버 매니저의 getConnection을 불러와서 Connection객체에 담고 getConnection의 반환값으로 주는것이 연동인 것이다.
* 비유: Connection이라는 빨대를 가져와서, 내 단골집인 DriverManager카페에 있는 getConnection 음료를 먹으면 우리가 빨때를 쪽 빨아서 아 이건 무슨 무슨 맛이구나(sql,id,pw를 구별) 하고 아 무슨 음료네! 하고 알아보는 것이 연동이라는 것이다.

> 참고: Connection에 기본적으로 오토커밋이 활성화되어있으니 롤백을 원하는 작업은 미리미리 오토커밋을 해제 해주는 것이 좋다. 

# 연동 이후의 단계들에 대한 개념 (개념작성 후 작성법 따로하기)

* 쿼리문 작성과 그 다음단계(전송단계)인 PreparedStatement에서는 특정한 디자인패턴을 쓸 건데 바로 Dto,Dao,View를 사용할 것이다.
* 셋 모두 각자가 사용하는 특정기능을 모아둔 하나의 인스턴스로, 각자가 필요한 객체를 생성해서 서로 데이터를 주고 받는다 
* 결국 궁극적인 목적은 사용자(클라이언트)가 DB와 소통하기 위해 존재하는 녀석들.
## DTO, DAO, View 요약: 

### View
* View의 **다섯가지 기능**.
* 1. 사용자가 DB와 통신할때(=CRUD할때), **사용자에게** 어떤걸입력해야하는지 **설명해주고**, **입력을 받는다.**
* 2. 반복문,조건절,계산식을 통해 입력받은 정보가 **조건에 맞는지 아닌지 확인**을 해준다.
* 3. 적절할시 그것들을 **DTO에 getter로 전달**해준다. 
* 4. 그리고 발생된**DAO의 객체**에게 (DTO에 던져버린것들을) **커넥션해서 전달하라고 요청**을 한다. 
* 5. 완료시 완료되었다고 말하고, 실패시 실패되었다고 **사용자에게 말해주는 역할**을 한다.
* 즉. 사용자에게 요청을 출력하기, 사용자의 입력을 받기, DTO의 객체를 생성해서 입력들을 DTO에 getter해주고, DAO의 객체를 생성해서 DTO에 있는 정보를 받아서 통신하도록 한다. 그리고 성공여부를 출력해주는 것과 **다시 main까지 갈수있게 하는 것(한마디로 뷰가 메인이랑소통하는녀석이다)** 5가지가 View에서 일어나는 일이다.   
### DAO 
* DAO의 **특징**
* 1. DB에 **엑세스하는 기능**을 가진 하나의 인스턴스이다.
* 2. **pstmt,rs,conn**이 주로사용된다. 
* 3. 존재 자체가 **빨대**와 비슷하다. 
* **가장 강한 특징**: DAO안에있는 CRUD를 위한 **모든 메서드안에 DTO 객체**를 가지고 있다는 것.(한마디로 : * 모두 DTO를 포함하고있다는것)
* DAO가 그러한 이유: 
1. (CREATE,UPDATE,DELETE)시에, (앞서 View가 Dto에게 보내준)**DTO의 정보를 받아와서 pstmt를 통해 DB로** 보내주기때문.
2. (SELECT)시에, View에서 받아온 정보(조회id같이..)를 통해 DAO에서 **rs를 통해 DB의 정보를 받아**오고 그 * 받은 정보를 getter를 통해 DTO에 보내고, View에서 **(방금DAO가보내서)DTO에 입력된 정보를 출력할 수 있도록** 해야하기 때문이다. 
* 그래서 **쿼리문작성과 PreparedStatment사용,Result Set사용**이 이곳에서 이루어진다. 
* DAO는 정보의 개체에게 정보를 출력해주거나 입력받는것이 아닌 **전달만 해주는 빨대,스트림**과 비슷하다.
>  SELECT는 꼭 이렇게 표현하는게 맞나 싶지만.. 입안에있는걸 **빨대를 통해 뱉어내는거**라고 봐야겟다. 

### DTO
* DTO가 제일 **간단함**.
* 그러나 **자주사용됨.** 이유는 DAO와 View같이 뭔가 여기저기서 **필요한걸 불러오거나 연산하는 인스턴스가 아니다.**
* 순수한 데이터 정보를 머금고 있는 자체이다.
* **(CREATE,UPDATE,DELETE)시에 상황극**
* "**View** : 클라이언트한테 입력받은 정보 DAO한테 주고싶어.. DTO야 여기 잠만 와줄래? **이거좀 가지고있어**"
* "**DAO** : 뷰가 나 DB에다가 정보 전달하래. 근데 정보는 너한테 줬었다고 **너한테 받아오라는데..?**"
* **(SELECT)시에 상황극**
* "**DAO** : (방금 DB접속해서 SELECT로 정보 찾음) 뷰가 이거 가져오라던데.. DTO야 잠만 와볼래..? **이것좀 가지고 있다가 전달해줘**"  
* "**View** : DAO가 클라이언트가 시킨거 다했대, 나 클라이언트한테 줘야하는데 **너한테 받아오라네? 일리와바**" 
* 이렇게 불러와지는 아이이다. 왜냐? 누구 부르고 그런거 없이 생성자와 getter,setter, equals, toString같은 **데이터로만 이루어진 순수한 인스턴스 그 자체**이기 때문이다. DTO는 뭘 가지고 생성자,gettersetter하느냐? 대상으로 하는 테이블의 모든 필드들을 가지고 한다(PK도 넣어줘야함><). 


# 쿼리문작성
* 쿼리문 작성은 DAO에서 이루어진다.
* DAO에 필요한 Connection객체를 생성해준다.(앞에서 이미 정의한 1,2단계를 실현하기 위해) DAO안 그리고 매서드 밖인곳에서 Private Connection conn=null로 초기화해준다. (모든 메서드가 Connection 객체를 쓰고 쿼리문과 연결문은 모두 try-catch안에 작성되어야하기때문에)
> * 추가로 String sql=null;,
> * private PreparedStatement pstmt=null; , 
> * private ResultSet rs=null;, 선언해준다. 위와 같은 이유고, 계속 씀
* 첫번째 예시로 들 메서드는 엑스원 멤버의 정보를 받아오는 public int memberInsert(X1Dto x1Dto)이다. 
* x1 Dto정보를 인자로 쓴다. 그리고 반환형이 int이므로 int형의 check지역변수를 하나 생성해서 마지막에 업데이트 여부를 전송한다.
* **1. conn=ConnectionProvider.getConnection(); **작성****
> * (앞서 2단계에서 ConnectionProvider클래스안에 connection을 반환값으로 받는 getConnection()메서드 안에 driverManager.getConnection(url,id,pw)를 지정해주었다. 그걸 쓰려고 ConnectionProvider.getConnection()을 쓰는거다. )
* **2. sql="INSERT INTO X1 VALUES(X1_sunser_seq.nextval, ?,?,?)"; **SQL문 작성****
## PreparedStatement
* **3. pstmt=conn.preparedStatement(sql); <= SQL을 받아와서 **pstmt의 사용의시작****
* **4. pstmt는 여기서 ?<=의 인덱스에 따라 DTO어떤걸 가져다 줘야하는지 말을해줘야한다. 그리고 무슨형으로 전달해줄지 말도 해야한다.**
> * pstmt.setString(1, x1Dto.getName); <= 뷰단에서 받은 엑스원멤버의 이름을 저장하고있는 x1Dto에서 name을 받아와서 **첫번째 물음표자리에 넣는다.**
> * pstmt.setInt(2, x1Dto.getAge); <=뷰단에서 받은 엑스원 멤버의 나이를 저장하고 있는 x1Dto에서 Age를 받아와서 * 두번째 물음표자리에 넣는다.
> * pstmt.setString(3, x1Dto.getPosition); <=뷰에서 받은 엑스원 멤버의 포지션을 저장하고있는 x1Dto에서 position을 받아와서 * 세번째 물음표 자리에 넣는다.
* check=pstmt.executeUpdate();를 하는데 **이것은 몇행에 추가를 했는지로 결과값을 반환한다.** 성공시 sql에서 1행에 추가 했습니다!같이 그 행의 정보 수를 얻어낼 수 있다. 
* **5. return check;  **<-수 반환. 어디로? 첨에 불러줬던 View단으로****

## run

* **6. Main에서 View의 실행이 보여진다. **

# View 작성
사실 순서상으로 DAO보다 먼저 View가 작성되어야 설명이 되는데 5순서를 맞추기 위해 먼저 DAO를 작성했다.
위에 적은 View의 기능을 다시 적음
> * 사용자에게 요청을 출력하기, 사용자의 입력을 받기, 
> * DTO의 객체를 생성해서 입력들을 DTO에 getter해주고, 
> * DAO의 객체를 생성해서 DTO에 있는 정보를 받아서 통신하도록 한다. 
> * 성공여부를 출력해주는 것과 **다시 main까지 갈수있게 하는 것(한마디로 뷰가 메인이랑소통하는녀석이다)**
