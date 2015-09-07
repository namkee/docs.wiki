Vert.x Core Manual (java)

# The Event Bus
 event bus는 Vert.x의 민감한 시스템입니다. 모든 Vert.x 인스턴스는 하나의 event bus가 있습니다. eventBus 메서드를 통해서 확인 할 수 있습니다.
 event bus는 어플리케이션이 다른 언어로 작성되었든지, 다른 Vert.x 인스턴스에 있던지 상관없이 어플리케이션 끼리 통신할수 있게 해줍니다. 
심지어는 브라우저에서 실행되는 JavaScript 클라이언트 와 도 통신할수 있게 합니다.
 분산된 peer-to-peer 형태의 다수의 서버 노드와 다수의 브라우저간의 메시징 시스템 입니다. publish/subscribe, point to point, request-response messaging를 지원합니다. 매우 간단합니다. 기본적으로 핸들러를 등록/해제하고 메시지를 전송하고/발행하는 것들을 포함하고 있습니다.

## The Theory
### Addressing
메시지는 이벤트 버스에 '주소'로 전송됩니다. Vert.x 는 잘 짜여진 주소체계는 관심이 없습니다. Vert.x에서 주소는 간단한 문자열입니다. 어떠한 문자열도 허용합니다. 하지만 네임스페이스의 의 경계를 표시하는 것과 같은 체계를 사용하는 것이 현명하겠죠.
예를들어 europe.news.feed1, acme.games.pacman, sausages, and X. 이런게 좋습니다.

### Handlers
메시지는 핸들러 안에서 수신됩니다. 핸들러에 주소를 등록해야 합니다. 서로 다른 핸들러들이 같은 주소로 등록될 수 있습니다. 하나의 핸들러가 서로다른 주소로 등록될 수 도 있습니다. 

### Publish / subscribe messaging
이벤트 버스는 메시지의 publishing을 지원합니다.
메시지들은 '주소'에 발행할 수 있습니다. 발행한다는것은 해당 주소로 등록된 모든 핸들러에게 메시지들 전달하는다는 것과 같습니다. 이것이 publish/subscribe 메시징 패턴과 비슷합니다.

### Point to point and Request-Response Messaging
이벤트 버스는 point to point 메시징을 지원합니다.
메시지는 하나의 주소로 전달됩니다. Vert.x 는 그 주소를 등록한 핸들러들중에서 딱 하나의 핸들러로만 라우팅 할겁니다. 해당 주소를 등록한 핸들러가 하나이상이라면 라운드 로빈 알고리즘으로 하나만 고르게 됩니다.
 point-to-point 메시징에서는 선택적으로 메시지가 전동될때 답변 핸들러를 명시할 수 있습니다.
메시지가 수신처에 수신되면 핸들러가 수행됩니다. 수신처에서 선택적으로 답변 메시지를 보낼것인지 결정 할 수 있습니다. 보낼거라면 답변 핸들러가 호출됩니다. 전송처에 회신이 도착하게 되면 또한 회신할 수 있습니다. 무한하게 반복될수 있습니다. 두개의 버티클들 사이에 대화하는것을 구현할 수 있습니다. 이러한 메시징 패턴을 request-response 패턴으로 불립니다.

### Best-effort delivery
Vert.x 는 메시지를 전달함에 있어 최선이고 명시적으로 메시지를 버리는 일이 없습니다. 이것을 best-effort 전달이라고 부릅니다.
그렇지만 이벤트 버스의 일부분이나 전체에서 실패가 발생한 경우 메시지를 잃어버릴 가능성은 있습니다. 만약 어플리케이션이 메시지 유실를 제어하려면 핸들러에 보장할 수 있도록 구현이 필요하고 전송부분에 회복이후에 재전송하는 구현이 또한 필요합니다. 

### Types of Messages
Vert.x에서 String이나 buffers와 같이 간단한 유형으로 메시지를 전송 할 수 있습니다. 그러나 JSON으로 메시지를 보내는 것을 권장 합니다. JSON은 생성하기도 쉽고 모든 언어를 통해서 파싱하고 읽는데도 쉽습니다. Vert.x의 lingua franca 류로 지원하고 있습니다.
그치만 강요하는건 아니니까 쓰고싶은거 쓰세요
이벤트 버스는 매우 유연하고 또한 어떤 유형의 객체도 전송할수 있습니다. 이것들을 codec 으로 지정하면 전송 가능합니다. 


## The Event Bus API
### Getting the event bus
다음과 같이 이벤트 버스의 레퍼런스를 가져다 쓸수 있습니다.

    EventBus eb = vertx.eventBus();

Vert.x 인스턴스당 하나의 event bus 인스턴스가 존재합니다. 

### Registering Handlers
가장 간단한 핸들러를 등록하는 방법은 consumer 메서드를 이용하는 것입니다.

    EventBus eb = vertx.eventBus();
    eb.consumer("news.uk.sport", message -> {
        System.out.println("I have received a message: " + message.body());
    });

메시지가 핸들러에 도착하게 되면 핸들러가 호출되고 메시지를 전달합니다. 
consumer 메서드를 호출하게되면 MessageConsumer의 인스턴스가 반환됩니다. 이 객체는 후에 핸들러를 해제하는데 쓰이거나 핸들러를 스트림과 같이 쓸수 있게 할 수 있습니다. 
대신에 consumer 메서드 호출할때 핸들러를 넘기지 않고 MessageConsumber 객체를 반환받아서 핸들러를 세팅해주는 방법이 있습니다.

    EventBus eb = vertx.eventBus();
    MessageConsumer<String> consumer = eb.consumer("news.uk.sport");
    consumer.handler(message -> {
        System.out.println("I have received a message: " + message.body());
    });

