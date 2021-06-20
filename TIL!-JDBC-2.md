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