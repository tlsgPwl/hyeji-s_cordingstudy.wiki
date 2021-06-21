# VIEW
	public void memberDeleteView() {
		sc=new Scanner(System.in);
		System.out.println("삭제할 멤버의 이름을 입력하세요");
		String irum=sc.next();
		X1Dao X1Dao=new X1Dao();
		x1Dao.memberDelete(irum);
		
		}

* 삭제는 DTO와 연동이 크게 필요가 없다. 그래서 VIEW에 DTO관련 객체 생성을 하지 않고 단순히 DAO로 클라이언트가 준 정보만을 보내줌

# DAO

	public void memberDelete(String irum) {
		int check=0;
		try {
		conn=ConnectionProvider.getConnection();
		sql="DELETE FROM X1 WHERE name=?";
		pstmt=conn.prepareStatement(sql);
		pstmt.setString(1, irum);
		check=pstmt.executeUpdate();
		if(check>0) {
			System.out.println("삭제되었습니다.");
		}
		}catch(SQLException e) {
			e.printStackTrace();
		}finally {
			JdbcUtil.close(rs);
			JdbcUtil.close(pstmt);
			JdbcUtil.close(conn);
		}
				
	}

* DAO문 작성에 크게 문제가없다.
* 중복된 데이터가 있는지 확인하고, 그 데이터를 출력, 그리고 선택 후 삭제여부를 묻는 기능도 넣을 수 있는데, 우선 간단하게 해당 기능만 추가했다.
* ExecuteUpdate() 오류에 걸려서 오래도록 씨름했는데, https://github.com/tlsgPwl/hyeji-s_cordingstudy/blob/main/executeUpdate()%EC%98%A4%EB%A5%98
* 처리 후 다시 새로 작성을 했다...
* DELETE는 딱히 DTO를 쓸 일이 없었다. 그래서 간단했다. 
* 데이터확인후 출력, 중복값 선택후 삭제 여부를 묻는 기능은 가능하면 추가하고싶당...

