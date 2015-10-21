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
The assertInRange targets real numbers.

    suite.test("my_test_case", context -> {
      // Assert that 0.1 is equals to 0.2 +/- 0.5
      context.assertInRange(0.1, 0.2, 0.5);
    });

## assertTrue and assertFalse
Asserts the value of a boolean expression.

    suite.test("my_test_case", context -> {
      context.assertTrue(var);
      context.assertFalse(value > 10);
    });

## Failing
Last but not least, test provides a fail method that will throw an assertion error:

    suite.test("my_test_case", context -> {
      context.fail("That should never happen");
      // Following statements won't be executed
    });
The failure can either be a string as seen previously or an error. The error object depends on the target language, for Java or Groovy it can be any class extending Throwable- , for JavaScript it is an _error, for Ruby it is an Exception.