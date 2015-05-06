[http://techblog.netflix.com/2013/01/optimizing-netflix-api.html](http://techblog.netflix.com/2013/01/optimizing-netflix-api.html)

# Optimizing the Netflix API 
by Ben Christensen

 일년전쯤에 Netflix API 팀은 성능의 향상과 특정 디바이스들의 Netflix 클라이언트 어플리케이션에서의 UI 최적화를 진행하기 위해서 API의 재설계를 시작 했습니다. 재설계의 철학은 이전 포스팅인 ['차이점을 포용하기(Embracing the Differences)'](http://techblog.netflix.com/2012/07/embracing-differences-inside-netflix.html) 를 통해서 소개한바 있듯이 클라이언트들과 디바이스들의 차이를 이해하는 것입니다.

 이 포스팅은 우리의 재설계한 API 아키텍처에 관한 시리즈중에 첫번째 입니다.

## Goals
 이 시스템을 만들려는 목표는 여러가지가 있습니다. 

### 빈번한 호출을 없애자(Reduce Chattiness)
 
