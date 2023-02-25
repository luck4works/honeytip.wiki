## 작성중
* objectNode(jsonobj) -> .toString() -> jsonStr
* jsonStr -> ObjectMapper.readValue(jsonStr, .class) -> javaobj (deserialize)
* javaobj -> ObjectMapper.writeValueAsString(javaobj) -> jsonStr (serialize)
* 궁금한거
  + json object <-> java object 방법
  + jsonStr -> objectNode 방법 (jsonNode로는 .readTree로 되는데, jsonNode와 objectNode는 좀 다르다)
  + json object에서 jsonNode, objectNode, JSONObject, JSONArray 등등의 차이

![image](https://user-images.githubusercontent.com/50008965/221347168-4e896133-c259-4221-acf0-bea5ae099f28.png)