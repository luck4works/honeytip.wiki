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