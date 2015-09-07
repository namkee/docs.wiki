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

클러스터링된 이벤터 버스에 핸들러를 등록할때는 클러스터의 모든 노드들에 등록될때까지 조금 시간이 걸립니다. 클러스터의 모든 노드들에 등록이 완료되었음을 노티받으려면 완료핸들러를 MessageConsumer 객체에 등록하면 됩니다. 

    consumer.completionHandler(res -> {
        if (res.succeeded()) {
            System.out.println("The handler registration has reached all nodes");
        } else {
            System.out.println("Registration failed!");
        }
    });


### Un-registering Handlers
 핸들러 등록을 해제하려면 unregister 메서드를 호출하면 됩니다. 클러스터링된 이벤트 버스에서 해제할경우 모든 노드에 전파될때까지 시간이 걸립니다. 완료 노틸를 받으려면 핸들러를 명시해줍니다.

    consumer.unregister(res -> {
        if (res.succeeded()) {
            System.out.println("The handler un-registration has reached all nodes");
        } else {
            System.out.println("Un-registration failed!");
        }
    });

### Publishing messages
메시지를 발행하는 것은 간단합니다. publish 메서드에 주소와 데이터를 넘겨주면 됩니다. 

    eventBus.publish("news.uk.sport", "Yay! Someone kicked a ball");

news.uk.sport 주소를 등록한 모든 핸들러에 메시지가 전달될겁니다.

### Sending messages
메시지를 전송하는것은 주소를 등록한 핸들러중에서 오직 하나의 핸들러만 받게 됩니다. 이건 point-to-point메시징 패턴입니다. 라운드로빈 방식으로 수신할 핸들러가 정해집니다. 

    eventBus.send("news.uk.sport", "Yay! Someone kicked a ball");

### Setting headers on messages
이벤트 버스를 이용해서 메시지를 전송 할때 헤더를 포함시킬수 있습니다.
전송이나 발행 시점에 DeliveryOptions를 제공해서 전달 할 수 있습니다.

    DeliveryOptions options = new DeliveryOptions();
    options.addHeader("some-header", "some-value");
    eventBus.send("news.uk.sport", "Yay! Someone kicked a ball", options);

### The Message object
메시지 핸들러를 통해서 전달받는 객체는 Message 입니다. body메서드로 전송/발행된 메시지 값을 가져올수 있습니다. 헤더는 headers메서드를 통해 확인 할 수 있습니다.

### Replying to messages
때론 메시지를 전송하고 수신처로부터 응답을 받고 싶은 경우가 있습니다. Request-Response패턴으로 알려져 있습니다.
메시지 전송시에 응답핸들러를 명시해주어야 합니다. 수신처에서 메시지를 받으면 reply 메서드를 호출해서 응답을 보낼 수 있습니다. 그러면 메시지 발송부분에서는 응답 핸들러를 통해서 응답 메시지를 확인 할수 있습니다.
예제를 보면 좀더 명확합니다.
#### 수신 부분 :

    MessageConsumer<String> consumer = eventBus.consumer("news.uk.sport");
    consumer.handler(message -> {
        System.out.println("I have received a message: " + message.body());
        message.reply("how interesting!");
    });

#### 발송 부분 :

    eventBus.send("news.uk.sport", "Yay! Someone kicked a ball across a patch of grass", ar -> {
        if (ar.succeeded()) {
            System.out.println("Received reply: " + ar.result().body());
        }
    });

응답은 또한 다시 응답을 보낼수 있으므로 두 부분 사이에 여러번의 대화를 생성할 수 있습니다. 

### Sending with timeouts
메시지를 전송하면서 응답핸들러를 명시한경우 여기에 타임아웃을 설정 할 수 있습니다. 만약 응답이 그시간안에 이루어지지 않으면 응답핸들러는 실패로 취소됩니다. 기본 값은 30초입니다.

### Send Failures
메시지는 아래와 같은 이유들로 전송에 실패 할 수 있습니다.
* 메시지를 전송할수 있는 핸들러가 없는 경우 \
* 수신부분에서 명시적으로 fail 시킨경우
위의 모든 경우에 응답핸들러는 특정 실패를 가지고 실행 됩니다.

### Message Codecs
이벤트 버스를 거쳐서 어떠한 형태의 객체도 전송할수 있습니다. 그러기 위해서는 message codec을 정의하고 등록해야 합니다.
메시지 코덱은 메시지의 전송/발행 시점에 이름과 당신이 정의한 DeliveryOptions 에서의 이름을 가집니다. 

    eventBus.registerCodec(myCodec);
    DeliveryOptions options = new DeliveryOptions().setCodecName(myCodec.name());
    eventBus.send("orders", new MyPOJO(), options);

만약 특정 유형을 지속적으로 사용하고자 하는경우 default 코덱으로 등록할 수 있습니다. 이를 통해서 매번 전송할때마다 코덱을 지정해줄 필요가 없습니다. 

코덱을 해제하려면 unregisterCodec메서드를 이용하세요.
메시지 코덱은 encode와 decode할때 같은 타입으로 지정할 필요는 없습니다. 예를 들어 전송할 때 MyPOJO 클래스로 코덱을 쓰는 경우라 하더라도 전송된 결과는 MyOtherPOJO클래스로 도착할 수 있습니다.

### Clustered Event Bus
이벤트 버스는 단일 Vert.x 인스턴스 안에만 존재하는 것은 아닙니다. 다른 Vert.x 인스턴스들과 클러스터링 하게되면 네트워크상에 하나의 분산된 이벤트 버스로 형성될 수 있습니다. 

### Clustering programmatically
Vert.x 인스턴스를 클러스터링으로 설정하고 클러스터링된 이벤트버스를 가져올 수 있다. 

    VertxOptions options = new VertxOptions();
    Vertx.clusteredVertx(options, res -> {
        if (res.succeeded()) {
            Vertx vertx = res.result();
            EventBus eventBus = vertx.eventBus();
            System.out.println("We now have a clustered event bus: " + eventBus);
        } else {
            System.out.println("Failed: " + res.cause());
        }
    });

또한 ClusterManager를 classpath 상에 구현해 놓아야 한다. 예를들어 기본값은 HazelcastClusterManager 다.

Clustering on the command line

You can run Vert.x clustered on the command line with

vertx run my-verticle.js -cluster
Automatic clean-up in verticles
If you’re registering event bus handlers from inside verticles, those handlers will be automatically unregistered when the verticle is undeployed.