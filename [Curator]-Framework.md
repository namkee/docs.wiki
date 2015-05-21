Curator Framework 는 ZooKeeper를 사용을 간단하게 해주는 고수준의 API입니다. ZooKeeper 에 내장된 기본기능에 많은 내용들이 추가되었고 복잡한 커넥션 관리부분과 재시도 관련 기능도 추가되어있습니다. 대표적으로는 다음과 같은 기능들이 있습니다.
* 자동화된 커넥션 관리
 * 클라이언트가 ZooKeeper에 연결을 재시도하는 경우 잠재적인 에러 가능성이 내포되어 있습니다. Curator는 이러한 케이스들을 자동적으로, 투명하게(대부분은) 처리합니다.
* Cleaner API
 * 기본 ZooKeeper 메소드와 이벤트 등을 단순화 시켰습니다
 * fluent 스타일의 인터페이스를 사용합니다.
* Recipe들이 구현되어 있습니다.
 * 리더 선출
 * Lock 관리
 * Path 캐쉬 와 Watcher
 * 분산 Queue
 * 분산 우선순위 Queue

# Allocation a Curator Framework Instance
CuratorFramework 는 CuratorFrameworkFactory 를 사용하는 두가지 방법으로 생성할 수 있습니다. 하나는 factory 메서드를 호출하는것이고 다른 하나는 builder를 이용해서 생성하는 방법입니다.(중요: CuratorFramework 인스턴스는 thread-safe를 보장합니다. 어플리케이션 내에서 ZooKeeper 클러스터당 하나의 CuratorFramework를 공유하게 됩니다.)
factory 메서드(newClient())는 간편하게 인스턴스를 생성하는 방법입니다. Builder는 모든 파라미터를 입력해야 합니다. CuratorFramework 인스턴스를 생성했다면 start()메서드를 호출 해야 사용할 수 있습니다. 또한 반드시 어플리케이션 종료시점에 close()메서드를 호출해야 합니다.

# CuratorFramework API
CuratorFramework은 Fluent 스타일의 인터페이스를 사용합낟. 각 호출 명령은는 CuratorFramework 인스턴스를 이용해 builder로 이루어집니다. 모두가 이어지면 메서드들은 하나의 문장을 서술한것처럼 보일겁니다.

    client.create().forPath("/head", new byte[0]);
    client.delete().inBackground().forPath("/head");
    client.create().withMode(CreateMode.EPHEMERAL_SEQUENTIAL).forPath("/head/child", new byte[0]);
    client.getData().watched().inBackground().forPath("/test");


## Methods
* create()
 * Begins a create operation. Call additional methods (mode or background) and finalize the operation by calling forPath() 
* delete()
 * Begins a delete operation. Call additional methods (version or background) and finalize the operation by calling forPath()
* checkExists()
 * Begins an operation to check that a ZNode exists. Call additional methods (watch or background) and finalize the operation by calling forPath()
* getData()
 * Begins an operation to get a ZNode's data. Call additional methods (watch, background or get stat) and finalize the operation by calling forPath()
* setData()
 * Begins an operation to set a ZNode's data. Call additional methods (version or background) and finalize the operation by calling forPath()
* getChildren()
 * Begins an operation to get a ZNode's list of children ZNodes. Call additional methods (watch, background or get stat) and finalize the operation by calling forPath()
* inTransaction()
 * Begins an atomic ZooKeeper transaction. Combine create, setData, check, and/or delete operations and then commit() as a unit.

## Notifications
 백그라운드로 돌아가는 명령과 Watch들에 대한 알림은 ClientListener 인터페이스를 통해서 등록할 수 있습니다. CuratorFramework 인스턴스에 addListener()메소드를 통해서 Listener를 등록 할수 있습니다. listener는 두개의 메소드들로 구현 합니다.
* eventReceived()
 * 백그라운드의 명령이 완료되거나 Watch가 발동한경우 호출된다. 주어진 이벤트 내용인지 확인한다.

## ClientEvent
ClientEvent 객체는 백그라운드 알림과 Watch를 발동거는 모든 type을 가지고 있는 super-set POJO 입니다. ClientEvent에서 이벤트마다 유효한 값을 가져올수 있는 필드가 다릅니다. getType()메서드의 결과를 통해서 각 유효한 필드를 사용하면 됩니다.

CREATE	getResultCode() and getPath()
DELETE	getResultCode() and getPath()
EXISTS	getResultCode(), getPath() and getStat()
GETDATA	getResultCode(), getPath(), getStat() and getData()
SETDATA	getResultCode(), getPath() and getStat()
CHILDREN	getResultCode(), getPath(), getStat(), getChildren()
WATCHED	getWatchedEvent()


# Namespaces
ZooKeeper 클러스터는 공유된 환경에서 동작 하기 때문에 namespace를 각 어플리케이션에서 사용하는데 충돌나지 않도록 서로 잘 맞추는 것이 중요합니다. 
CuratorFramework는 namespace의 개념을 가지고 있습니다. CuratorFramework 인스턴스를 Builder를 통해서 생성하면서 namespace를 세팅 할수 있습니다. CuratorFramework가 모든 API호출시마나 경로 앞에 namespace를 붙일겁니다. 

    CuratorFramework    client = CuratorFrameworkFactory.builder().namespace("MyApp") ... build();
    ...
    client.create().forPath("/test", data);
    // node was actually written to: "/MyApp/test"


# Temporary Connections
Temporary CuratorFramework instances are meant for single requests to ZooKeeper ensembles over a failure prone network such as a WAN. The APIs available from CuratorTempFramework are limited. Further, the connection will be closed after a period of inactivity.

This is based on an idea mentioned in a post by Camille Fournier: http://whilefalse.blogspot.com/2012/12/building-global-highly-available.html.

Creating a CuratorTempFramework

CuratorTempFramework instances are created via the CuratorFrameworkFactory just like normal CuratorFramework instances. However, instead of calling the build() method, call buildTemp(). buildTemp() creates a CuratorTempFramework instance that closes itself after 3 minutes of inactivity. There is an alternate version of buildTemp() that allows you to specify the inactivity period.

Limited API

CuratorTempFramework instances provide the following methods:

    /**
     * Stop the client
     */
    public void     close();

    /**
     * Start a transaction builder
     *
     * @return builder object
     * @throws Exception errors
     */
    public CuratorTransaction inTransaction() throws Exception;

    /**
     * Start a get data builder
     *
     * @return builder object
     * @throws Exception errors
     */
    public TempGetDataBuilder getData() throws Exception;