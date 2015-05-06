[http://techblog.netflix.com/2013/01/optimizing-netflix-api.html](http://techblog.netflix.com/2013/01/optimizing-netflix-api.html)

# Optimizing the Netflix API 
by Ben Christensen

 일년전쯤에 Netflix API 팀은 성능의 향상과 특정 디바이스들의 Netflix 클라이언트 어플리케이션에서의 UI 최적화를 진행하기 위해서 API의 재설계를 시작 했습니다. 재설계의 철학은 이전 포스팅인 ['차이점을 포용하기(Embracing the Differences)'](http://techblog.netflix.com/2012/07/embracing-differences-inside-netflix.html) 를 통해서 소개한바 있듯이 클라이언트들과 디바이스들의 차이를 이해하는 것입니다.

 이 포스팅은 우리의 재설계한 API 아키텍처에 관한 시리즈중에 첫번째 입니다.

## Goals
 이 시스템을 만들려는 목표는 여러가지가 있습니다. 

### 빈번한 호출을 없애자(Reduce Chattiness)
 클라이언트/서버간의 잦은 통신은 디바이스의 구현중에서 가장 성능을 저해하는 요소 입니다. 이부분을 제거(줄이는) 것이 재설계를 추진함에 있어서 첫번째 중요한 키입니다. 

 기존의 REST 기반의 포괄적이고 잘게 쪼개진 모양의 Netflix API 에서는 각각의 호출의 응답은 사용자경험을 제공하기 위한 기능의 일부만을 위해 쓰이게 됩니다. 단 하나의 사용자 경험을 완성하기 위해서는 클라이언트 어플리케이션에서 여러번의 호출이 필요하게 되죠. 이런 모델은 다음과 같은 다이어그램으로 나타낼수 있죠.
![original REST-based Neflix API](http://4.bp.blogspot.com/-ZRFQ9JX7mXk/UO4HuVD-m5I/AAAAAAAAAgM/4BBG936izL0/s1600/request-multi_1252.png)

REST API 에 내재하는 잦은 호출을 줄이려면 다이어그램에 나타난 별개의 요청들을 하나의 클라이언트에 최적화된 하나의 요청으로 모아 놓아야 합니다. 외부 광대역 네트워크를 거쳐야하는 데서 발생하는 통신지연은 한번만 발생하고 서버쪽에서 발생하는 통신지연은 상대적으로 낮은 비용이 발생하므로 지연 시간에 대한 비용면에서는 상당한 이익입니다. 또한 매 요청마다 일어날 수 있는 중복된 일들을 제거 하는 효과도 있을수 있죠.
![Redesign Architecture Neflix API](http://2.bp.blogspot.com/-8p4--m73yYc/UO4HsUo8HDI/AAAAAAAAAgE/0hRXr-lL6c4/s1600/request-single_1252.png)

 위와 같이 하나의 최적화된 요청에서도 서버쪽에서는 최소한 기존에 클라이언트에서의 네트쿼트를 통한 요청들에서 하는 수준 정도로 유사점을 가지고 있습니다. 서버에서 병행 처리(호출) 되는 요청들은 같은 네트워크 상에서 실행되기 때문에 디바이스에서 요청하는 것보다는 성능상의 이점을 가지고 있습니다. 각 Endpoint의 구현에 대해 신경쓸 필요가 없어야 합니다. low-level threading, synchronization, thread-safety, concurrent data structures, non-blocking IO 등등 과 같은 것에 대해 각 개발자가 전문적인 지식을 가지고 있을 필요는 없죠.

### API 개발의 분배(Distribute API Development)
 하나의 팀이 병목이 되어서도 안되지만 최적화된 서비스들을 생성하기 위해서 모든 클라이언트에 대해 전문 지식을 가지고 있을 필요되 없습니다. 혁신이 빠르게 이루어지려면 수많은 종류의 디바이스들 기반의 개발이 별개로 이루어져야 하고 전문적인 역할을 가지고 있는 팀들 상호간에 적절하게 오너십이 분배되어 있어야 합니다. 각각의 클라이언트 어플리케이션 담당 팀은 반드시 필요한 요청과 응답에 맞는 그들만의 서비스들을 구현하고 운영할 수 있어야 합니다.

### 배포 리스크를 완화(Mitigate Deployment Risks)
 Netflix API는 수백대 서버의 자바 어플리케이션을 통해서 운영되고 있으며, 세계 곳곳의 수백만의 사용자들과 하루 20억건 이상의 요청을 처리 하고 있습니다. 다수의 팀에서 협업을 최소화 해서 빠르고 빈번한 배포가 이루어집니다. 시스템은 이러한 배포 환경에서 내재하는 위험성을 줄여야 합니다.

### 다양한 개발언어를 지원(Support Multiple Language)
 서비스의 개발자는 Javascript, Objective-C, Java, C, C#, Ruby, Python 등등 무수히 많은 다양한 기반의 구현을 하게 됩니다. 시스템은 동시에 여러 개발언어를 지원해야만 합니다.

### 운영의 분배(Distribute Operations)
 각각의 클라이언트 팀은 웹서비스들을 배포하고 관리하게 됩니다. 모니터링, 디버깅, 테스트, 경보체계, 코드의 출시는 반드시 분리된 팀들간에 알려서 팀들간에 독립적으로 운영할 수 있도록 해야 합니다. 

## Architecture
 위에서 설명한 목표들을 통해서 몇가지 중요한 포인트를 추려낼 수 있습니다.
* runtime에 동적으로 다양한 언어를 지원 할 것.
* 서비스 레이어 상에서 완벽히 비동기 처리를 지원 할 것.
* Reactive 프로그래밍 모델.

아래 다이어그램과 이어진 주석들이 구조를 설명합니다.
![](http://3.bp.blogspot.com/-3o0uVQC3hY4/UO4HrkdURDI/AAAAAAAAAfw/lWI1kWSEe9s/s1600/architecture-overview_1252.png)
[1] Dynamic Endpoints
 새로운 웹서비스 들은 모두 실행중에 동적으로 정의 합니다. 새로운 서비스는 개발, 테스팅, 경보체계와 배포를 팀간 협업이 없어도 각 클라이언트 개발팀에서 진행합니다.([5]의 기반 API 서비스 레이어에서의 기능과 의존성이 있다면, 서비스 푸쉬가 나가기전에 변경사항이 배포된 것을 확인하고 나가야 겠죠.)

[2] 서비스 코드 저장소와 관리
 서비스 코드는 RESTful Endpoint 관리 API 를 통해서 카산드라 multi-region cluster 로 퍼블리싱됩니다. 이부분은 각 클라이언트 팀이 각자의 endpoint를 관리하죠.

[3] Dynamic Polyglot JVM Language Runtime

Any JVM language can be supported so each team can use the language best suited to them. 
The Groovy JVM language was chosen as our first supported language. The existence of first-class functions (closures), list/dictionary syntax, performance and debuggability were all aspects of our decision. Moreover, Groovy provides syntax comfortable to a wide range of developers, which helps to reduce the learning curve for the first language on the platform. 

[4 & 5] Asynchronous Java API + Reactive Programming Model

Embracing concurrency was a key requirement to achieve performance gains but abstracting away thread-safety and parallel execution implementation details from the client developers was equally important in reducing complexity and speeding up their rate of innovation. Making the Java API fully asynchronous was the first step as it allows the underlying method implementations to control whether something is executed concurrently or not without the client code changing. We chose a reactive programming model with a functional programming style for handling composition and conditional flows of asynchronous callbacks. Our implementation is modeled after Rx Observables. 

[6] Hystrix Fault Tolerance

As we have described in a previous post, all service calls to backend systems are made via the Hystrix fault tolerance layer (which was recently open sourced, along with its dashboard) that isolates the dynamic endpoints and the API Service Layer from the inevitable failures that occur while executing billions of network calls each day from the API to backend systems. 
The Hystrix layer is inherently mutlti-threaded due to its use of threads for isolating dependencies and thus is leveraged for concurrent execution of blocking calls to backend systems. These asynchronous requests are then composed together via the reactive framework. 

[7] Backend Services and Dependencies

The API Service Layer abstracts away all backend services and dependencies behind facades. As a result, endpoint code accesses “functionality” rather than a “system”. This allows us to change underlying implementations and architecture with no or limited impact on the code that depends on the API. For example, if a backend system is split into 2 different services, or 3 are combined into one, or a remote network call is optimized into an in-memory cache, none of these changes should affect endpoint code and thus the API Service Layer ensures that object models and other such tight-couplings are abstracted and not allowed to “leak” into the endpoint code. 

### Summary
 새로운 Netflix API 아키텍쳐는 기존의 포괄적인 RESTful API 를 탈피하는 중요한 출발점입니다. 동적인 JVM 기반 언어들은 Java API 와 reactive 프로그래밍 모델을 비동기식으로 조합할 수 있습니다. 높은 동시성의 코드를 개발하는데 안전하고 효율적인 강력한 조합임이 증명되었습니다.
 
 결함을 보완/보수 할수 있고 고성능의 플랫폼을 제공하면서도 대상 어플리케이션을 최상으로 컨트롤 할수 있게할 수있는 결과물을 내었습니다.
 
 다음에 이어질 포스팅은 새로운 아키텍쳐의 구체적인 구현내용과 상세한 운영적인 내용입니다. 