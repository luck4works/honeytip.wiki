### QueryDSL
* where절 조건을 컴마로 여러 개를 한꺼번에 줄 수 있다.
* 이를 활용하여 BooleanBuilder 보다는 BooleanExpression을 적극 활용
* 문제는 모든 BooleanExpression이 null을 리턴하면 or 조건이 동작하지 않는다
* 따라서 결국에는 BooleanExpression들을 취합하는 BooleanBuilder를 만들어서 where 절에 넣는 형태로 써야 한다.
* 뭐 하나 쉽게 되는게 없다.

### 빌드 문제
* Q class는 원래 소스에 포함 시키면 안되고, 각 개발자 별 환경에서 소스 pull 후에 빌드를 통하여 생성해서 써야 한다.
* 그러면 pull 받은 후에는 Q class가 없어서 오류가 나고 빌드가 안된다 아주 훌륭하다 ^^b
* Q class 전체 삭제 후 만든 gradle task를 실행하면 다행히 어느 정도 해결되는 듯하다.