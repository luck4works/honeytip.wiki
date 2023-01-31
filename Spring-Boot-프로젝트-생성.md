## 권장하는 프로젝트 구조
### :rocket: 컨트롤러 관련
* 화면이 나오는 친구들은 일반 컨트롤러
* 화면이 없는 친구들은 rest 컨트롤러
### :rocket: 도메인(엔티티/레파지토리) 관련
* 도메인 패키지 밑에 엔티니와 레파지토리를 함께 위치
* dto와 엔티티를 엄격하게 구분
* 도메인(엔티티)에서 비즈니스 로직을 처리하자.
* 서비스는 트랜잭션과 도메인 간의 순서만 보장해 주면 된다.
### :rocket: 기타
* Auditing 클래스를 extends 하여 생성/수정 시간 추가

## 권장하는 클래스 구조
### :rocket: 단점
* 지나치게 lombok 의존적이 된다
### :rocket: DTO/entity
* @Getter만 사용한다.
* @Setter는 안쓰고 생성자 또는 @Builder로 만든다.
* DTO는 @Builder를 사용 시 기본생성자가 없어도 되는듯 하다
* JPA의 entity는 @Builder를 사용하려면 기본 생성자가 있어야 한다.(@NoArgsContructor 사용)
### :rocket: controller
* @RequiredArgsConstructor는 final을 붙여야만 생성자를 만들어준다.
* 컨트롤러에서 @Autowired 대신 @RequiredArgsConstructor + final 사용하여 주입한다.
### :rocket: annontaion
* 폼 데이터를 컨트롤러에서 받을 때는 @ModelAttribute를 사용하거나 객체로 그냥 받음
* ajax의 JSON.stringify된 데이터를 받을 때는 @RequestBody로 받음
### :rocket: QuseryDSL
* where절 조건을 컴마로 여러 개를 한꺼번에 줄 수 있다.
* 위의 내용을 활용하여 booleanBuilder 보다는 booleanExpression을 적극 활용