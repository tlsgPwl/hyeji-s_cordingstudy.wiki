# SELECT
* INSERT는 DB를 추가하려는 클라이언트였다면 셀렉트는 클라이언트가 원하는 출력을 하는 것이 특징이다.
* 처음에 VIEW가 클라이언트에게 무엇을 출력할지 물어보고 그것을 DAO에게 전달한다. DAO가 SELECT문을 통해서 받아온 정보들을 DTO에게 전달하기때문에 VIEW는 DTO에 있는 것들을 get해서 받아오면 된다. SELECT(DTO에게 setter해주는 DAO,DTO에서 getter해오는 VIEW) DAO는 INSERT(DTO에게 setter해주는 VIEW, DTO에서 getter해오는 DAO)와 getter,setter해주는 방향면에서 다르다.

# SELECT view1

	public void memberInquireView() {
		sc=new Scanner(System.in);
		
		System.out.println("조회할 멤버의 이름을 입력하세요");
		String irum=sc.next();
		X1Dao x1Dao=new X1Dao();
		X1Dto x1Dto=x1Dao.inquire(irum);
		
	}

사용자에게 조회할 멤버의 이름을 받아오고, Dao에게 보내서 Dto에게 보내달라고 요청까지한다. 여기까지 입력해주면 1차적인 View의 역할이 끝난다.
X1Dao의 inquire작성이 필요해진다.

# SELECT Dao

	public X1Dto memberInquire(String irum) {
		X1Dto x1Dto=null;
		
		try {
			conn=ConnectionProvider.getConnection();
			sql="SELECT * FROM X1 WHERE name=?";
			pstmt=conn.prepareStatement(sql);
			pstmt.setString(1, irum);
			rs=pstmt.executeQuery();
			

여기서 아까 executeUpdate와 다른 rs를 쓰게 된다.
Result Set이란? 
특징1 : rs는 pstmt를 통해 결과값을 저장할 수 있습니다. 세가지방식으로요
executeQuery(),executeUpdate(),execute()
그래서 pstmt.executeQuery()라는 문장이 나옵니다. executeUpdate는 아까 숫자값을 저장했죠?
executeQuery()는 바로 결과값을 반환합니다. 그래서 SELECT문에서만 쓰인다는 특징이 있습니다. (아직안나온 execute()는 boolean값을 반홥합니다.)
특징2 : ResultSet은 next()를 통해서 선택되는 행을 바꿀 수 있습니다. 하나씩 내려가고, 선택되는 행이 있을경우 true, 없을경우 false를 반환합니다. 그래서 다음 코드는 이렇게 작성됩니다.

			x1Dto=new X1Dto();
			if(rs.next()) {
				x1Dto.setsunser(rs.getInt("sunser"));
				x1Dto.setName(rs.getString("name"));
				x1Dto.setAge(rs.getInt("age"));
				x1Dto.setPosition(rs.getString("position"));
			}
		}catch(Exception e) {
			e.printStackTrace();
		}finally {
			JdbcUtil.close(rs);
			JdbcUtil.close(pstmt);
			JdbcUtil.close(conn);
		}
		return x1Dto;
	}

rs.next()를 통해 한 줄에있는 정보들을 순서대로 Dto에게 setter해주고 있습니다. 이러면 이제 DTo로 넘어가서 View도 볼 수 있다.
그리고 반환형으로 x1Dto에게 보내줍니다. 처음부터 이럴 목적으로 View에서 X1Dto x1Dto=x1Dao.memberInquire(irum);를 해준 것. 사실 return x1Dto문장 쓰기 전까지, 오류표시가 있었음. 그 이유는 이 메소드는 반환형이 X1Dto이기 때문에, 마지막에 return으로 X1Dto한테 결과값들을 보내줬다고 해야하기 때문이다. 
결국 SELECT에서 DAO의 역할은 커넥션과, SQL문작성 pstmt사용, rs로 정보 받아오고 읽어서 X1Dto에게 보내준 모든 이유는 X1Dto에게 보내주기 위해서임.

# SELECT View2(완성)


		X1Dto x1Dto=x1Dao.memberInquire(irum);
		
		if(x1Dto!=null) {
			System.out.println("나이순으로"+x1Dto.getsunser()+"번째인 "+x1Dto.getName()+"입니다.나이는"+x1Dto.getAge()+"살이고 포지션은 "+x1Dto.getPosition()+"입니다.");
			
		}else {
			System.out.println("그런이름가진멤버없습니다.");
		}
		
	}
}

첫줄에서 Dto에게 x1Dao가 이름들고 너한테 간다고 일러준다. 그리고 클라이언트에게 원하는 정보를 주기 위해서 DTO가 가지고있는 정보를 getter를 위해서 가져오는 것이다. irum정보가 DB내에 없는 멤버의 이름이였다면 x1Dto는 null일 것이며 그런 이름 가진 멤버가 없다는 콘솔창이 출력 될 것이다.
