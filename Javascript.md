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
