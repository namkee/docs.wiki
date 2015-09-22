# Using Shared Data with Vert.x
공유데이터는 어플리케이션안의 서로다른 부분들끼리, 같은 Vert.x 인스턴스안의 다른 어플리케이션끼리, Vert.x 인스턴스들의 클러스터 들끼리 안전하게 공유할수 있는 기능입니다. 공유 데이터는 Local Shared Map과, 분산 클러스터 Map과 비동기 클러스터 Lock, 비동기 클러스터 Counter등을 포함하고 있습니다. 

## Local shared maps
Local Shared Map은 다른 같은 Vert.x 인스턴스 안에 있는 Event Loop들 사이(예를들어 서로다른 버티클들 사이) 에 데이터를 공유 할 수 있게 해줍니다.
key와 value로 사용할 수 있는 특정 데이터 유형만 사용 가능합니다. 이 유형들은 반드시 Immutable하거나 Buffer 처럼 복사가능한 유형이거나 둘중 하나여야 합니다. 후자의 경우는 key/value가 Map에 담기기 전에 복사될 것입니다. 

Vert.x 어플리케이션의 서로다른 쓰레드들 간의 접근가능한 공유자원은 확실히 Mutable 상태는 존재 하지 않습니다. 그래서 접근한 데이터의 동기화 처리에 대한 고민은 하지 않아도 됩니다. 

Shared Local Map의 사용 예

    SharedData sd = vertx.sharedData();
    LocalMap<String, String> map1 = sd.getLocalMap("mymap1");
    map1.put("foo", "bar"); // Strings are immutable so no need to copy
    
    LocalMap<String, Buffer> map2 = sd.getLocalMap("mymap2");
    map2.put("eek", Buffer.buffer().appendInt(123)); // This buffer will be copied before adding to map
    
    // Then... in another part of your application:
    
    map1 = sd.getLocalMap("mymap1");
    String val = map1.get("foo");
    
    map2 = sd.getLocalMap("mymap2");
    Buffer buff = map2.get("eek");
    


## Cluster-wide asynchronous maps
클러스터-전역 비동기 Map 은 클러스터내의 어떤 노드에서라도 Map에 담기더라도 모든 노드에서 가져올수 있게 해줍니다.
서버 호스팅 팜의 세션 상태를 저장하는데 사용할수 있는등 매우 유용합니다. getClusterMap을 통해서 AsyncMap의 인스턴스를 가져올 수 있습니다.
Map을 가져오는건 비동기식으로 이루어지므로 결과는 핸들러를 통해서 전달받아 사용할 수 있습니다. 예제가 다음과 같아용.

    SharedData sd = vertx.sharedData();
    
    sd.<String, String>getClusterWideMap("mymap", res -> {
      if (res.succeeded()) {
        AsyncMap<String, String> map = res.result();
      } else {
        // Something went wrong!
      }
    });

Putting data in a map

You put data in a map with put.

The actual put is asynchronous and the handler is notified once it is complete:

map.put("foo", "bar", resPut -> {
  if (resPut.succeeded()) {
    // Successfully put the value
  } else {
    // Something went wrong!
  }
});
Getting data from a map

You get data from a map with get.

The actual get is asynchronous and the handler is notified with the result some time later

map.get("foo", resGet -> {
  if (resGet.succeeded()) {
    // Successfully got the value
    Object val = resGet.result();
  } else {
    // Something went wrong!
  }
});
Other map operations

You can also remove entries from an asynchronous map, clear them and get the size.

See the API docs for more information.

Cluster-wide locks
Cluster wide locks allow you to obtain exclusive locks across the cluster - this is useful when you want to do something or access a resource on only one node of a cluster at any one time.

Cluster wide locks have an asynchronous API unlike most lock APIs which block the calling thread until the lock is obtained.

To obtain a lock use getLock.

This won’t block, but when the lock is available, the handler will be called with an instance of Lock, signifying that you now own the lock.

While you own the lock no other caller, anywhere on the cluster will be able to obtain the lock.

When you’ve finished with the lock, you call release to release it, so another caller can obtain it.

sd.getLock("mylock", res -> {
  if (res.succeeded()) {
    // Got the lock!
    Lock lock = res.result();

    // 5 seconds later we release the lock so someone else can get it

    vertx.setTimer(5000, tid -> lock.release());

  } else {
    // Something went wrong
  }
});
You can also get a lock with a timeout. If it fails to obtain the lock within the timeout the handler will be called with a failure:

sd.getLockWithTimeout("mylock", 10000, res -> {
  if (res.succeeded()) {
    // Got the lock!
    Lock lock = res.result();

  } else {
    // Failed to get lock
  }
});
Cluster-wide counters
It’s often useful to maintain an atomic counter across the different nodes of your application.

You can do this with Counter.

You obtain an instance with getCounter:

sd.getCounter("mycounter", res -> {
  if (res.succeeded()) {
    Counter counter = res.result();
  } else {
    // Something went wrong!
  }
});
Once you have an instance you can retrieve the current count, atomically increment it, decrement and add a value to it using the various methods.

See the API docs for more information.