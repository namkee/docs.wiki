# Buffers
Vert.x 내부의 대부분의 데이터는 buffer를 이용해서 뒤섞인 상태로 존재합니다.

버퍼는 0 이나 그 이상의 바이트들의 연속입니다. 그자체를 읽어들일수 있거나 쓸수 있는 바이트들의 연속된 값입니다. 바이트들의 길이는 추가적으로 쓰일때 수용하기위해 필요한 만큼 자동적으로 확장됩니다. 쉽게 생각하자면 똑똑한 바이트 배열로 보면 됩니다.

## Creating buffers
정적 메서드인 Buffer.buffer 메서드를 통해서 Buffer를 생성할 수 있습니다. 
Buffer 는 문자열이나 바이트 배열로부터 생성될 수도 있고 빈 버퍼 또한 생성할 수 있습니다. 
버퍼를 생성하는 예제들입니다.
새로운 빈 버퍼를 생성하는 방법:

    Buffer buff = Buffer.buffer();

문자열로부터 버퍼를 생성하는 방법, 문자열은 버퍼안에서는 UTF-8로 인코딩 될겁니다. 

    Buffer buff = Buffer.buffer("some string");

문자열로부터 버퍼를 생성하는 방법 : 문자열은 메서드에 추가로 넘긴 인코딩 타입으로 인코딩 될겁니다.

    Buffer buff = Buffer.buffer("some string", "UTF-16");

바이트배열로 부터 생성하는 방법 :

    byte[] bytes = new byte[] {1, 3, 5};
    Buffer buff = Buffer.buffer(bytes);

초기 크기를 지정해서 버퍼를 생성 합니다. 버퍼에 채워질 데이터의 크기를 미리 알 수 있는 상황이라면 버퍼의 크기를 미리 명시적으로 지정해서 버퍼를 생성할 수 있습니다. 크기를 미리 지정하게되면 얼마나 메모리를 할당해야 하는지 초기에 알게되어 버퍼가 여러번 데이터를 쓰거나 크기를 변경할때 좀더 효율적으로 동작할 수 있습니다. 

이렇게 생성된 버퍼는 빈값입니다. 지정된 크기로 버퍼를 0으로 초기화해서 생성하는 것이 아닙니다.

    Buffer buff = Buffer.buffer(10000);


## Writing to a Buffer
버퍼에 데이터를 쓰는 방법은 두가지가 있습니다. 뒤에 붙이는방법과 무작위로 쓰는 방법이 있습니다. 둘다 버퍼는 항상 자동으로 바이트들을 감싸서 자동으로 확장합니다. 버퍼를 사용하면서 IndexOutOfBoundsException 는 발생할 가능성이 없습니다. 

### Appending to a Buffer
버퍼에다가 뒷붙이는 방법은 appendXXX 메서드를 사용하는 겁니다. append 메서드는 다양한 유형들을 모두 받아들이기 위해서 존재합니다. 메서드의 반환값은 버퍼자신이므로 체인으로 연결해서 사용할 수 있습니다. 

    Buffer buff = Buffer.buffer();
    buff.appendInt(123).appendString("hello\n");
    socket.write(buff);

### Random access buffer writes
setXXX메서드를 이용하면 버퍼의 특정 인덱스에 데이터를 쓸 수 있습니다. set 메서드는 다양한 데이터 유형을 지원하기위해 존재합니다. 모든 set 메서드는 첫번째 인자로 인덱스가 필요합니다. 데이터를 쓰기 시작한 첫번재 위치를 지정하기 위한 값입니다.

데이터를 받아들이기 위해서 필요한 만큼 버퍼는 항상 자동으로 확장됩니다.

    Buffer buff = Buffer.buffer();
    buff.setInt(1000, 123);
    buff.setString(0, "hello");


## Reading from a Buffer
getXXX 메서드를 이용해서 버퍼로부터 데이터를 읽을 수 있습니다. get 메서드는 다양한 데이터 유형으로 존재합니다. 첫번째 인자는 데이터가 존재하는 버퍼의 인덱스 값입니다. 

    Buffer buff = Buffer.buffer();
    for (int i = 0; i < buff.length(); i += 4) {
        System.out.println("int value at " + i + " is " + buff.getInt(i));
    }


## Buffer length
length 메서드를 통해서 버퍼의 길이를 얻을수 있습니다. 버퍼의 길이는 버퍼안에 존재하 가장 큰 값 인덱스 + 1 위치의 바이트 인덱스 입니다. 

## Copying buffers
copy 메서드가 버퍼를 복사하는 메서드 입니다.

## Slicing buffers
버퍼로부터 잘라낸 조각의 새로운 버퍼를 생성 할 수 있습니다. 내부 데이터를 복사하는 것은 아닙니다. 

## Buffer re-use
버퍼를 소켓이나 비슷한 공간에 쓰고 나서 재사용은 불가능 합니다. 