모델2 서블릿에서의 CRUD를 살펴보자.
1. create
WEB-INF에 있어서 접근이 차단된 writeForm.jsp를 경로 반환해줘야한다.
	@Override
	public String execute(HttpServletRequest request, HttpServletResponse response) throws Exception {
		
		//JSP 경로 반환
		return "/WEB-INF/views/writeForm.jsp";
	}


 