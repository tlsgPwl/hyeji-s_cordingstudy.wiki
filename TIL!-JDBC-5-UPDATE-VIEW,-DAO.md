# View

	public void memberUpdateView() {
		sc=new Scanner(System.in);
		System.out.println("포지션을 수정할 멤버의 이름을 입력하세요");
		String irum=sc.next();
		X1Dao x1Dao=new X1Dao();
		x1Dto=x1Dao.memberInquire(irum);
		if(x1Dto!=null) {
			System.out.println("나이순으로"+x1Dto.getsunser()+"번째인 "+x1Dto.getName()+"입니다.나이는"+x1Dto.getAge()+"살이고 포지션은 "+x1Dto.getPosition()+"입니다.");
			System.out.println("수정할 포지션을 입력해주세요");
			String change=sc.next();
			if(x1Dto.getPosition().equals(change)) {
				System.out.println("포지션이 동일합니다.");
			}else {
				System.out.println("포지션을 변경합니다.");
				int check=x1Dao.memberUpdate(change,irum);
				x1Dto.setPosition(change);
			}
		}else {
			System.out.println("그런멤버가없습니다.");
		}
	}
UPDATE는 우선 DTO에 클라이언트가 요구한 멤버의 정보를 담아주었다.
그리고 DTO가 널값인지 아닌지확인하는것으로 멤버가 있는지 없는지 확인 할 수 있다. ( 여기서 다중 조회 기능을 작성해야하는 이유가,,
이름이 겹치면 마지막 조회된 사람만 수정될 것 같다.)
그리고 나머지는 똑같다. 단지 이번에는 DAO에 클라이언트가 원하는 멤버 이름이랑 원하는 포지션 변화 이런걸 다 넣어주었기 때문이다.
만약 포지션말고 예명바꾸기,나이바꾸기가된다면, 수정할 정보를 선택하세요가 되겠지..? 그런것도이제 넣어야겠다. 


# DAO

	public int memberUpdate(String change, String irum) {
		int check=0;
		try {
			conn=ConnectionProvider.getConnection();
			sql="UPDATE X1 SET position=? WHERE name=? ";
			pstmt=conn.prepareStatement(sql);
			pstmt.setString(1, change);
			pstmt.setString(2, irum);
			check=pstmt.executeUpdate();
		}catch(SQLException e) {
			e.printStackTrace();
		}finally {
			JdbcUtil.close(rs);
			JdbcUtil.close(pstmt);
			JdbcUtil.close(conn);
		return check;
		}

간단하게 다시 sql문 작성으로 들어간다. pstmt를 두개 사용했다는 점? 말고는 다른점이없다.
이것으로 CRUD를 다하였다. 
추가적으로 중복값처리랑 음 사용자가 선택을 어떻게 뭐뭐로 할지 결정하는거 좀 더 하면 완성일 것 같다.
