1. JPA
   1. JPA Entity에서 원시타입 사용 금지
   2. Entity, Dto의 필드 사이 간격을 한 칸 띌 것
2. URI
   1. URI convention은 해당 링크의 convention을 따른다. <https://www.slipp.net/questions/79>
   2. URI prefix(base)는 entity의 복수형을 사용한다.
   3. URI는 entitiy의 복수형을 사용한다.
3. DTO
   1. Resquest, Response라는 단어는 이름에 사용 금지
   2. 중첩 클래스 쓰지 맙시다!
4. Test
   1. Test 메서드의 이름은 무조건 <https://dzone.com/articles/7-popular-unit-test-naming>의 **1번** 을 따를 것 
      > MethodName_StateUnderTest_ExpectedBehavior
5. HTTP STATUS CODE
   1. 성공 시 OK, CREATED만 사용
6. 메서드
   1. Lombok 선언 순서 convention 지킬 것
   2. Repository에서 custom 메서드의 이름에는 자료형을 사용하지 않기 ex) findUserByEmail (x) -> findByEmail (o)
   3. Service Layer의 이름 : Repository의 메서드와 통일시킬 것
   4. Controller Layer의 이름 : <https://www.slipp.net/questions/79>를 준수할 것
7. 기타
   1. 테미테르 법칙 준수
   2. validation은 Entity, Dto 모두 할 것
      > validation 로직에 대한 중복 제거는 확실히!
