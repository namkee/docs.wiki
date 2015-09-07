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

 Vert.x 가 지원하는 모든 개발언어들에서 core를 사용할 수 있습니다. 그러나 JavaScript나 Ruby와 같은 언어에서 바로 Java API를 사용하도록 강요하지는 않습니다. 다른 개발언어는 서로 다른 규격, 문법, 방식등이 있으니 아마도 Ruby개발자에게 Java 문법은 꽤나 괴랄할 겁니다. 대신에 core Java API 와 동일하게 각 언어별로 자동으로 생성했습니다. 

이제 Vert.x core 를 core로만 지칭 합니다.
core의 다른 개념과 내용들을 이야기해보죠.


# In the beginning there was Vert.x
 [Vertex](http://vert-x3.github.io/docs/apidocs/io/vertx/core/Vertx.html) object와 친숙하지 않다면 Vert.x 세상에서 할수 있는건 많지 않습니다! Vert.x의 관제탑입니다. 클라이언트나 서버를 생성하거나 이벤트 버스를 참조한다던가, 타이머를 세팅한다던가 등등 뭐든지 할수 있습니다.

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

 handler 를 구현해놓으면 이벤트를 처리 할 수 있습니다. 예를 들어 1초마다 타이머 이벤트를 발생시키려면 다음과 같이 하면 됩니다.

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
 정말 소수 몇개의 예외사항을 제외하고 Vert.x의 API는 쓰레드를 점유하지 않습니다. 
결과가 즉시성을 제공해야하는 경우에만 즉시 응답할 것입니다. 그외의 경우에는 이벤트를 수신하는 시점에 이벤트를 받아 처리할 핸들러를 그현해야만 합니다. 
Vert.x API들이 쓰레드를 점유하지 않기 때문에 작은 숫자의 쓰레드만으로도 동시에 많은 처리량을 보여줍니다.
 그러나 일반적으로 쓰레드를 점유해야만 하는 API가 필요한 경우가 있습니다.
 * Reading data from a socket
 * Writing data to disk
 * Sending a message to a recipient and waiting for a reply.
 * …​ Many other situations

위의 케이스들에서 쓰레드가 결과를 기다리는 경우에 어떤 작업도 할 수 없습니다. 사실상 쓸모없는 상황입니다. 
이런 상황은 동시에 수많은 쓰레드를 점유하는 API가 사용되는 경우에, 어플리케이션이 동작을 멈춘 상태가 계속되는 문제를 막으려면 또 여러 쓰레드를 생성해야만 합니다. 
쓰레드는 자체적으로 스택과 컨텍스트 스위칭에 메모리를 사용해야하므로 메모리 사용 측면에서 오버헤드를 가지고 있습니다. 
동시성을 보장하는건 근래의 어플리케이션에서는 필수 요소 입니다. 그래서 점유하는 방식은 적절하지 않습니다. 

# Reactor and Multi-Reactor
 앞서 Vert.x API들이 Event driven 이라고 언급 했습니다. Vert.x 가 핸들러가 이용가능한 경우 이벤트를 핸들러에게 전달하는 방식입니다. 
대부분의 경우 Vert.x는 event loop 라고 불리는 쓰레드를 이용해서 핸들러를 호출합니다. 

Vert.x 나 어플리케이션의 어떤것도 event loop를 점유하지 않습니다. event loop 는 이벤트가 도착하면 다른 핸들러에게 연속적으로 전달할 수 있습니다. 
어떠한 점유도 없기 때문에 event loop 는 잠재적으로 엄청난 양의 이벤트를 빠른 속도로 전달 할 수 있습니다. 예를 들어 단일 event loop 가 수천개의 HTTP Request를 매우 빠르게 처리 할 수 있습니다. 
이러한 방법을 [Reactor pattern](http://en.wikipedia.org/wiki/Reactor_pattern) 라고합니다. 
아마도 Node.js 구현 예제에서 이 패턴에 관련해서 들어봤을 겁니다. 
표준의 reactor 구현에서는 하나의 single event loop 만 존재합니다. single event loop 쓰레드는 loop 안에서 존재하다가 모든 이벤트가 도착하면 모든 핸들러에게 전달합니다. 
하나의 쓰레드로 발생할 수 있는 문제점은 단일 실행시간에 단일 코어에서만 동작하는 것입니다. 그래서 단일 쓰레드 Reactor 어플리케이션(예를 들면 Node.js 어플리케이션의 경우)을 멀티 코어 서버로 확장하려고 한다면 많은 프로세스들을 관리하기 시작해야만 합니다. 
Vert.x는 다른 방식으로 동작합니다. single event loop 대신에 각각의 Vertx 인스턴스는 여러개의 event loop를 유지하고 있습니다. default로 하드웨어의 사용 가능한 코어 갯수를 토대로 갯수를 지정할수 있습니다. 물론 override 할 수 있습니다. 
Node.js와는 다르게 단일 Vertx 프로세스는 서버에 맞게 확장 가능합니다. 
이런 패턴을 여타 단일 쓰레드상의 Reactor와 구분하기 위해서 Multi-Reactor Pattern 이라고 지칭합니다.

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

 위중에 어느것이든 event loop 를 다른 작업을 하기위해 유의미한 시간동안 멈춰야 하는 상황이라면, 즉시 다음 단계로 이동해서 추가적인 명령을 기다려야 합니다.
그렇다면... '유의미한 시간'은 얼마만큼일까? 얼마나 걸릴까? 이건 진정 어플리케이션과 처리해야하는 동시성의 양에 달려있는 것입니다. 만약 단일 event loop 라면 1초당 10000 개의 http request를 처리하고자 하면, 하나의 request 처리에 0.1 ms 가 걸려야 합니다. 그렇다면 그보다 오래 block을 하면 안되는건 당연합니다. 

 계산이 어려운 수학도 아니므로 독자들에게 문제로 남겨두죠.

어플리케이션이 응답이 없습니다. event loop 어딘가에 block 한 무엇인가가 있다는 신호일 겁니다. 이런 문제들을 진단하기 쉽게 하기 위해서 Vert.x는 event loop 가 제대로 반환되지 않는 것을 탐지하면 자동으로 warnning로그를 남깁니다. 만약 로그에 다음과 같인 warnning이 보인다면 원인을 찾아봐야 합니다.

    Thread vertx-eventloop-thread-3 has been blocked for 20458 ms

또한 block이 발생한 위치를 정확히 찾아낼 수 있도록 stack trace 들도 제공합니다. 이 기능들을 설정하거나 변경하고 싶다면 Vertx Object를 생성하기 전에 VertxOptions Object 를 통해서 설정 할 수 있습니다.


# Running blocking code
 전쟁도 없고 배고픔도 없는 완벽한 세상에 있는것처럼 모든 API들이 비동기적으로 개발되고, 아기 토끼가 어린 양과 손잡고 햇살 가득한 푸른 초원을 거닐며 놀고 있습니다.
 하지만.. 현실은 그렇지 않죠.
사실, 대부분, 특히 JVM 생태계는 무수히 많은 API가 동기식으로 동작합니다. 대부분의 메서드들이 block 하고 있습니다. JDBC API가 좋은 예가 되겠습니다. 본질적으로 동기식으로 동작합니다. 어떻게 하기도 힘들었을뿐더러 마법요정 가루를 뿌려도 비동기식으로 만들수는 없었습니다. 
 모든걸 비동기식으로 새로 작성하는건 너무 힘들어서 Vert.x 어플리케이션안에서 안전하게 전통적인 blocking API를 사용할수 있도록 방법을 제공하도록 했습니다. 위에서는 blocking 명령을 이벤트 루프에서 직접 사용할 수 없다고 이야기 했었습니다. 다른 중요한 작업들을 멈추지 않게 하기위해 말이죠. 어떻게 했을까요?
executeBloking 을 호출하는것입니다. 실행해야하는 blocking code 와 blocking code가 수행 완료되면 호출될 비동기식 콜백 핸들러를 넘겨주면 됩니다. 

    vertx.executeBlocking(future -> {
        // Call some blocking API that takes a significant amount of time to return
        String result = someAPI.blockingMethod("hello");
        future.complete(result);
    }, res -> {
        System.out.println("The result is: " + res.result());
    });

기본값으로 만약 executeBlocking 이 동일한 context 에서 여러번 호출되면(예를 들어 동일한 버티클 인스턴스) 다른 excuteBlocking이 연속으로 실행됩니다.(즉, 다른것 수행후 한번)
 만약 실행 순서에 관여하고 싶지 않다면 executeBlocking 호출할때 ordered 를 false로 넘겨주면 됩니다. 이러한 경우에 worker pool 에서 병행 실행됩니다. 
blocking code를 실행하는 또다른 방법은 worker verticle을 사용하는 겁니다. worker 버티클은 항상 worker pool 의 쓰레드에서 실행 됩니다. 

# Verticles
Vert.x 는 간단하고, 확장가능하고, actor 기반 배포와 동시성모델로부터 출발 했습니다. 직접 모든걸 작성해야만 했던 상황에서 벗어나게끔 하려는 시도입니다. 
이 모델은 모든것이 선택적입니다. Vert.x 는 원하지 않은 방법으로 어플리케이션을 만들도록 강요하지 않습니다.
 엄격한 Actor 모델 구현을 하도록 강요하는 것은 아니지만 동시성, 확장성, 배포에 있어서 특별히 준수해야할 것들은 있습니다. 
이 모델을 사용하려면 몇개의 버티클로 코드를 작성해야 합니다.
버티클은 Vert.x에 의해 배포되고 실행되는 코드의 덩어리입니다. Vert.x가 지원하는 어떤 언어로도 작성할 수 있습니다. 단일 어플리케이션이더라도 여러개의 언어로 쓰여진 버티클이 포함될 수 있습니다.
 Actor 모델에서 actor와 버티클이 유사하다고 생각할 수 있습니다.
하나의 어플리케이션은 같은 Vert.x 인스턴스에 동시에 많은 버티클 인스턴스로 구성됩니다. 다른 버티클 인스턴스들은 이벤트 버스에 메시지를 전송해서 통신가능합니다.

## Writing Veticles
버티클 클래스는 Verticle interface를 구현해야 합니다. 보통 추상 클래스 AbstractVerticle을 상속해서 구현 합니다.
다음과 같이 구현할 수 있습니다.

    public class MyVerticle extends AbstractVerticle {
    
        // Called when verticle is deployed
        public void start() {
        }
    
        // Optional - called when verticle is undeployed
        public void stop() {
        }
    }

예제에서 처럼 start 메서드를 override 합니다. 
Vert.x 가 버티클을 배포하면 start 메서드를 호출 합니다. 메서드가 수행 완료되면 버티클은 시작된 상태로 인식됩니다.
또한 선택적으로 stop 메서드를 override 할수 있습니다. Vert.x가 undeploy하는 시점에 호출되며 메서드가 수행 완료되면 버티클은 중지된 상태로 인식됩니다.

## Asynchronous Verticle start and stop
버티클이 시작되면 무엇인가 수행할 것이 있는 경우가 있을겁니다. 실행하는데 몇초가 걸리지만 실행 완료되기 전까지는 버티클이 배포완료된것으로 인식되지 않아야 하는 경우가 바로 그럴겁니다. 예를 들면 start메서드 안에서 다른 버티클들을 배포해야 하는경우도 그렇습니다. 
 Golden Rule을 어기지 않기 위해서는 start 메서드에서 다른 버티클들을 배포하기위해서 block해서는 안됩니다. 
그럼 어떻게 해야 할까요?
해결법은 비동기식 start메서드를 구현하는 방법이 있습니다. Future 파라미터를 필요로 합니다. 메서드가 버티클을 리턴하면 배포완료되었다고 인식되지 않게됩니다. 후에 모든 필요한 작업들이 완료되고 나면 Futrue의 complete메서드를 호출 할수 있습니다. 이 호출이 완료되었다는 신호입니다.

public class MyVerticle extends AbstractVerticle {

  public void start(Future<Void> startFuture) {
    // Now deploy some other verticle:

    vertx.deployVerticle("com.foo.OtherVerticle", res -> {
      if (res.succeeded()) {
        startFuture.complete();
      } else {
        startFuture.fail();
      }
    });
  }
}

비슷하게 stop메서드도 비동기식으로 구현할 수 있습니다.
public class MyVerticle extends AbstractVerticle {

  public void start() {
    // Do something
  }

  public void stop(Future<Void> startFuture) {
    obj.doSomethingThatTakesTime(res -> {
      if (res.succeeded()) {
        startFuture.complete();
      } else {
        startFuture.fail();
      }
    });
  }
}

INFO: 버티클에 의해서 시작된 자식 버티클을 수동으로 stop메서드에서 undeploy 할 필요는 없습니다. Vert.x 가 부모가 undeploy 하면 자식 버티클은 자동으로 undeploy 합니다.


## Verticle types
3가지 유형의 버티클이 있습니다.
### Standard vertilces
 일반적인 유형의 버티클입니다. 항상 이벤트 루프 쓰레드를 이용해서 실행됩니다. 다음 섹션에서 다룹니다.
### Worker Verticles
 worker pool의 쓰레드를 이용해서 수행합니다. 하나 이상의 쓰레드에서 동시에 수행되지 않습니다.
### multi-threaded worker verticles
 worker pool의 쓰레드를 이용해서 수행합니다. 하나 이상의 쓰레드에서 동시 수행 될 수 있습니다.

## Standard Verticles
일반 버티클은 생성되고 start 메서드가 이벤트루프에의해서 호출될때 이벤트루프 쓰레드에 할당됩니다. core API 의 이벤트 루프에서 제공하는 핸들러를 사용하는 메서드를 호출하게 되면 같은 이벤트 루프에서 실행합니다. 
 버티클 인스턴스안의 구현된 코드들이 항상 같은 이벤트 루프에서 실행하는 것을 보장한다는 의미입니다.(코드 안에서 쓰레드를 생성하고 호출하지 않는한!)
 그러므로 어플리케이션의 모든 코드들은 싱글 쓰레드로 돌아가는것만 고려해서 작성할수 있고 Vert.x는 오로지 쓰레드와 확장에만 신경쓰게됩니다. 동기화처리나 volatile은 더이상 신경쓰지 않아도 됩니다. 그리고 multi-thread 어플리케이션을 개발하면서 고려해야 했던 전통적인 데드락을 방지하기 위한 수작업이나 경쟁상황을 피하기 위한 수많은 고민들로부터 해방될 수 있습니다.

##Worker Vertilces


