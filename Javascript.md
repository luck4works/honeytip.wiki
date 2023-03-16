## Callback
* JS는 기본적으로 비동기 처리됨
* 이때 실행 순서를 동기적으로 컨트롤 하기 위해 callback이 사용됨
```javascript
function nice() {
    console.log("Nice to meet you!");
}

function greetings(callback) {
    console.log("Hello, ");
    callback(); // -> nice()
}

greetings(nice); // 함수명을 파라미터로 전달, ()는 쓰지 않음
```
## 변수 활용
* 선언된 변수는 ${변수명}의 형태로 호출하여 사용할 수 있다.
* `를 사용하면 문자열을 만들 때 이어서 쓸 수 있다.
```javascript
console.log(`변수명: ${변수명}`);
```