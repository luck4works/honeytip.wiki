## Annotation 활용

### @RequiredArgsConstructor
* final을 붙여야만 생성자를 만들어준다.
* 컨트롤러에서 @Autowired 대신 @RequiredArgsConstructor + final 사용하여 주입하는 방식을 권장

### @ModelAttribute
* 컨트롤러에서 DTO 받을 때 사용하거나, 없어도  객체로 그냥 받음
* 특수한 경우에는 선언하고 mapping해 주어야 한다.
* ex) 폼에 list 형태의 데이터를 받는 경우
```java
public class A {
	String val1;
	String val2;
}

public class B {
	String val1;
	List<A> val2;
}

public String send(@ModelAttribute(value = "A") B list){
	...
}
```

### @RequestBody
* ajax 등으로 전송되는 json 데이터를 받을 때 사용

## 기타

### DTO vs VO vs Entity
* 출처  
https://tecoble.techcourse.co.kr/post/2021-05-16-dto-vs-vo-vs-entity/
* 세 객체 비교

|분류|DTO|VO|Entity|
|:---:|:---:|:---:|:---:|
|용도|레이어 간 데이터 전송|값 표현|DB 테이블 매핑|
|상태 변경|가능|불가|가능|
|로직 포함|불가|가능|가능|

### Spring Boot Test
* 다 필요 없고 @SpringBootTest 랑 assertThat/assertEquals 만 활용하면 된다

```java
@SpringBootTest
public class ApiControllerTest {

    @Test
    public void 간단테스트() throws Exception {

        //예상
        Long id = 1L;
        Article expected = new Article(id, "가", "1");

        //실제
        Article article = articleService.show(id);

        //비교
        assertEquals(expected.toString(), article.toString());

    }
}
```
### response 객체에 상태값 넣어서 보내기
```java
public ResponseEntity<Article> update(@PathVariable Long id, @RequestBody ArticleForm dto) {
	Article article = dto.toEntity();
	Article target = articleRepository.findById(id).orElse(null);
	if(target==null || id!=article.getId()) {
		return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(null);
	}
	Article updated = articleRepository.save(article); 
	return ResponseEntity.status(HttpStatus.OK).body(updated);
}
```
### uncheck warning 처리
```java
ArrayList<Person> persons = new ArrayList<>();
Serializable serializable = intent.getSerializableExtra("persons");
if (serializable instanceof ArrayList<?>) {
    for (Object obj : (ArrayList<?>) serializable) {
        if (obj instanceof Person) {
            persons.add((Person) obj);
        }
    }
}
```
### uncheck warning 처리2
```java
List<?> objectList = (ArrayList<?>) map.get("list");
for(Object obj : objectList) {
	dtoList.add((RisksTempResultDTO) obj);
}
```
### Model 사용
* Controller에서 폼 데이터를 받을 때 DTO 대신 Model로 받아도 된다고 한다!
* 마치 Map 처럼 동작한다고 한다!