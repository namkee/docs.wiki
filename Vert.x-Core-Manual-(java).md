[Vert.x Core Manual / Java](http://vert-x3.github.io/docs/vertx-core/java/)

At the heart of Vert.x is a set of Java APIs that we call Vert.x Core

Vert.x core 는 다음의 기능들을 제공합니다.
 * Writing TCP clients and servers
 * Writing HTTP clients and servers including support for WebSockets
 * The Event bus
 * Shared data - local maps and clustered distributed maps
 * Periodic and delayed actions
 * Deploying and undeploying Verticles
 * Datagram Sockets
 * DNS client
 * File system access
 * High availability
 * Clustering

 기능면에서 core 는 꽤 로우레벨 입니다. DB에 접근하는거나 인증관련처리, 웹기반의 하이레벨의 기능들에 대한 내용은 없습니다. 원한다면 Vert.x ext(extensions)를 찾아보세요.

 Vert.x core 는 작고 가볍습니다. 원하는 부분을 그냥 쓰기만 하면 됩니다. 이미 어플리케이션이 존재한다면 단순히 내장시킬 수도 있어요. Vert.x를 사용하려고 어플리케이션의 구조를 특별하게 변경하도록 할 필요는 없습니다. 

 Vert.x 가 지원하는 모든 개발언어들에서 core를 사용할 수 있습니다. 그러나 JavaScript나 Ruby와 같은 언어에서 바로 Java API를 사용하도록 강요하지는 않습니다. 다른 개발언어는 서로 다른 규격, 문법, 방식등이 있으니 아마도 Ruby개발자에게 Java 문법은 꽤나 괴랄한 겂니다. 그래서 멋지게도(!) core Java API들을 각 개발언어별로 자연스럽게 자동 생성해놓았습니다.

이제 Vert.x core 를 core로만 지칭 합니다.
core의 다른 개념과 내용들을 이야기해보죠.


# In the beginning there was Vert.x
 [Vertex](http://vert-x3.github.io/docs/apidocs/io/vertx/core/Vertx.html) object와 친숙하지 않다면 Vert.x에서 할수 있는건 많지 않습니다! Vert.x의 관제탑입니다. 클라이언트나 서버를 생성하거나 이벤트 버스를 참조한다던가, 타이머를 세팅한다던가 등등 뭐든지 할수 있습니다.

 이제 인스턴스를 만드는 과정을 살펴볼까요? 아래와같이 간단하게 인스턴스를 생성 할 수 있습니다.

    Vertx vertx = Vertx.vertx();

 Verticle을 쓰려면..
 대부분의 어플리케이션은 싱글 인스턴스만 필요합니다. 하지만 필요하다면 여러개의 인스턴스를 생성 할 수도 있습니다. 예를들어 이벤트 버스나 다른 서버와 클라이언트 그룹들 사이를 격리 시키려고 할때 처럼 말이죠. 


## Specifying options when creating a Vertx object
Vertx Object를 생성할때 옵션을 지정할 수 있습니다. default 값이 적절하지 않은 경우에 말이죠.

    Vertx vertx = Vertx.vertx(new VertxOptions().setWorkerPoolSize(40));

 [VertxOptions](http://vert-x3.github.io/docs/apidocs/io/vertx/core/VertxOptions.html) Object는 수많은 세팅이 가능합니다. 클러스터링 관련이나 가용성관련이나 풀 사이즈등등 여러 설정을 가능하게 합니다. Javadoc 에서 상세한 세팅관련 내용을 확인하 실수 있습니다.

# Creating a clustered Vert.x object
 Vert.x 클러스터를 생성하고자 한다면 (event bus 섹션의 clustering the event bus 부분을 참고 하시기 바랍니다) 보통은 비동기식으로 변형해서 생성된 Vertx Object를 사용하게 될겁니다. 
 클러스터에서의 서로다른 Vert.x 인스턴스들이 함께 그룹으로 존재하려면 일정 시간 지연(몇초 정도)이 필요합니다. 그 지연시간동안에 쓰레드 호출이 안되는 상황은 원하는 방향이 아닙니다. 그래서 비동기식으로 처리한 결과를 전달하는 겁니다.


# Are you fluent?
 위의 예제에서 fluent API 가 사용된걸 눈치챘을지 모르겠습니다. fluent API 는 여러개의 메소드 호출이 서로 chaining 되어 있는 부분입니다. 예를 들면

    request.response().putHeader("Content-Type", "text/plain").write("some text").end();

 이런 방식이 Vert.x API 들을 통해서 흔히 나오는 방식입니다. 그러니까 이렇게 쓰면 됩니다.
 Chaining 호출은 약간 장황한 코드를 만들어 낼수 있습니다. 물론 fluent 방식을 선호하지 않는다면 강요하지 않습니다. 위의 내용은 무시하고 아래와 같이 코드를 작성할 수도 있습니다.

    HttpServerResponse response = request.response();
    response.putHeader("Content-Type", "text/plain");
    response.write("some text");
    response.end();

# Don’t call us, we’ll call you.
 Vert.x API들은 거의 대부분 event driven 방식입니다. 원하는 이벤트가 발생 했다면 Vert.x 가 event를 전송하는 방식으로 알려줄 겁니다. 이벤트는 다음과 같은 것들이 있습니다.
 * a timer has fired
 * some data has arrived on a socket,
 * some data has been read from disk
 * an exception has occurred
 * an HTTP server has received a request

 handler 를 구현해놓으면 이벤트를 다룰수 있습니다. 예를 들어 1초마다 타이머 이벤트를 발생시키려면 다음과 같이 하면 됩니다.

    vertx.setPeriodic(1000, id -> {
        // This handler will get called every second
        System.out.println("timer fired!");
    });

HTTP request를 수신하는부분은 다음과 같습니다.

    server.requestHandler(request -> {
        // This handler will be called every time an HTTP request is received at the server
        request.response().end("hello world!");
    });

Vert.x가 구현한 handler에 이벤트를 전달하는 시점에는 비동기식으로 동작하게 됩니다. 이부분이 Vert.x에서 중요한 개념으로 들어가게 됩니다.

# Don’t block me!
 정말 작은 몇몇개의 예외사항을 제외하고 Vert.x의 API는 쓰레드를 점유하지 않습니다. 응답이 즉시성을 제공해야하는 경우 즉시 응답할 것입니다. 즉시성이 필요한 경우가 아니라 이벤트를 받는 시간이 필요한 경우 보통은 핸들러를 구현해야 합니다. Vert.x API들이 쓰레드를 점유하지 않기 때문에 Vert.x 가 작은 숫자의 쓰레드만으로도 동시에 많은 처리량을 보여줍니다.
 그러나 일반적으로 쓰레드를 점유해야만 하는 API가 필요한 경우가 있습니다.
 * Reading data from a socket
 * Writing data to disk
 * Sending a message to a recipient and waiting for a reply.
 * …​ Many other situations

 위의 케이스들에서 쓰레드가 결과를 기다리는 경우에 어떤 작업도 할 수 없습니다. 사실상 쓸모없는 상황입니다. 이런 상황은 동시에 수많은 쓰레드를 점유하는 API가 사용되는 경우에, 어플리케이션이 동작을 멈춘 상태가 계속되는 문제를 막으려면 또 여러 쓰레드를 생성해야만 합니다. 쓰레드는 자체적으로 스택과 컨텍스트 스위칭에 메모리를 사용해야하므로 메모리 사용 측면에서 오버헤드를 가지고 있습니다. 
 동시성을 보장하는건 근래의 어플리케이션에서는 필수 요소 입니다. 그래서 점유하는 방식은 적절하지 않습니다. 

# Reactor and Multi-Reactor
 앞서 Vert.x API들이 Event driven 이라고 언급 했습니다. Vert.x 가 처리할 수 잇는 이벤트를 핸들러에게 전달하는 방식입니다. 대부분의 경우 Vert.x는 event loop 라고 불리는 쓰레드를 이용해서 구현된 핸들러를 호출합니다. Vert.x 나 어플리케이션의 어떤것도 event loop가 자연스럽게 각 핸들러들에 연속적으로 전달하는 과정을 점유하지 않습니다. 어떠한 점유도 없기 때문에 event loop 는 잠재적으로 엄청난 양의 이벤트를 빠른 속도로 전달 할 수 있습니다. 예를 들어 단일 event loop 가 수천개의 HTTP Request를 매우 빠르게 처리 할 수 있습니다. 

 이러한 방법을 [Reactor pattern](http://en.wikipedia.org/wiki/Reactor_pattern) 라고합니다. 아마도 Node.js 구현 예제에서 이 패턴에 관련해서 들어봤을 겁니다. 표준의 reactor 구현에서는 loop 안에서 동작하면서 모든 이벤트들을 모든 핸들러에게 전달하는 작업을 진행하는 하나의 event loop 만 존재합니다. 하나의 쓰레드로 발생할 수 있는 문제점은 실행시간에 단일 코어에서만 동작하는 것입니다. 그래서 단일 쓰레드 Reactor 어플리케이션를 멀티 코어 서버로 확장해야 합니다. 또한 많은 프로세스들을 관리하기 시작해야합니다. 

 Vert.x는 다른 방식으로 동작합니다. 단일 event loop 대신에 각각의 Vertx 인스턴스는 여러개의 event loop를 유지하고 있습니다. default로 하드웨어의 사용 가능한 코어 갯수를 토대로 갯수를 지정할수 있습니다. 물론 override 될수 있습니다. Node.js와는 다르게 단일 Vertx 프로세스는 서버에 맞게 확장 가능합니다. 이런 패턴을 여타 단일 쓰레드상의 Reactor와 구분하기 위해서 Multi-Reactor Pattern 이라고 지칭합니다.

    Note : 비록 Vertx 인스턴스가 다수의 event loop들을 유지하긴 하지만 특정한 핸들러는 동시성을 보장하며 실행되지는 않습니다. 그리고 대부분의 경우에 항상 동일한 event loop를 이용해서 호출되게 됩니다.(worker verticles 의 exception)


# The Golden Rule - Don’t Block the Event Loop
 Vert.x API는 Non-Bloking 이고 event loop는 결코 Block 되지 않음을 알고 있습니다. 그치만 핸들러를 구현하면서 event loop를 block 해야하는 상황이 있다면 어떻게 해야할 까요? 그런 상황이라면 block 된 event loop는 다른 어떤것도 할수 없는 상태가 됩니다. 그래서 Vertx 인스턴스의 모든 event loop들을 block 해버리면 어플리케이션은 멈춰서 아무것도 하지 못하게 될겁니다. 
이미 경고 했듯이 block은 하지 말아야 합니다.
block의 예는 다음과 같습니다.

 * Thread.sleep()
 * Waiting on a lock
 * Waiting on a mutex or monitor (e.g. synchronized section)
 * Doing a long lived database operation and waiting for a result
 * Doing a complex calculation that takes some significant time.
 * Spinning in a loop

 위중에 어느것이든 event loop 를 다른 작업을 하기위해 유의미한 시간동안 멈춰야 하는 상황이라면, 않좋은 단계로 즉시 가서 추가적인 명령을 기다려야 합니다.. 
그렇다면... '유의미한 시간'은 얼마만큼일까? 얼마나 걸릴까? 이건 진정 어플리케이션과 처리해야하는 동시성의 양에 달려있는 것입니다. 만약 단일 event loop 라면 1초당 10000 개의 http request를 처리하고자 하면, 하나의 request 처리에 0.1 ms 가 걸려야 합니다. 그렇다면 그보다 오래 block을 하면 안되는건 당연합니다. 

 계산이 어려운 수학도 아니므로 독자들에게 문제로 남겨두죠.

어플리케이션이 응답이 없습니다. event loop 어딘가에 block 한 무엇인가가 있다는 신호일 겁니다. 이런 문제들을 진단하기 쉽게 하기 위해서 Vert.x는 event loop 가 제대로 반환되지 않는 것을 탐지하면 자동으로 warnning로그를 남깁니다. 만약 로그에 다음과 같인 warnning이 보인다면 원인을 찾아봐야 합니다.

    Thread vertx-eventloop-thread-3 has been blocked for 20458 ms

또한 block이 발생한 위치를 정확히 찾아낼 수 있도록 stack trace 들도 제공합니다. 이 기능들을 설정하거나 변경하고 싶다면 Vertx Object를 생성하기 전에 VertxOptions Object 를 통해서 설정 할 수 있습니다.


# Running blocking code
 전쟁도 없고 배고픔도 없는 완벽한 세상에 있는것처럼 모든 API들이 비동기적으로 개발되고, 아기 토끼가 어린 양과 손잡고 햇살 가득한 푸른 초원을 거닐며 놀고 있습니다.
 하지만



