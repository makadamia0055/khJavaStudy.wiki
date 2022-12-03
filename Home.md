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