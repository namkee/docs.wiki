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
