Asynchronous polyglot unit testing.

# Introduction
Vertx Unit 은 여러 언어의 API를 사용해서 비동기 방식의 유닛 테스트를 작성하고, 작성한 테스트를 JVM 에서 실행하기 위해 설계되었습니다. Vertx Unit API는 JUnit과 QUnit과 같은 테스트 프레임워크들 기반으로 작성되었고, Vert.x 사용법을 따릅니다.

Vert.x 어플리케이션을 테스트하기위해서 Vertx Unit이 필수입니다.

vert.x unit을 사용하기 위해서는 build descriptor 에 다음의 dependency 를 추가해주세요.

Maven (in your pom.xml):

    <dependency>
      <groupId>io.vertx</groupId>
      <artifactId>vertx-unit</artifactId>
      <version>3.1.0</version>
    </dependency>

Gradle(in your build.gradle):

    compile io.vertx:vertx-unit:3.1.0

Vert.x unit 은 코드가 수행되는 어디든지, 어떤 방법으로도 사용 할 수 있습니다. 중요한건 테스트의 결과가 올바른지를 판단 할 수 있으면 충분합니다. 아래 코드가 최소한의 기본 test suite 사용 예제 입니다.

    TestSuite suite = TestSuite.create("the_test_suite");
    suite.test("my_test_case", context -> {
      String s = "value";
      context.assertEquals("value", s);
    });
    suite.run();

run 메서드가 suite 를 실행하고 모든 테스트들을 처리합니다. suite는 실패 혹은 성공하게되며 바깥 세상이 테스트 결과에 신경쓰지 않는다면 어떠한 영향도 끼치지 않습니다. 

    TestSuite suite = TestSuite.create("the_test_suite");
    suite.test("my_test_case", context -> {
      String s = "value";
      context.assertEquals("value", s);
    });
    suite.run(new TestOptions().addReporter(new ReportOptions().setTo("console")));

실행되면 test suite는 console 에 테스트 진행 단계를 리포팅합니다. 

    Begin test suite the_test_suite
    Begin test my_test
    Passed my_test
    End test suite the_test_suite , run: 1, Failures: 0, Errors: 0

reporter 옵션은 테스트들의 실행을 리포팅하기 위해 suite runner가 사용할 repoter를 설정합니다. 더 많은 정보는 Running 섹션을 참고.



# Writing a test suite
하나의 test suite는 test case의 집합이라고 할 수 있습니다. 하나의 test case 는 실행에 곧바로 응답할수 있어야 합니다. suite는 필요한 경우 before 나 after 처럼 테스트 케이스의 라이프 사이클을 구성할 콜백들을 가질 수 있습니다. 또한 test suite 에서 사용할 서비스들을 초기화 하거나 배치하는 콜백들을 가질 수도 있습니다. 

    TestSuite suite = TestSuite.create("the_test_suite");
    suite.test("my_test_case_1", context -> {
      // Test 1
    });
    suite.test("my_test_case_2", context -> {
      // Test 2
    });
    suite.test("my_test_case_3", context -> {
      // Test 3
    });

API는 fluent 스타일로 작성되었기 때문에 테스트 케이스들도 체인으로 테스트케이스를 작성 할 수 있습니다.

    TestSuite suite = TestSuite.create("the_test_suite");
    suite.test("my_test_case_1", context -> {
      // Test 1
    }).test("my_test_case_2", context -> {
      // Test 2
    }).test("my_test_case_3", context -> {
      // Test 3
    });

테스트 케이스의 생행 순서는 보장되지 않습니다. 그러므로 반드시 테스트케이스는 다른 테이트 케이스에 의존성이 있어서는 안됩니다. 그런 것들은 나쁜 것 입니다.

Vertx Unit 은 테스트 전반의 전역 설정과 종료처리를 위해서 before 와 after 콜백들을 지원합니다. 

    TestSuite suite = TestSuite.create("the_test_suite");
    suite.before(context -> {
      // Test suite setup
    }).test("my_test_case_1", context -> {
      // Test 1
    }).test("my_test_case_2", context -> {
      // Test 2
    }).test("my_test_case_3", context -> {
      // Test 3
    }).after(context -> {
      // Test suite cleanup
    });

메소드의 선언 순서는 실행 순서와 관계가 없습니다. 예제에서 before 콜백을 테스트 케이스들 앞에 선언하고 after 콜백을 테스트 케이스들 뒤에 선언했지만 사실 순서는 아무 상관 없습니다. test suite 가 실행하기 전에만 선언되기만 하면 됩니다.

before 콜백은 모든 테스트 보다 앞서 실행되고 만약 실패가 발생하면 test suite의 실행자체가 중지되면서 실패가 리포팅됩니다. after 콜백은 test suite에서 실행되는 맨 마지막 콜백입니다. before 콜백이 실패하는 경우에만 after 콜백이 실행되지 않습니다. 

비슷한 방식으로 beforeEach 와 afterEach 콜백을 사용할 수 있습니다. 모든 테스트 케이스의 실행마다 앞뒤로 실행하게 됩니다. 

    TestSuite suite = TestSuite.create("the_test_suite");
    suite.beforeEach(context -> {
      // Test case setup
    }).test("my_test_case_1", context -> {
      // Test 1
    }).test("my_test_case_2", context -> {
      // Test 2
    }).test("my_test_case_3", context -> {
      // Test 3
    }).afterEach(context -> {
      // Test case cleanup
    });

beforeEach 콜백은 각각 테스트 케이스의 실행전에 실행됩니다. 만약 beforeEach 콜백에서 실패가 발생하면 테스트 케이스는 실행되지 않고 실패가 리포팅 됩니다. afterEach 콜백은 테스트케이스 다음에 실행됩니다. beforeEach 콜백 이 실패하지 않는 경우를 제외하고 모든 경우에 실행됩니다.



# Asserting
Vertx Unit TestContext 객체를 제공합니다. 테스트 케이스 안에서 assert 를 위한 객체입니다. context 객체는 assertion관련 처리를 위한 일반적인 메서드들을 제공합니다. 

## assertEquals
두개의 객체가 동일함을 확인합니다. 기본 타입과 json 타입을 지원합니다.

    suite.test("my_test_case", context -> {
      context.assertEquals(10, callbackCount);
    });

메시지를 출력하기 위한 오버로딩된 버전들도 제공하고 있습니다.

    suite.test("my_test_case", context -> {
      context.assertEquals(10, callbackCount, "Should have been 10 instead of " + callbackCount);
    });

대부분의 assertion 들은 오버로딩된 버전들을 제공합니다.

## assertNotEquals
assertEquals 의 반대 결과에 대응하는 assertion 입니다.

    suite.test("my_test_case", context -> {
      context.assertNotEquals(10, callbackCount);
    });

## assertNull
객체가 null 임을 확인합니다. 기본 타입과 json 타입을 지원합니다. 

    suite.test("my_test_case", context -> {
      context.assertNull(null);
    });

## assertNotNull
assertNull 의 반대 결과에 대응합니다.

    suite.test("my_test_case", context -> {
      context.assertNotNull("not null!");
    });

## assertInRange
실수형(double)에 대해서 예상값이 구간안에 해당하는지 확인합니다.

    suite.test("my_test_case", context -> {
      // Assert that 0.1 is equals to 0.2 +/- 0.5
      context.assertInRange(0.1, 0.2, 0.5);
    });

## assertTrue and assertFalse
boolean 타입에 대한 값을 확인합니다.

    suite.test("my_test_case", context -> {
      context.assertTrue(var);
      context.assertFalse(value > 10);
    });

## Failing
마지막 이지만 중요한 확인중 에외를 발생시켜 실패로 처리해야하는 방법을 제공합니다.

    suite.test("my_test_case", context -> {
      context.fail("That should never happen");
      // Following statements won't be executed
    });

실패의 결과는 예제에서 처럼 String 타입일수도 있고 또는 Error 타입일 수도 있습니다. Error 객체는 사용하고 있는 언어에 따라 달라 집니다. Java 와 Groovy는 Throwable 클래스를 상속한 형태일 수 있으며, javascript는 _error, Ruby는 Exception 입니다. 



# Asynchronous testing
위의 예제들은 테스트 케이스에서 예상한 콜백들 이후에 종료되는것으로 가정한 것입니다. 테스트케이스 콜백의 진행의 기본값입니다. 하지만 종종 테스트 콜백이 수행된 이후에 종료해야 하는 경우가 있습니다. 예를 들면 다음과 같습니다.

The Async object asynchronously completes the test case

    suite.test("my_test_case", context -> {
      Async async = context.async();
      eventBus.consumer("the-address", msg -> {
        async.complete();
      });
    });

1. 콜백은 완료했지만 테스트 케이스가 종료된 것은 아닙니다.
2. 이벤트 버스로부터 이벤트 콜백을 받아 테스트를 종료시킵니다.

테스트 케이스를 종료하지 않는 것으로 지정하는 async 메소드를 통해서 Async 객체를 생성합니다. 테스트 케이스는 complete 메서드가 발생하면 종료하게 됩니다.

> NOTE : complete 메소드가 발생하지 않으면 특정 timeout 이후에 실패하게 됩니다.

동일한 테스트 케이스에 여러개의 Async 객체를 생성할수 있습니다. 모든 객체가 완료되어야 테스트가 종료됩니다.

Several Async objects provide coordination

    suite.test("my_test_case", context -> {
    
      Async async1 = context.async();
      HttpClient client = vertx.createHttpClient();
      HttpClientRequest req = client.get(8080, "localhost", "/");
      req.exceptionHandler(err -> context.fail(err.getMessage()));
      req.handler(resp -> {
        context.assertEquals(200, resp.statusCode());
        async1.complete();
      });
      req.end();
    
      Async async2 = context.async();
      vertx.eventBus().consumer("the-address", msg -> {
        async2.complete();
      });
    });

Async 객체는 before콜백 혹은 after콜백에서 사용 할 수 있습니다. 테스트 환경을 설정하기위해 하나 이상의 비동기의 결과가 필요한 경우 before 콜백에서 편리하게 사용할 수 있습니다.

Async starts an http server before test cases

    suite.before(context -> {
      Async async = context.async();
      HttpServer server = vertx.createHttpServer();
      server.requestHandler(requestHandler);
      server.listen(8080, ar -> {
        context.assertTrue(ar.succeeded());
        async.complete();
      });
    });

특정 Async 의 완료를 기다리게 하는것도 가능합니다.

Wait for completion

    Async async = context.async();
    HttpServer server = vertx.createHttpServer();
    server.requestHandler(requestHandler);
    server.listen(8080, ar -> {
      context.assertTrue(ar.succeeded());
      async.complete();
    });
    // Wait until completion
    async.await();


# Sharing objects
콜백들 사이에 상태를 공유하기 위해서 TestContext 는 get / put / remove 명령을 가지고 있습니다.

before 콜백 수행중에 추가된 객체는 모든 콜백들에서 이용가능합니다. 각각의 테스트케이스는 공유 상태값의 복사본을 가지고 실행 됩니다. 그렇기 때문에 값의 변경은 테스트 케이스 안에서만 유효합니다. 

Sharing state between callbacks

    TestSuite.create("my_suite").before(context -> {
      // host is available for all test cases
      context.put("host", "localhost");
    }).beforeEach(context -> {
    
      // Generate a random port for each test
      int port = helper.randomPort();
    
      // Get host
      String host = context.get("host");
    
      // Setup server
      Async async = context.async();
      HttpServer server = vertx.createHttpServer();
      server.requestHandler(req -> {
        req.response().setStatusCode(200).end();
      });
      server.listen(port, host, ar -> {
        context.assertTrue(ar.succeeded());
        context.put("port", port);
        async.complete();
      });
    
    }).test("my_test", context -> {
    
      // Get the shared state
      int port = context.get("port");
      String host = context.get("host");
    
      // Do request
      HttpClient client = vertx.createHttpClient();
      HttpClientRequest req = client.get(port, host, "/resource");
      Async async = context.async();
      req.handler(resp -> {
        context.assertEquals(200, resp.statusCode());
        async.complete();
      });
      req.end();
    });

> WARNING : 모든 유형의 객체를 공유하는것은 Java에서만 지원합니다. 다른 언어는 기본 타입과 json 타입만 지원합니다. 다른 유형의 객체는 해당 언어의 사용하는 형태로만 공유 됩니다. 


# Running
test suite 가 생성되면 run 메서드가 호출되기 전까지는 실행되지 않습니다.

Running a test suite

    suite.run();

또한 Vertx 인스턴스를 지정해서 run 메서드를 호출 할 수도 있습니다.

    suite.run(vertx);

Vertx 인스턴스로 수행하게 되면, test suite 는 Vertx 이벤트 루프를 사용해서 실행합니다. [eventloop] 섹션 참고.

test suite 는 Vert.x Command Line Interface를 통하면 vertx test 명령을 통해서 수행 할 수 있습니다.

Running a test suite with the Vert.x CLI

    > vertx test the_test_suite.js
    Begin test suite the_test_suite
    Succeeded in deploying verticle
    Begin test my_test_case
    Passed my_test_case
    End test suite my_suite , run: 1, Failures: 0, Errors: 0

Such test suite just need to be executed via the run command, the vertx test command takes care of configuring reporting, timeout, etc…​, pretty much like in this example:

TestSuite suite = TestSuite.create("the_test_suite");
suite.test("my_test_case", context -> {
  String s = "value";
  context.assertEquals("value", s);
});
suite.run();
The vertx test command extends the vertx run command. The exit behavior of the JVM is changed the JVM exits when the test suite is executed and a return value is provided indicating the tests success (0) or failure (1).

NOTE
several test suites can executed in the same verticle, Vert.x Unit waits until completion of all suite executed.
Test suite completion
No assumptions can be made about when the test suite will be completed, and if some code needs to be executed after the test suite, it should either be in the test suite after callback or as callback of the Completion:

Test suite execution callback
TestCompletion completion = suite.run(vertx);

// Simple completion callback
completion.handler(ar -> {
  if (ar.succeeded()) {
    System.out.println("Test suite passed!");
  } else {
    System.out.println("Test suite failed:");
    ar.cause().printStackTrace();
  }
});
The Completion object provides also a resolve method that takes a Future object, this Future will be notified of the test suite execution:

Resolving the start Future with the test suite
TestCompletion completion = suite.run();

// When the suite completes, the future is resolved
completion.resolve(startFuture);
This allow to easily create a test verticle whose deployment is the test suite execution, allowing the code that deploys it to be easily aware of the success or failure.

The completion object can also be used like a latch to block until the test suite completes. This should be used when the thread running the test suite is not the same than the current thread:

Blocking until the test suite completes
Completion completion = suite.run();

// Wait until the test suite completes
completion.await();
The await throws an exception when the thread is interrupted or a timeout is fired.

The awaitSuccess is a variation that throws an exception when the test suite fails.

Blocking until the test suite succeeds
Completion completion = suite.run();

// Wait until the test suite succeeds otherwise throw an exception
completion.awaitSuccess();
Time out
Each test case of a test suite must execute before a certain timeout is reached. The default timeout is of 2 minutes, it can be changed using test options:

Setting the test suite timeout
TestOptions options = new TestOptions().setTimeout(10000);

// Run with a 10 seconds time out
suite.run(options);
Event loop
Vertx Unit execution is a list of tasks to execute, the execution of each task is driven by the completion of the previous task. These tasks should leverage Vert.x event loop when possible but that depends on the current execution context (i.e the test suite is executed in a main or embedded in a Verticle) and wether or not a Vertx instance is configured.

The setUseEventLoop configures the usage of the event loop:

Table 1. Event loop usage
useEventLoop:null	useEventLoop:true	useEventLoop:false
Vertx instance
use vertx event loop
use vertx event loop
force no event loop
in a Verticle
use current event loop
use current event loop
force no event loop
in a main
use no event loop
raise an error
use no event loop
The default useEventLoop value is null, that means that it will uses an event loop when possible and fallback to no event loop when no one is available.