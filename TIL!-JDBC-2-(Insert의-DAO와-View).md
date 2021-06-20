# 쿼리문작성(DAO)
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
* **pstmt는 여기서 ?<=의 인덱스에 따라 DTO어떤걸 가져다 줘야하는지 말을해줘야한다. 그리고 무슨형으로 전달해줄지 말도 해야한다.**
> * pstmt.setString(1, x1Dto.getName); <= 뷰단에서 받은 엑스원멤버의 이름을 저장하고있는 x1Dto에서 name을 받아와서 **첫번째 물음표자리에 넣는다.**
> * pstmt.setInt(2, x1Dto.getAge); <=뷰단에서 받은 엑스원 멤버의 나이를 저장하고 있는 x1Dto에서 Age를 받아와서 * 두번째 물음표자리에 넣는다.
> * pstmt.setString(3, x1Dto.getPosition); <=뷰에서 받은 엑스원 멤버의 포지션을 저장하고있는 x1Dto에서 position을 받아와서 * 세번째 물음표 자리에 넣는다.
* **4.check=pstmt.executeUpdate();를 한다.** **이것은 몇행에 추가를 했는지로 결과값을 반환한다.** 성공시 sql에서 1행에 추가 했습니다!같이 그 행의 정보 수를 얻어낼 수 있다. 
* **5. return check;  **<-수 반환. 어디로? 첨에 불러줬던 View단으로****


5단계로 표현한 INSERT문의 DAO를 다시 요약하면,
1단계에서 처음에 작성한 1,2단계의 메서드를 이용하여서 DAO와 DB와 통신을 하겠다고 말을 했고
2단계에서 pstmt를 사용하기위한 쿼리문을 작성하였으며
3단계에서 pstmt의 .setString, .setInt를 통해서 Dto에서 받아온 정보를 DB에게 넘겨주었고.
4단계에서 몇행에 추가했는지 int형으로 반환하는 executeUpdate를 써서 check에게 넘겨준다.(그래서 insert 메서드는 int형이다.)
5단계에서 check 값을 자신을 불러준 View로 반환한다.


# View 작성
사실 순서상으로 DAO보다 먼저 View가 작성되어야 설명이 되는데 5순서를 맞추기 위해 먼저 DAO를 작성했다.
위에 적은 View의 기능을 다시 적음
> * 사용자에게 요청을 출력하기, 사용자의 입력을 받기, 
> * DTO의 객체를 생성해서 입력들을 DTO에 getter해주고, 
> * DAO의 객체를 생성해서 DTO에 있는 정보를 받아서 통신하도록 한다. 
> * 성공여부를 출력해주는 것과 **다시 main까지 갈수있게 하는 것(한마디로 뷰가 메인이랑소통하는녀석이다)**
결국 VIEW는 사용자랑 프로그램을 연결해주고, DAO랑 DTO사이에서 연결해주는 그런 역할이다. 그러므로 View의 메서드는 Dao와 Dto와 Scanner만을 포함관계로 가지고있다.

	
	public void PrintMenu() {
		System.out.println("1.멤버추가");
		System.out.println("2.멤버확인");
		System.out.println("3.멤버삭제");
		System.out.println("4.멤버수정");
		System.out.println("5.프로그램종료");
	}

* 이것은 내가 클라이언트에게 제공할 기능이다. (위 단계가 프로젝트 1단계의 기능이였다.)
* View를 포함하고있는 Main에서 클라이언트가 1을 누르면 insertView부분을 가져오게 된다.
* 그러므로 사용자에게 요청을 출력하기, 사용자의 입력을 받기,Dto에게 넘겨주기를 다음과 같이 실행한다.

<div class="colorscripter-code" style="color:#010101;font-family:Consolas, 'Liberation Mono', Menlo, Courier, monospace !important; position:relative !important;overflow:auto"><table class="colorscripter-code-table" style="margin:0;padding:0;border:none;background-color:#fafafa;border-radius:4px;" cellspacing="0" cellpadding="0"><tr><td style="padding:6px;border-right:2px solid #e5e5e5"><div style="margin:0;padding:0;word-break:normal;text-align:right;color:#666;font-family:Consolas, 'Liberation Mono', Menlo, Courier, monospace !important;line-height:130%"><div style="line-height:130%">1</div><div style="line-height:130%">2</div><div style="line-height:130%">3</div><div style="line-height:130%">4</div><div style="line-height:130%">5</div><div style="line-height:130%">6</div><div style="line-height:130%">7</div><div style="line-height:130%">8</div><div style="line-height:130%">9</div><div style="line-height:130%">10</div><div style="line-height:130%">11</div></div></td><td style="padding:6px 0;text-align:left"><div style="margin:0;padding:0;color:#010101;font-family:Consolas, 'Liberation Mono', Menlo, Courier, monospace !important;line-height:130%"><div style="padding:0 6px; white-space:pre; line-height:130%"><span style="color:#a71d5d">public</span>&nbsp;<span style="color:#a71d5d">void</span>&nbsp;MemverInsertView(){</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sc<span style="color:#0086b3"></span><span style="color:#a71d5d">=</span><span style="color:#a71d5d">new</span>&nbsp;<span style="color:#066de2">Scanner</span>(system.<span style="color:#066de2">in</span>);</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;X1Dto&nbsp;x1Dto<span style="color:#0086b3"></span><span style="color:#a71d5d">=</span><span style="color:#a71d5d">new</span>&nbsp;X1Dto;</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#066de2">System</span>.<span style="color:#066de2">out</span>.<span style="color:#066de2">println</span>(<span style="color:#63a35c">"추가할&nbsp;멤버의&nbsp;이름을&nbsp;입력하세요"</span>);</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x1Dto.setName(sc.next());</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#066de2">System</span>.<span style="color:#066de2">out</span>.<span style="color:#066de2">println</span>(<span style="color:#63a35c">"추가할&nbsp;멤버의&nbsp;나이를&nbsp;입력하세요"</span>);</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x1Dto.setAge(sc.nextInt());</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#066de2">System</span>.<span style="color:#066de2">out</span>.<span style="color:#066de2">println</span>(<span style="color:#63a35c">"추가할&nbsp;멤버의&nbsp;포지션을&nbsp;입력하세요"</span>);</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x1Dto.setPosition(sc.next());</div><div style="padding:0 6px; white-space:pre; line-height:130%">&nbsp;</div><div style="padding:0 6px; white-space:pre; line-height:130%">....</div></div><div style="text-align:right;margin-top:-13px;margin-right:5px;font-size:9px;font-style:italic"><a href="http://colorscripter.com/info#e" target="_blank" style="color:#e5e5e5text-decoration:none">Colored by Color Scripter</a></div></td><td style="vertical-align:bottom;padding:0 2px 4px 0"><a href="http://colorscripter.com/info#e" target="_blank" style="text-decoration:none;color:white"><span style="font-size:9px;word-break:normal;background-color:#e5e5e5;color:white;border-radius:10px;padding:1px">cs</span></a></td></tr></table></div>


* 여기까지하면 Dto에게 **모든 클라이언트입력정보를 넘겨줄 수 있게된다**. 이제 다음은 이 Dto를 사용할 **Dao를 불러와야한다**.

<div class="colorscripter-code" style="color:#010101;font-family:Consolas, 'Liberation Mono', Menlo, Courier, monospace !important; position:relative !important;overflow:auto"><table class="colorscripter-code-table" style="margin:0;padding:0;border:none;background-color:#fafafa;border-radius:4px;" cellspacing="0" cellpadding="0"><tr><td style="padding:6px;border-right:2px solid #e5e5e5"><div style="margin:0;padding:0;word-break:normal;text-align:right;color:#666;font-family:Consolas, 'Liberation Mono', Menlo, Courier, monospace !important;line-height:130%"><div style="line-height:130%">1</div><div style="line-height:130%">2</div><div style="line-height:130%">3</div><div style="line-height:130%">4</div></div></td><td style="padding:6px 0;text-align:left"><div style="margin:0;padding:0;color:#010101;font-family:Consolas, 'Liberation Mono', Menlo, Courier, monospace !important;line-height:130%"><div style="padding:0 6px; white-space:pre; line-height:130%">X1Dao&nbsp;x1dao=new&nbsp;X1Dao();</div><div style="padding:0 6px; white-space:pre; line-height:130%">int&nbsp;check=x1Dao.memberInsert(x1Dto);</div><div style="padding:0 6px; white-space:pre; line-height:130%">System.out.println(check+"번째&nbsp;멤버추가되었습니다");</div><div style="padding:0 6px; white-space:pre; line-height:130%">}</div></div><div style="text-align:right;margin-top:-13px;margin-right:5px;font-size:9px;font-style:italic"><a href="http://colorscripter.com/info#e" target="_blank" style="color:#e5e5e5text-decoration:none">Colored by Color Scripter</a></div></td><td style="vertical-align:bottom;padding:0 2px 4px 0"><a href="http://colorscripter.com/info#e" target="_blank" style="text-decoration:none;color:white"><span style="font-size:9px;word-break:normal;background-color:#e5e5e5;color:white;border-radius:10px;padding:1px">cs</span></a></td></tr></table></div>


* 결과적으로 이런 View의 insert가 완성이되었다. insert의 View는 **따로 sql과 연결 하거나 그런건없는것**같다. 


이제 CRUD중 READ와 UPDATE, DELECT가 남았다. 상황이 조금씩 달라지는 부분이있는데 그런 부분을 확실히 배우고 나면 이미 작성한 부분이더라도 약간씩 수정하는게 필요하기 때문에.. 수정을 좀 할 것같다. 