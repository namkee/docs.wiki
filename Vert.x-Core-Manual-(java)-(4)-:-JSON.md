# JSON
다른 언어와 달리 Java는 JSON 을 기본으로 지원하지 않습니다. 그래서 Vert.x 어플리케이션에서 JSON 핸들링을 좀더 쉽게 하기 위해서 두개의 클래스를 제공합니다.

## JSON object
 JsonObject 클래스는 JSON 객체를 위한 클래스 입니다. JSON 객체는 기본적으로 map 으로 표현할 수 있습니다. 문자열 키와 값을 가진 map이 JSON 이 지원하는 기본적인 유형중 하나 입니다.(문자열, 숫자, 불리언)
JSON 객체는 또한 null 값도 지원합니다.

### Creating JSON objects
빈 JSON객체는 기본 생성자로 생성 할 수 있습니다. 
다음과 같이 JSON 문자열로부터도 JSON객체를 생성 할 수도 있습니다.

    String jsonString = "{\"foo\":\"bar\"}";
    JsonObject object = new JsonObject(jsonString);

### Putting entries into a JSON object
put 메서드를 이용해서 JSON 객체에 값을 추가할 수 있습니다. fluent 스타일 API이므로 put 메소드는 체인으로 연결 할 수 있습니다.

    JsonObject object = new JsonObject();
    object.put("foo", "bar").put("num", 123).put("mybool", true);

### Getting values from a JSON object
JSON 객체로부터 값을 가져오는 방법은 getXXX 메서드를 이용하는 겁니다.

    String val = jsonObject.getString("some-key");
    int intVal = jsonObject.getInteger("some-other-key");

### Encoding the JSON object to a String
encode 메서드를 이용해서 객체를 문자열 형태로 인코딩 할 수 있습니다.


## JSON Array
JsonArray 클래스가 JSON 배열을 표현할 수 있습니다.
JSON 배열은 연속하는 값들을 표현합니다.(문자열, 숫자, 불리언)
JSON 배열에는 null 값을 포함할 수 있습니다.

### Creating JSON array
빈 JSON 배열은 기본 생성자로 생성 할 수 있습니다.
다음과 같이 JSON 문자열로부터도 JSON 배열을 생성 할 수도 있습니다.

    String jsonString = "[\"foo\",\"bar\"]";
    JsonArray array = new JsonArray(jsonString);

### Adding entiries into a JSON array
JSON 배열에 add 메서드로 항목을 추가할수 있습니다.

    JsonArray array = new JsonArray();
    array.add("foo").add(123).add(false);

### Getting values from a JSON array
getXXX 메서드로 값을 가져올 수 있습니다.

    String val = array.getString(0);
    Integer intVal = array.getInteger(1);
    Boolean boolVal = array.getBoolean(2);

### Encoding the JSON Array to a String
encode 메서드로 배열을 문자열 형태로 인코딩 할 수 있습니다.