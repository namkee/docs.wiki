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
 worker 버티클은 일반 버티클과 비슷하지만 event loop를 사용해서 실행되지 않습니다. Vert.x worker thread pool에 있는 쓰레드를 이용합니다. 
 Worker 버티클은 blocking code를 호출하기 위한 용도로 설계되었습니다. 결코 이벤트 루프를 block하지 않습니다.
blocking code를 수행하는데 worker 버티클을 이용하지 않고 싶다면 inline blocking code 를 사용할 수 있습니다.
버티클을 worker버티클로 배포하고 싶다면 setWorker 메서드를 사용하세요.

    DeploymentOptions options = new DeploymentOptions().setWorker(true);
    vertx.deployVerticle("com.mycompany.MyOrderProcessorVerticle", options);

Worker 버티클 인스턴스는 결코 하나 이상의 쓰레드에서 동시에 수행되지 않습니다. 다른 시점에는 다른 쓰레드에서 수행 될 수 있습니다. 

##Multi-threaded worker verticles
일반 worker버티클과 같지만 동시에 다른 쓰레드에서 실행 될 수 있습니다.

WARNING : 멀티쓰레드 worker 버티클은 대부분의 어플리케이션에서는 사용할 일이 없을 겁니다. 동시성 문제로 사용해야하는 경우 주의를 요합니다. 버티클이 일관된 상태를 유지하도록 일반 멀티 쓰레드 프로그래밍 기술들이 필요합니다.

##Deploing verticles programmatically
deployVerticle 메소드들중 하나를 이용해서 버티클을 배포할수 있습니다. 특히 버티클 인스턴스를 생성한후 파라미터로 남겨줄 수 있습니다. 

    Verticle myVerticle = new MyVerticle();
    vertx.deployVerticle(myVerticle);

버티클 이름을 기입해서 배포 할 수도 있습니다.
버티클 이름은 특정 VerticleFactory를 바라보게 하는데 사용할 수 있습니다. verticle factory들 별로 각각의 프로그래밍 언어별로 다양한 방식으로 인스턴스를 얻을수 있습니다. 실행중에 Maven 에서 서비스를 로딩하는등의 방식을 지원하기 위해서 이런 방식ㅇ들을 제공합니다.
Vert.x가 지원하는 어떤 언어들로 작성된 버티클을 배포할 수 있습니다.
다양한 유형의 버티클을 배포하는 예제 입니다.

    vertx.deployVerticle("com.mycompany.MyOrderProcessorVerticle");
    // Deploy a JavaScript verticle
    vertx.deployVerticle("verticles/myverticle.js");
    // Deploy a Ruby verticle verticle
    vertx.deployVerticle("verticles/my_verticle.rb");



## Rules for mapping a verticle name to a verticle factory
이름을 사용해서 버티클을 배포하는 경우에는 이름이 버티클 인스턴스를 얻게 되는 실제 verticle factory를 선택하는데 쓰입니다. 
버티클 이름은 콜론다음에 나오는 스트링을 프리픽스로 가지고 있을수 있습니다. factory를 바라보는데 쓰일수 있게 존재합니다. 예를들어

    js:foo.js // Use the JavaScript verticle factory
    groovy:com.mycompany.SomeGroovyCompiledVerticle // Use the Groovy verticle factory
    service:com.mycompany:myorderservice // Uses the service verticle factory

만약 프리픽스가 존재하지 않으면, Vert.x기 뒤에붙은 스트링을 팩토리를 찾는데 쓰입니다. 예를들어

    foo.js // Will also use the JavaScript verticle factory
    SomeScript.groovy // Will use the Groovy verticle factory

만약 프리픽스, 서픽스 둘다 존재하지 않으면 Java fully qualified class name으로 간주하고 인스턴스로 만드려고 시도할겁니다.

## How are Verticle Factories located?
대부분 버티클 팩토리들은 classpath로부터 로딩되고 Vert.x가 시작할때에 등록됩니다.
또한 코드를 통해 등록및 해제가 가능합니다. 필요하다면 registerVerticleFactory 나 unregisterVerticleFactory를 사용하면 됩니다.

## Waiting for deployment to complete
 버티클 배포는 비동기적으로 이루어집니다. 배포가 호출된 이후 얼마간의 시간이 흐른뒤에 완료될 수도 있습니다.
만약 배포가 완료된것을 노티받고 싶을 경우 완료 핸들러를 기입해주면 됩니다.

    vertx.deployVerticle("com.mycompany.MyOrderProcessorVerticle", res -> {
        if (res.succeeded()) {
            System.out.println("Deployment id is: " + res.result());
        } else {
            System.out.println("Deployment failed!");
        }
    });

완료 핸들러는 배포가 완료된 경우 배포 ID문자열을 result에 넘겨줄 겁니다. 배포 ID는 undeploy하고자 할경우 쓰입니다.

## Undeploying verticle deployments
undeploy 메서드를 통해서 가능합니다. 역시 비동기식으로 이루어지므로 완료시점을 알고싶다면 완료 핸들러를 기입해주면 됩니다.

    vertx.undeploy(deploymentID, res -> {
        if (res.succeeded()) {
            System.out.println("Undeployed ok");
        } else {
            System.out.println("Undeploy failed!");
        }
    });


#Specifying number of verticle instances
버티클 이름을 통해서 버티클을 배포할때 원하는 버티클 인스턴수의 수를 명시해 줄 수 있습니다.

    DeploymentOptions options = new DeploymentOptions().setInstances(16);
    vertx.deployVerticle("com.mycompany.MyOrderProcessorVerticle", options);

멀티 코어환경에서 쉽게 확장할수 있어 유용합니다. 예를들어 멀티코어를 가진 서버에 배포하는 경우 모든 코어를 사용하도록 다수의 인스턴스를 배포할 수 있습니다.

## Passing configuration to a verticle
버티클 배포시점에 JSON 유형의 환경설정을 전달 할 수 있습니다.

    JsonObject config = new JsonObject().put("name", "tim").put("directory", "/blah");
    DeploymentOptions options = new DeploymentOptions().setConfig(config);
    vertx.deployVerticle("com.mycompany.MyOrderProcessorVerticle", options);

환경설정은 Context 객체를 통해서 사용할 수 있고 config 메서드를 통해서 직접 사용 할 수 있습니다.
JSON객체로 반환되느 다음과 같이 가져올 수 있습니다.

    System.out.println("Configuration: " + config().getString("name"));


## Accessing environment variables in a Verticle
환경변수나 시스템 프로퍼티들은 Java API를 사용해서 접근 할 수 있습니다.

    System.getProperty("prop");
    System.getenv("HOME");

## Verticle Isolation Groups
 기본설정으로 Vert.x 는 단일 classpath를 사용합니다. 예를들어 Vert.x 가 버티클들을 현재 classloader를 통해 배포하는경우 새롭게 생성하지 않습니다. 대다수의 케이스는 간단하고 명백합니다.
 하지만 어플리케이션에서 다른 공간의 버티클을 배포하려고 하는 경우가 있을 수 있습니다. 이러한 경우는 아마도 같은 Vert.x 인스턴스 안에 같은 클래스이름을 가진 다른 버전의 버티클들을 배포하려고 하거나, 같은 jar 라이브러리에 다른 버전의 버티클들을 가지고 있을 경우 입니다. 
 isolation group을 사용해서 setIsolatedClasses 를 사용해서 격리하고자하는 클래스 이름 목록을 넘길 수 있습니다. 각 항목은 전체 이름을 넘겨야 합니다. 와일드카드를 사용할 수 있습니다. 
 매칭된 클래스들만이 오직 격리된채 로딩됩니다. 다른 클래스들은 기본 클래스 로더로 로딩됩니다.
Extra classpath entries can also be provided with setExtraClasspath so if you want to load classes or resources that aren’t already present on the main classpath you can add this.


## High Availability
버티클은 High Availability(HA)를 활성화 한채 배포할 수 있습니다. 버티클이 갑자기 죽어버린 vert.x 인스턴스에 배포되면 또다른 클러스터의 vert.x 인스턴스에 재 배포 됩니다. high availability를 활성화 해서 버티클을 실행하려면 -ha를 넣어주기만 하면 됩니다. 

    vertx run my-verticle.js -ha

high availability를 활성화하면 -cluster를 추가할 필요가 없습니다. HA에 관해 좀더 많은 정보는 다음 섹션에 이어집니다.


## Running Verticles from the command line
Maven 이나 Gradle 프로젝트에서 vert.x 코어 라이브러리를 dependency 에 추가하고 직접 Vert.x 를 사용할 수 있습니다. 
Command line 을 쓰려면 바로 쓸 수도 있습니다. 
To do this you need to download and install a Vert.x distribution, and add the bin directory of the installation to your PATH environment variable. Also make sure you have a Java 8 JDK on your PATH.

NOTE
The JDK is required to support on the fly compilation of Java code.
You can now run verticles by using the vertx run command. Here are some examples:

# Run a JavaScript verticle
vertx run my_verticle.js

# Run a Ruby verticle
vertx run a_n_other_verticle.rb

# Run a Groovy script verticle, clustered
vertx run FooVerticle.groovy -cluster
You can even run Java source verticles without compiling them first!

vertx run SomeJavaSourceFile.java
Vert.x will compile the Java source file on the fly before running it. This is really useful for quickly prototyping verticles and great for demos. No need to set-up a Maven or Gradle build first to get going!

For full information on the various options available when executing vertx on the command line, type vertx at the command line.


## Causing Vert.x to exist
Threads maintained by Vert.x instances are not daemon threads so they will prevent the JVM from exiting.
If you are embedding Vert.x and you have finished with it, you can call close to close it down.
This will shut-down all internal thread pools and close other resources, and will allow the JVM to exit.


## The Context object
 핸들러나 버티클의 start나 stop 메서드 호출에 Vert.x 가 이벤트를 발생시키는것은 Context 와 연관되어 있다. 대개 컨텍스트는 event-loop context이고 특정 event loop 쓰레드에 엮여 있다. 그래서 context를 이용한 실행은 정학히 같은 event loop 쓰레드에서 일어난다. worker 버티클이나 inline blocking code의 경우에 worker context는 worker thread pool에서 쓰일 쓰레드 와 연관되어 있다.
 context를 가져오려면 getOrCreateContext 메서드를 이용하면 된다.

    Context context = vertx.getOrCreateContext();

현재 쓰레드가 연관된 컨텍스트를 가지고 있다면 컨텍스트 객체를 재사용한다. 컨텍스트의 새로운 인스턴스가 생성되는게 아니라면 반환된 컨텍스트에서 type을 테스트 해볼수 있다. 

    Context context = vertx.getOrCreateContext();
    if (context.isEventLoopContext()) {
        System.out.println("Context attached to Event Loop");
    } else if (context.isWorkerContext()) {
        System.out.println("Context attached to Worker Thread");
    } else if (context.isMultiThreadedWorkerContext()) {
        System.out.println("Context attached to Worker Thread - multi threaded worker");
    } else if (! Context.isOnVertxThread()) {
        System.out.println("Context not attached to a thread managed by vert.x");
    }

여러개의 핸들러들이 같은 컨텍스트에서 돌고 있으면 서로간에 데이터를 공유할 수 있다. 컨택스트 객체는 컨텍스트 안에서 공유하는 데이터를 저장하고 조회하는 메서드를 제공한다. 예를들어 runOnContext를 통해서 확인 할 수 있다.

    final Context context = vertx.getOrCreateContext();
    context.put("data", "hello");
    context.runOnContext((v) -> {
        String hello = context.get("data");
    });

컨텍스트 객체는 config 메서드를 사용해서 버티클 환경설정을 가져올수 있다. Passing configuration to a verticle 섹션을 참고할 것.


## Executing periodic and delayed actions
동작에 딜레이를 주고싶거나 주기적으로 동작하게 하고 싶은 경우가 많다.
표준의 버티클들에서는 쓰레드 슬립을 event loop 쓰레드를 블락하므로 사용 할 수 없다.
대신에 Vert.x 타이머를 사용 할 수 있다. 일회성 사용, 주기적 사용 모두 사용할수 있다.

### One-shot Times
밀리초를 사용해서 이벤트 핸들러 딜레이를 줄 수 있다. 한번 사용될 타이머를 setTimer 메서드를 통해서 지정하고 사용할 수 있다.

    long timerID = vertx.setTimer(1000, id -> {
        System.out.println("And one second later this is printed");
    });
    System.out.println("First this is printed");

반환되는 값은 타이머의 유니크한 ID값으로 타이머를 취소할때 사용할 수 있다. 핸들러에도 타이머 ID 가 전달된다.

### Periodic Timers
setPeriodic 메서드를 이용해서 주기적으로 실행 시킬수 있다.
최초 딜레이는 구간값으로 이루어질 것이다. 
반환되는 값은 유니크한 타이머 ID 값이다. 이값으로 타이머를 취소 시킬수 있다.
타이머는 주기적인 호출 관점에서 동작하는걸 명심하라. 구간값보다 오랜시간 동작하는게 남아 있다면 타이머 이벤트가 연속적으로 수행될것이고 스택에 쌓이게 될것이다.
이러한경우에 대신 setTimer를 사용할 것을 권장한다. 하나의 타이머가 끝나면 다음 타이머를 세팅하면 되지 않을까?

    long timerID = vertx.setPeriodic(1000, id -> {
        System.out.println("And every second this is printed");
    });
    System.out.println("First this is printed");

### Cancelling timers
 주기 타이머를 취소할 경우에 cancelTimer를 호출하며 id를 넘겨주면 된다.

    vertx.cancelTimer(timerID);

### Automatic clean-up in verticles
 버티클 안에서 타이머를 생성했다면 버티클이 undeploy되면 자동으로 타이머가 종료된다.