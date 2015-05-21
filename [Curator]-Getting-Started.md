# Learn ZooKeeper

ZooKeeper를 알고 있는 상태를 가정하고 작성된 문서입니다.
http://zookeeper.apache.org/doc/trunk/zookeeperStarted.html 를 참고하세요.

# Using Curator
Maven Central에서 Curator의 JAR를이용 가능 합니다. 메인 페이지에서 다양한 형태로 지원하고 있습니다. Maven, Gradle, Ant 등등의 사용자들은 각 빌드 스크립트를 통해서 Curator를 사용할 수 있습니다. 
대부분의 사용자들은 Curator에 미리 만들어진 recipe들중 하나를 쓰고 싶어할 겁니다. 그래서 curator-recipes 사용가능한 형태로 제공됩니다. 만약 ZooKeeper기본 라이브러리에서 추가로 connection관리와 retry 방식같은 것만 wrapper 형태로 사용하려면 curator-framework만 사용하면 됩니다.

# Getting a Connection
Curator는 Fluent 스타일을 사용합니다.(http://en.wikipedia.org/wiki/Fluent_interface) 한번도 사용해본적이 없다면 이상해보일수도 있습니다만 한번 사용해보시길 권해드립니다.
`CuratorFramework` 의 Connection 인스턴스는 `CuratorFrameworkFactory` 로부터 생성됩니다. 각 ZooKeeper 클러스터에 연결을 위해서는 `CuratorFramework` 객체 한개만 있으면 됩니다.

`CuratorFrameworkFactory.newClient(zookeeperConnectionString, retryPolicy)`

위 코드를 통해서 ZooKeeper 클러스터로의 connection을 생성 할수 있습니다. 생성하는 시점에 Retry 정책을 넘겨야 하는데 일반적인 경우 다음과 같이 쓸 수 있습니다.

`
RetryPolicy retryPolicy = new ExponentialBackoffRetry(1000, 3)
CuratorFramework client = CuratorFrameworkFactory.newClient(zookeeperConnectionString, retryPolicy);
client.start();
`

# Calling ZooKeeper Directly
 `CuratorFramework` 인스턴스를 생성하면, 기본 ZooKeeper 라이브러리를 통해서 요청하는것처럼 사용할 수 있습니다.
`client.create().forPath("/my/path", myData)`

Curator를 이용하면 ZooKeeper와의 Connection을 관리해주고 Connection에 문제가 생겼을 경우 재시도 명령을 관리해줄수 있어 편리합니다.

# Recipes
link to Recipes page
