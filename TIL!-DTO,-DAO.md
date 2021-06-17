# DAO (Data Access Object)
* 데이터베이스의 data에 Access(입장)하는 트랜잭션 객체
* DAO를 쓰는 이유: 커넥션관리, 보안성, 쉬운 수정
1. 효율적인 커넥션 관리란? 웹서버는 DB를 가져올때 매번(중요) 커넥션 객체를 생성하는데, DAO를 사용하면 그 매번을 안써도 되고, 커넥션은 하나만 가져오고 그 1개가 모든 DB와 커넥션이 가능해진다.
2. DAO의 보안성이란? 도메인로직에게 DB에 CRUD하는 계층을 감추기 위해.> 
> 참고: 도메인 로직이란 도메인은 사전적으로 정보의 활동 영역이라는 뜻인데 프로그래밍에서의 도메인로직이란, 그 도메인은 '회원','강사'등의 정보이며 그것이 프로그램안에서 어떻게 활동되고 다루어지는 지를 의미한다.


***

## DAO 예제(데이터 INSERT)
* 뷰 계층에서 FriendDao friendDao=new FriendDao()로 객체를 생성하고, friendDao.insert();로 불러서 쓴다.






public class FriendDao {

	private Connection conn=null;
	private PreparedStatement pstmt=null;
	private ResultSet rs=null;
	private Scanner sc=null;
	private FriendDto friendDto=null;
	
	public void insert() {
		conn=ConnectionProvider.getConnection();
		friendDto=new FriendDto();
		sc=new Scanner(System.in);
		try {
		System.out.println("이름:");
		friendDto.setName(sc.next());
		System.out.println("전화번호");
		friendDto.setPhone(sc.next());
		System.out.println("생년월일");
		String strBirth=sc.next();	 //문자열
		SimpleDateFormat sdf=new SimpleDateFormat("yyyy-MM-dd");		
		java.util.Date birth= sdf.parse(strBirth); //Date
		friendDto.setBirth(birth);
                System.out.println(friendDto.toString());

		//String sql="INSERT INTO friend VALUES (friend_bunho_seq.nextval,?,?,SYSDATE)";
		String sql="INSERT INTO friend VALUES (friend_bunho_seq.nextval,?,?,TO_DATE(?,'YYYY-MM-DD'))";
		pstmt=conn.prepareStatement(sql);
		pstmt.setString(1,friendDto.getName());
		pstmt.setString(2,friendDto.getPhone());
		//pstmt.setDate(3, new java.sql.Date(friendDto.getBirth().getTime()));
		pstmt.setString(3, sdf.format(friendDto.getBirth()));
		
		int check = pstmt.executeUpdate();
		if(check >0) {
			System.out.println("친구가 추가 성공");
		}else {
			System.out.println("친구 추가 실패");
		}
		}catch(Exception e) {
			e.printStackTrace();
		}finally {
			JdbcUtil.close(pstmt);
			JdbcUtil.close(conn);
		}
	}

***



# DTO(Data Transfer Object) / VO라고도 함
* 뷰, CRUD메소드, 컨트롤러 계층 등 간의 데이터 교환을 위한 순수한 데이터 객체이다.
* 순수한 데이터 객체란? 그 데이터의 속성과, 그 속성을 가진 객체를 넣고 빼는 getter,setter메소드를 의미한다 추가로 toString(), equal()이 있을 수있다.


***

## DTO 예제

public class FriendDto {
	private int bunho;
	private String name;
	private String phone;
	private Date birth;
	
	public FriendDto(int bunho, String name, String phone, Date birth) {
		this.bunho = bunho;
		this.name = name;
		this.phone = phone;
		this.birth = birth;
	}
	
	public FriendDto(){}

	public int getBunho() {
		return bunho;
	}

	public void setBunho(int bunho) {
		this.bunho = bunho;
	}

	public String getName() {
		return name;
	}

	public void setName(String name) {
		this.name = name;
	}

	public String getPhone() {
		return phone;
	}

	public void setPhone(String phone) {
		this.phone = phone;
	}

	public Date getBirth() {
		return birth;
	}

	public void setBirth(Date birth) {
		this.birth = birth;
	}
}



***