### QueryDSL
* where절 조건을 컴마로 여러 개를 한꺼번에 줄 수 있다.
* 이를 활용하여 BooleanBuilder 보다는 BooleanExpression을 적극 활용
-> 문제는 null을 리턴하면 or 조건이 동작하지 않는다. 따라서 결국 BooleanExpression들을 취합하는 BooleanBuilder를 만들어서 where 절에 넣는 형태로 써야 한다.
* 되는게 없다