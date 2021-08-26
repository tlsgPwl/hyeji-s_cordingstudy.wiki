모델2 서블릿에서의 CRUD를 살펴보자.
서블릿 이름이 괜히 컨트롤러가 아니다. 액션맵과 리턴으로 jsp와 서로 부르며, 
코드로 VO와 DAO와 서로 연결한다. 
# C
1. createForm
WEB-INF에 있어서 접근이 차단된 writeForm.jsp를 경로 반환해줘야한다.
따로 넣어줄 정보는 현재 존재하지않는데 넣어야하는 경우.
2. create
1에서 writeForm으로 포워드된 클라이언트가 form작성 후 그걸 action="write.do"로 보낸다. 그건 액션맵을 통해서 WriteAction으로 포워드 되어진다. form으로 온 클라이언트 정보는 현재 vo에도 없고, dao도 없고 오로지 서블릿만 가지고 있다. 그것도 request정보로. 근데 서블릿의 코드는 그걸 연산하는 애가 아니고 vo와 dao랑 조정하는 애다. 여기서 vo객체생성해서 setter해주고, 그걸 dao에게 보내준다. dao는 vo정보를 받아서 연산하는데 그 정보는 return 된다. 여기서 return은 왜...어떻게 이렇게 되는지는 모르겠는데 아무튼 된다. 궁금증 : 리턴 링크 되나요..? 값가져다주는거아닌데..서블릿이라 되는건가..? String이 간다는데 이게 뭔지 모르겟다...ㅜㅠ


# R
list작업이 선행되어져야한다. list작업을 하면 링크를 통해서 detail.do?num=1이런식으로 보내게 되는데, 액션맵을 보면 detail.do는 DetailAction으로 보낸다. 이게 R의 서블릿이다.
1. Detail
이건 Form서블릿이 따로 잇거나하진 않는다. 그냥 보여주기만 하면 되잖아. 그래서 폼 jsp로 이어줄 필요가 없으니까 하나만 있는거에요. 
여기서 아까 request로 받아온 num을 객체에 넣어서 DAO해서 정보 받아온걸 VO에 넣어서 그걸 setAttribute해준다. 난 근데 아직 setAttribute가 여기서 무슨일을 하는지 모르겟다. 궁금증 : setAttribute는 여기서 뭘하는건가요..? vo를 저장해서 주는건가요? 리턴으로..? 아무튼 jsp는 이 setAttribute로 무사히 받아서 사용해서 클라이언트에게 출력해준다. 


