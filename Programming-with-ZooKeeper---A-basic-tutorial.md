[http://zookeeper.apache.org/doc/r3.4.5/zookeeperTutorial.html](http://zookeeper.apache.org/doc/r3.4.5/zookeeperTutorial.html)

# Introduction
In this tutorial, we show simple implementations of barriers and producer-consumer queues using ZooKeeper. We call the respective classes Barrier and Queue. These examples assume that you have at least one ZooKeeper server running.

Both primitives use the following common excerpt of code:

    static ZooKeeper zk = null;
    static Integer mutex;

    String root;

    SyncPrimitive(String address) {
        if(zk == null){
            try {
                System.out.println("Starting ZK:");
                zk = new ZooKeeper(address, 3000, this);
                mutex = new Integer(-1);
                System.out.println("Finished starting ZK: " + zk);
            } catch (IOException e) {
                System.out.println(e.toString());
                zk = null;
            }
        }
    }

    synchronized public void process(WatchedEvent event) {
        synchronized (mutex) {
            mutex.notify();
        }
    }
두개의 클래스 모두 SyncPrimitive클래스를 상속 받는다. 모든 기본 요소들을 생성자에 넣어놓고 공통으로 실행되도록 한다. 예제를 간단한 상태로 유지하기 위해서 Barrier 객체와 Queue 객체에 쓰일 ZooKeeper 객체를 생성하도록 했다. 그리고 static 변수로 선언해서 이 객체를 참조할 수 있도록 했다. 이후 Barrier와 Queue 인스턴스에서 ZooKeeper 객체가 존재하는지 체크한다. 다른 방법으로 Barrier와 Queue 객체 생성자에 ZooKeeper 생성자를 파라미터로 받게 하는 방법이 있다.
  
 Watch 들이 프로세스 알람을 받도록 하기 위해서 `process()` 메소드를 사용한다. 이어지는 내용에서 Watch들에 관련한 일련의 코드들을 확인 할 수 있다. Watch는 ZooKeeper가 node의 변경을 클라이언트에 알려줄수 있도록 하는 내부 구조이다. 예를들어 클라이언트가 다른 클라이언트들이 barrier와 끊기는 순간을 기다리고 있다면 Watch를 세팅해서 특정 node가 수정되는것을 기다리게 된다. 그 시점이 대기상태가 끝났음을 나타낼수 있다. 이 부분이 이예제를 통해서 명확해질 것이다.

# Barriers

프로세스들이 연산을 시작하고 종료하는것을 동기화 할수 있게 하는것이 Barrier의 기본이다. 이를 구현하기 위한 일반적인 아이디어는 개별 프로세스 노드들을 가지고 있는 부모 barrier 노드를 통해 구현하는 것이다. barrier 노드를 `"/b1"` 이라고 가정하자. 각 프로세스는 `"p"`라고 하자. 각 노드에 해당하는 충분한 프로세스들이 생성되면, 일련의 프로세스들이 연산을 시작할 수 있다. 

이 예제에서 각 프로세스는 Barrier객체를 사용하므로 생성자에는 다음과 같은 파라미터들이 필요하다. 

* the address of a ZooKeeper server (e.g., "zoo1.foo.com:2181")
* the path of the barrier node on ZooKeeper (e.g., "/b1")
* the size of the group of processes

Barrier의 생성자는 Zookeeper 서버의 주소를 부모 클래스 생성자에 넘긴다. 부모클래스는 ZooKeeper 인스턴스가 없는 경우 생성한다. Barrier의 생성자는 ZooKeeper에 모든 프로세스 노드의 부모 노드인 barrer 노드들 생성한다. 이걸 루트라 하자 (Note: This is not the ZooKeeper root "/").

        /**
         * Barrier constructor
         *
         * @param address
         * @param root
         * @param size
         */
        Barrier(String address, String root, int size) {
            super(address);
            this.root = root;
            this.size = size;

            // Create barrier node
            if (zk != null) {
                try {
                    Stat s = zk.exists(root, false);
                    if (s == null) {
                        zk.create(root, new byte[0], Ids.OPEN_ACL_UNSAFE,
                                CreateMode.PERSISTENT);
                    }
                } catch (KeeperException e) {
                    System.out
                            .println("Keeper exception when instantiating queue: "
                                    + e.toString());
                } catch (InterruptedException e) {
                    System.out.println("Interrupted exception");
                }
            }

            // My node name
            try {
                name = new String(InetAddress.getLocalHost().getCanonicalHostName().toString());
            } catch (UnknownHostException e) {
                System.out.println(e.toString());
            }

        }
barrier에 진입하기위해 프로세스는 `enter()`메소드를 호출한다. 프로세스는 노드 이름에 호스트명을 사용해서 루트 아래에 노드를 생성한다. 그리고나서 충분한 프로세스들이 barrier에 진입할 때까지 대기한다. 루트 노드가 가진 `getChildren()`을 이용해서 자식의 갯수를 체크하고, 충분하지 않은 경우에는 알림을 기다리고 있는다. 프로세스가 getChildren() 메소드를 호출하도록 watch를 세팅하게되면 루트 노드에 변경이 있으면 알림을 받는다. 코드상에서 getChildren()메소드는 두개의 파라미터를 받는데, 하나는 읽어야할 노드이고, 두번째는 프로세스가 Watch를 사용하는지 여부를 알려줄 플래그 값이다. 코드상에서 플래그 값은 true이다. 

        /**
         * Join barrier
         *
         * @return
         * @throws KeeperException
         * @throws InterruptedException
         */

        boolean enter() throws KeeperException, InterruptedException{
            zk.create(root + "/" + name, new byte[0], Ids.OPEN_ACL_UNSAFE,
                    CreateMode.EPHEMERAL_SEQUENTIAL);
            while (true) {
                synchronized (mutex) {
                    List<String> list = zk.getChildren(root, true);

                    if (list.size() < size) {
                        mutex.wait();
                    } else {
                        return true;
                    }
                }
            }
        }
Note that enter() throws both KeeperException and InterruptedException, so it is the reponsability of the application to catch and handle such exceptions.

연산이 종료되면 프로세스는 `leave()`메소드를 호출하고 barrier를 떠난다. 먼저 자신에 해당하는 노드를 지우고, 루트노드의 자식들을 가져온다. 만약 하나라도 자식이 있으면 알림을 기다리고 있는다.(obs: note that the second parameter of the call to getChildren() is true, meaning that ZooKeeper has to set a watch on the the root node) 알림을 받는 순간 한번이상 루트노드가 자식노드를 가지고 잇는지 체크한다. 

        /**
         * Wait until all reach barrier
         *
         * @return
         * @throws KeeperException
         * @throws InterruptedException
         */

        boolean leave() throws KeeperException, InterruptedException{
            zk.delete(root + "/" + name, 0);
            while (true) {
                synchronized (mutex) {
                    List<String> list = zk.getChildren(root, true);
                        if (list.size() > 0) {
                            mutex.wait();
                        } else {
                            return true;
                        }
                    }
                }
        }
    }
Producer-Consumer Queues
A producer-consumer queue is a distributed data estructure thata group of processes use to generate and consume items. Producer processes create new elements and add them to the queue. Consumer processes remove elements from the list, and process them. In this implementation, the elements are simple integers. The queue is represented by a root node, and to add an element to the queue, a producer process creates a new node, a child of the root node.

The following excerpt of code corresponds to the constructor of the object. As with Barrier objects, it first calls the constructor of the parent class, SyncPrimitive, that creates a ZooKeeper object if one doesn't exist. It then verifies if the root node of the queue exists, and creates if it doesn't.

        /**
         * Constructor of producer-consumer queue
         *
         * @param address
         * @param name
         */
        Queue(String address, String name) {
            super(address);
            this.root = name;
            // Create ZK node name
            if (zk != null) {
                try {
                    Stat s = zk.exists(root, false);
                    if (s == null) {
                        zk.create(root, new byte[0], Ids.OPEN_ACL_UNSAFE,
                                CreateMode.PERSISTENT);
                    }
                } catch (KeeperException e) {
                    System.out
                            .println("Keeper exception when instantiating queue: "
                                    + e.toString());
                } catch (InterruptedException e) {
                    System.out.println("Interrupted exception");
                }
            }
        }
A producer process calls "produce()" to add an element to the queue, and passes an integer as an argument. To add an element to the queue, the method creates a new node using "create()", and uses the SEQUENCE flag to instruct ZooKeeper to append the value of the sequencer counter associated to the root node. In this way, we impose a total order on the elements of the queue, thus guaranteeing that the oldest element of the queue is the next one consumed.

        /**
         * Add element to the queue.
         *
         * @param i
         * @return
         */

        boolean produce(int i) throws KeeperException, InterruptedException{
            ByteBuffer b = ByteBuffer.allocate(4);
            byte[] value;

            // Add child with value i
            b.putInt(i);
            value = b.array();
            zk.create(root + "/element", value, Ids.OPEN_ACL_UNSAFE,
                        CreateMode.PERSISTENT_SEQUENTIAL);

            return true;
        }
To consume an element, a consumer process obtains the children of the root node, reads the node with smallest counter value, and returns the element. Note that if there is a conflict, then one of the two contending processes won't be able to delete the node and the delete operation will throw an exception.

A call to getChildren() returns the list of children in lexicographic order. As lexicographic order does not necessary follow the numerical order of the counter values, we need to decide which element is the smallest. To decide which one has the smallest counter value, we traverse the list, and remove the prefix "element" from each one.

        /**
         * Remove first element from the queue.
         *
         * @return
         * @throws KeeperException
         * @throws InterruptedException
         */
        int consume() throws KeeperException, InterruptedException{
            int retvalue = -1;
            Stat stat = null;

            // Get the first element available
            while (true) {
                synchronized (mutex) {
                    List<String> list = zk.getChildren(root, true);
                    if (list.size() == 0) {
                        System.out.println("Going to wait");
                        mutex.wait();
                    } else {
                        Integer min = new Integer(list.get(0).substring(7));
                        for(String s : list){
                            Integer tempValue = new Integer(s.substring(7));
                            //System.out.println("Temporary value: " + tempValue);
                            if(tempValue < min) min = tempValue;
                        }
                        System.out.println("Temporary value: " + root + "/element" + min);
                        byte[] b = zk.getData(root + "/element" + min,
                                    false, stat);
                        zk.delete(root + "/element" + min, 0);
                        ByteBuffer buffer = ByteBuffer.wrap(b);
                        retvalue = buffer.getInt();

                        return retvalue;
                    }
                }
            }
        }
    }
Complete Source Listing