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
