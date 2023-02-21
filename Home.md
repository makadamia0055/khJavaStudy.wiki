자습과 수업에서 배운 것 두서 없이 간결하게 쓰는 페이지
====================
22-11-23
--------
* protected로 상속 받았더라도 직접 new로 사용할 수는 없고 super()로 사용해야한다.

22-11-24
-----------
* 메소드 오버로딩의 조건 매개변수의 타입, 갯수, '순서'

22-12-01
------------------
* list.forEach() 리스트나 셋 등 컬렉션 순회할 때 사용
* 람다식과 사용하면 더 간편
* list.forEach(i->....)
* stream관련
* .filter(i->i%2==1) 거름기
* .map(i-> i*i) 매칭기 (바꾸기)
* .collect(Collectors.toList()); 모으기 원하는 컬랙션 개체로 리턴

* class .getDeclaredConstructors(); 클래스에 정의된 생성자Constructor 들을 []로 리턴
* class .getMethods(); 클래스에 정의된 매서드Method들을 []로 리턴 300제 65번

22-12-02
-------------------
* 공부하다가 나온 키워드 정리
* Stack 레퍼런스
* heap 해시코드
* heap의 풀(pool)
* String Pool https://sabarada.tistory.com/137  https://2jinishappy.tistory.com/293

https://gist.github.com/ihoneymon/652be052a0727ad59601

22-12-03
---------------------
공부하다가 나온 키워드 정리
CBV(값 복사)
mutabla / immutable https://bluishhot-star.tistory.com/22
java 에서 String은 immutable


22-12-10
---------------------------
클래스 내부에서 로컬 변수(필드)를 로컬 클래스(클래스 내부의 클래스)에서 사용할 경우 로컬변수는 final 특성을 가지게 된다. 
아마도 함수적인 지향 때문에 그러한 것 같다.

내부 클래스에서 바깥 클래스 접근 방법.
바깥 클래스 명.this
그냥 내부클래스 내에서 this는 내부클래스 자신을 말하지만 상위클래스명.this는 바깥 상위클래스 객체를 가리킴
class A{
 class B{
A.this => 바깥 A
this => B
}

22-12-21
----------------------------------------------------
sql trigger
mysql 기준으로 trigger에서 new데이터 수정 자체를 막는 기능은 없는 것 같다(선생님 찾아본 결과)
after에서는 new데이터에 수정이 불가능하지만
before에서는 new데이터에 수정이 가능하다고 한다.


https://girrr.tistory.com/126
https://inpa.tistory.com/entry/MYSQL-%F0%9F%93%9A-%ED%8A%B8%EB%A6%AC%EA%B1%B0
https://vvshinevv.tistory.com/42

22-12-22
-----------------------------------------------------
mysql에서 지역변수의 초기화를 default 에서 프로시저의 매개변수을 가지고 시도해봤는데 제대로 되지 않았다. 아마 로딩 되는 시점의 차이가 있어서 안되는 것 같다.

https://dev.mysql.com/doc/refman/8.0/en/stored-program-variables.html

문법에서 막아놨다고 함.

22-12-26
---------------------------------------------------------
https://junghyungil.tistory.com/96


22-12-28
---------------------------------------------
https://leeheefull.tistory.com/m/40
java 이뮤터블 에 대한 상세

22-12-29
---------------------------------------------
javascript의 메모리구조, 작동방식
https://charming-kyu.tistory.com/19

23-01-01
--------------------------------------------
https://st-lab.tistory.com/41?category=830901

23-01-03
----------------------------------------------------
https://m.boostcourse.org/ 강의 사이트들

23-01-04
-----------------------------------------------------
css에서 table>tr 부모 자식관계 성립 안함. 
table의 자식으로는 thead, tbody, tfoot만 존재. 이걸 안써도 직계 자식은 쟤네 뿐인걸 보면 생략되어도 존재한다고 치는듯.
https://seulbinim.github.io/WSA/table.html

23-01-20
----------------------------------------------------
JS에서 변수의 묵시적 선언도 가능(var let const 없이 이름만 가지고 선언) 하지만 스코프 때문에 추천하지 않음
JS는 동적바인딩이 일어나는 언어. 즉, 런타임시 변수의 값에 의해 동적으로 데이터형이 결정됨.



23-02-21
---------------------------------------------------------------------------
HttpSession의 생명주기, tomcat에 관한 이야기들
HttpServletRequest에 있는 Session 은 세션 전체가 아니라  세션의 ID 값에 해당.
서버에서는 해당 req에 있는 Session id를 받으면 Session이 있는지 여부를 살피고 있으면 그 세션을 리턴함.
아니면 세션 생성해서 리턴

https://soon-devblog.tistory.com/2
