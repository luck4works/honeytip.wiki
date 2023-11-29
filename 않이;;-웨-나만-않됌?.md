## Gradle - QueryDSL 설정(Groovy)

### 대체 웨?
* 시중에 나온 설정법 대부분은 (그 오래된 플러그인을 사용하는) 인텔리J이며, 이클립스라고 나온 것도 되는게 없다.
* 유일하게 되는건 다음 코드로(수 십 시간의 삽질 끝에 찾아낸), Gradle Task -> Build 하여 Q class를 생성한다.
* clean 안해도 Q 클래스 패키지를 삭제하고 다시 만들어 주는 것으로 보인다.
```groovy
def qClassPath = 'src/main/querydsl'
sourceSets { 
   main.java.srcDirs qClassPath
}
tasks.withType(JavaCompile) { 
   options.generatedSourceOutputDirectory = file(qClassPath) 
}
```

### 그래서 뭐?
* 엔티티가 변경될 때 마다 Q클래스를 다시 생성해야 하는데, 문제는 위 방법이 시간이 넘나 오래 걸린다는 것
* 또한 본래 Q파일은 버전 관리에서 제외해야 하는데, 편의상 포함해서 쓰고 있었고, 순수 소스만 버전관리 하는 경우 Gradle Task -> Build 는 오류가 난다는 것
* 이걸 그나마 해결한 방법은 Gradle Task -> Classes 로, Q파일이 없으면 생성해 주고, 시간도 Build에 비해 훨씬 적게 걸린다. 땅땅땅.

### 거기서 거기긴 한데
* 쬐끔 더 수정해 보았다
* 이렇게 하면 조금 더 나아 보인다. 거기서 거기지만
* 대체 왜 그래들은 하위 폴더만 삭제하기가 안되는걸까?
```groovy
task createQclasses(dependsOn:compileJava){
	group 'build'
	description 'Create Q classes for QueryDSL'
	
	def qClassPath = 'src/main/querydsl'
	
	compileJava {
		options.generatedSourceOutputDirectory = file(qClassPath)
	}
	
	sourceSets { 
   		main.java.srcDirs qClassPath
	}
}
```

## Q class 문제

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