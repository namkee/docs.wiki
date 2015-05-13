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

