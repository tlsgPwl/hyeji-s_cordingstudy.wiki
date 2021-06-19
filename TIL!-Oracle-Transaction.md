# Having
* 형식: SELECT 필드명 FROM 테이블명 WHERE 조건 GROUP BY 집계구문 HAVING 집계의 조건 ORDER BY desc;
* 특징 Group BY 함께 사용되어짐. WHERE절에서 그룹에 조건을 추가할 수 없으니 GroupBy뒤에서 WHERE절에 집계조건을 부여.

# DELETE
* DELETE문은 WHERE 조건절 안의 원하는데이터를 삭제할때 쓰는 DML 명령문
* 형식: DELETE FROM 테이블명 WHERE 필드이름=데이터값;
* 특징: 공간은 남아있고 원하는 데이터만 삭제가 되어서, 되돌리기가 가능하다.
차이점* : TRUNCATE문은 테이블 제외 데이터가 전체삭제 되고 되돌리기가 불가능하며, DROP문은 테이블과 객체 전부 삭제하는 명령문이다.

# TRANSACTION과 TCL(TRANSACTION CONTROL LANGUAGE)
## TRANSACTION 특징
* 트랜젝션(UPDATE, INSERT, DELETE...)이란 분할이 안되는 한개의 문장 단위의 SQL문으로 TCL은 그걸 제어하는 문장이다.
* 4특징: 원자성(제대로실행되던지 안되던지 둘중하나임) 일관성(트랜젝션 후 없던 문제 생기면 안된다.) 고립성(실행시 트랜잭션끼리 영향주면 안된다.)  지속성(갱신후 영원히 지속된다) SELECT는 특이해서 특정 문법만 해당한다.
##  TCL(COMMIT,ROLLBACK,SAVEPOINT)의 특징: 
COMMIT,ROLLBACK 사용 이전 : 트랜젝션이 메모리버퍼에만 영향을 미쳤으므로 변경이전으로 되돌아가기 가능,변경사항은 SELECT문으로 확인가능, 변경된 행은 다른 사용자가 변경사항을 볼수 없고, 조장할수 없다. 
COMMIT이후 : 변경사항이 반영되고 ROLLBACK할수 없으며, 다른 사용자들이 적용된 사항을 모두 볼 수 있으며, 관련행 조작이 가능해집니다. 
ROLLBACK이후 : 변경사항이 취소되며, 다른 사람들이 적용된 사항을 모두 볼수 있으며 관련행 조작이 가능해진다.
SAVEPOINT : 특정 지점까지만 COMMIT되고 그 이후로는 롤백이 됨. 
DML문장 사용하고 DDL문장 실행시 자동으로 COMMIT됨.
데이터 베이스를 정상적으로 접속종료시 트랜잭션이 자동으로 COMMIT됨
애플리케이션 이상으로 DB접속끊기면 자동으로 ROLLBACK됨
