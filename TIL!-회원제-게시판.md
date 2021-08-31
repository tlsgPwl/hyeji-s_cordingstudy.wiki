
의문 1.
에이젝스 어케 가져오는거임? 왜 ${ajaxData}를 쓰는거지?
그리고 뜨는 오류 /WEB-INF/views/main/main.jsp (행: [13], 열: [1]) "name"과 "value" 속성들을 포함한 "jsp:param" 표준 액션이 요구됩니다.
이게 뭐임? ...해결함
jsp와 에이젝스와 통신함 이걸 자세히 알아봐야함. 이 건, 에이젝스를 연결해주고 나서는... 해결이되었는데요. 어케 연결했는지 몰르겠어요.
그리고 뜨는 오류. 이걸 해결하다가 jsp작동구조를 알았다.
우리가 컨트롤 에프십일 해서 서버를 부르면 main.jsp가 열리도록 설정해놨잖아요?
근데 이 jsp도 순서대로 처리를 한단말이에요
중간에 jsp:include가 있으면 이건 불러오는걸 해요  그리고 다 불러오면 다시 아래줄로 차근차근 처리를 하다가 또 jsp:include만나면 처리를 한단말이에요 우리 자바에서 메서드 쓰는 것처럼요.
	<jsp:include page="/WEB-INF/views/common/header.jsp"/>
여기서 뒤에 부분에 "/"안써줘서 생긴오류엿네요..그리고jsp처리가 다 끝나면 사용자에게 보여줍니다.

다음은 id중복확인을 배울거에요.
레프트조인을 쓰는 이유?
단순하다 이너조인은 ... 탈퇴회원은 안보인다. null값있는거 빼고 출력한다
근데 우리는 아이디 삭제하면 회원정보 테이블 없앨거잖아요? 근데 동일아이디는 가입못하게하니깐 레프트조인쓰는거임

그리고 hashMap 쓰는 이유? hashmap도 키밸류, json도 키밸류
그래서 ObjectMapper의 writeValueAsString()메서드를 통해서 ajax용으로 json을 만들어준다. 그걸 셋 어트리뷰트로 전달해주면 끗



내가쓰는 datatable

/*회원관리*/
create table zmember(
  mem_num number not null,
  id varchar2(12) unique not null,
  auth number(1) default 2 not null, /*회원등급 : 0탈퇴회원, 1정지회원, 2일반회원, 3관리자*/
  constraint zmember_pk primary key (mem_num)
);
create table zmember_detail(
  mem_num number not null,
  name varchar2(30) not null,
  passwd varchar2(35) not null,
  phone varchar2(15) not null,
  email varchar2(50) not null,
  zipcode varchar2(5) not null,
  address1 varchar2(90) not null,
  address2 varchar2(90) not null,
  photo varchar2(150),
  reg_date date default sysdate not null,
  modify_date date default sysdate not null,
  constraint zmember_detail_pk primary key (mem_num),
  constraint zmember_detail_fk foreign key (mem_num) references zmember (mem_num)
);
create sequence zmember_seq;


다음과 같다. 일단 아이디정보랑 디테일한 정보가 나뉘어져잇고 이건 회원탈퇴와 탈퇴회원동일아이디재가입에 규칙을 두기 때문이다. 
그리고  멤버번호(mem_num) 기본키와 외래키로 쓰이고있다. 그래서 공백이 되면 안되고, 중복이 있어서도 안된다. 서로 참조하기 위한 키이다.
