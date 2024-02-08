### batch insert(saveAll)
* 메모리에서 돌아가는 h2는 적용해도 의미없음
* postgres의 경우는 reWriteBatchedInserts=true이며, url에 넣는 것은 작동하지 않는 것으로 보임
* hikari.data-source-properties에 넣어야 동작하는 것으로 보임
* IDE 로그에서는 평문으로 로그가 찍히고(로그 레벨을 낮추면 보인다고 함), 실제로는 DB의 sql 로그에서는 multi value insert로 나타남
* @GenervatedValue 전략 identity에서 안되는 건 누구나 알고 있다.
* reWriteBatchedInserts 보다는 batch_size가 속도에 더 영향을 많이 끼치는 것으로 보인다.
```yml
spring:
  datasource:
    url: jdbc:postgresql://yourDB
    driver-class-name: org.postgresql.Driver  
    username: your
    password: account
    hikari:
      data-source-properties:
        reWriteBatchedInserts: true
  jpa:
      properties:
        hibernate:
          jdbc:
            "[batch_size]": 100
            "[order_inserts]": true
            "[order_updates]": true
```