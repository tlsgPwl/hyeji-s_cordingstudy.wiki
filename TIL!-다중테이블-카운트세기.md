SELECT 테이블별칭.카운트별칭,테이블별칭.카운트별칭,테이블별칭.카운트별칭
     FROM
           ( select count(*) 카운트별칭 from 테이블명 조건(선택) ) 테이블별칭
        ,  ( select count(*) 카운트별칭 from 테이블명) 테이블별칭
        ,  ( select count(*) 카운트별칭 from 테이블명) 테이블별칭

이거 내가 이렇게 씀

--이게 검색어 하나로 검색 가야함 그래야지 뉴스 카운트 보고 넣고, 레시피카운트 보고 넣고 해서 게시판 나오게함
select n.news_count, b.recipe_count 
from 
( select count(*) news_count from news_board Where news_title Like '%ㄱ%' or news_content Like '%네%')n,
( select count(*) recipe_count from recipe_board b join member m on b.mem_num = m.mem_num where b.title like '%ㄱ%' or b.content like '%ㄱ%' or id like '%1%')b;
