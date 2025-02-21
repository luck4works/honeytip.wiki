* main.ts에 logger, validation pipe 설정
```js
app.userLogger(app.get(Logger)); // nests-pino라는 logger
app.useGlobalPipes(new ValidationPipe{
	whitelist:  true,
	forbidNonWhitelisted: true,
	transformOptions: {
		enableImplicitConversion: true, // 자동 타입 변환(dto->entity)
	}
})
```

* entity.ts에 선언하면 업데이트 마다 version+1 자동 수행
```js
@VersionColumn()
version: number;
```

* service.ts의 repository에 .update를 사용하면 굳이 .save를 처리하지 않아도 됨
```js
repository.update(id, updateDto);
```

* update 처리 -> createDto를 기반으로 updateDto를 만드는데, 모두 nullable로 하겠다는 의미 -> patch로 처리하기 적절해 보임
```js
export UpdateDto extends PartialType(CreateDto){}
```

* 변수명에 +를 넣으면 명시적 public 선언
