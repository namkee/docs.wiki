# Writing HTTP servers and clients
Vert.x allows you to easily write non blocking HTTP clients and servers.

## Creating an HTTP Server
The simplest way to create an HTTP server, using all default options is as follows:

    HttpServer server = vertx.createHttpServer();

## Configuring an HTTP server
If you don’t want the default, a server can be configured by passing in a HttpServerOptions instance when creating it:

    HttpServerOptions options = new HttpServerOptions().setMaxWebsocketFrameSize(1000000);
    HttpServer server = vertx.createHttpServer(options);

## Start the Server Listening
To tell the server to listen for incoming requests you use one of the listen alternatives.

To tell the server to listen at the host and port as specified in the options:

    HttpServer server = vertx.createHttpServer();
    server.listen();

Or to specify the host and port in the call to listen, ignoring what is configured in the options:

    HttpServer server = vertx.createHttpServer();
    server.listen(8080, "myhost.com");

The default host is 0.0.0.0 which means 'listen on all available addresses' and the default port is 80.

The actual bind is asynchronous so the server might not actually be listening until some time after the call to listen has returned.

If you want to be notified when the server is actually listening you can provide a handler to the listen call. For example:

    HttpServer server = vertx.createHttpServer();
    server.listen(8080, "myhost.com", res -> {
      if (res.succeeded()) {
        System.out.println("Server is now listening!");
      } else {
        System.out.println("Failed to bind!");
      }
    });

## Getting notified of incoming requests
To be notified when a request arrives you need to set a requestHandler:

    HttpServer server = vertx.createHttpServer();
    server.requestHandler(request -> {
      // Handle the request in here
    });

## Handling requests
When a request arrives, the request handler is called passing in an instance of HttpServerRequest. This object represents the server side HTTP request.

The handler is called when the headers of the request have been fully read.

If the request contains a body, that body will arrive at the server some time after the request handler has been called.

The server request object allows you to retrieve the uri, path, params and headers, amongst other things.

Each server request object is associated with one server response object. You use response to get a reference to the HttpServerResponse object.

Here’s a simple example of a server handling a request and replying with "hello world" to it.

    vertx.createHttpServer().requestHandler(request -> {
      request.response().end("Hello world");
    }).listen(8080);

### Request version
The version of HTTP specified in the request can be retrieved with version

### Request method
Use method to retrieve the HTTP method of the request. (i.e. whether it’s GET, POST, PUT, DELETE, HEAD, OPTIONS, etc).

### Request URI
Use uri to retrieve the URI of the request.

Note that this is the actual URI as passed in the HTTP request, and it’s almost always a relative URI.

The URI is as defined in Section 5.1.2 of the HTTP specification - Request-URI

### Request path
Use path to return the path part of the URI

For example, if the request URI was:

a/b/c/page.html?param1=abc&param2=xyz
Then the path would be

/a/b/c/page.html

### Request query

Use query to return the query part of the URI

For example, if the request URI was:

a/b/c/page.html?param1=abc&param2=xyz
Then the query would be

param1=abc&param2=xyz

### Request headers

Use headers to return the headers of the HTTP request.

This returns an instance of MultiMap - which is like a normal Map or Hash but allows multiple values for the same key - this is because HTTP allows multiple header values with the same key.

It also has case-insensitive keys, that means you can do the following:

    MultiMap headers = request.headers();
    
    // Get the User-Agent:
    System.out.println("User agent is " + headers.get("user-agent"));
    
    // You can also do this and get the same result:
    System.out.println("User agent is " + headers.get("User-Agent"));

### Request parameters

Use params to return the parameters of the HTTP request.

Just like headers this returns an instance of MultiMap as there can be more than one parameter with the same name.

Request parameters are sent on the request URI, after the path. For example if the URI was:

/page.html?param1=abc&param2=xyz
Then the parameters would contain the following:

param1: 'abc'
param2: 'xyz
Note that these request parameters are retrieved from the URL of the request. If you have form attributes that have been sent as part of the submission of an HTML form submitted in the body of a multi-part/form-data request then they will not appear in the params here.

### Remote address
The address of the sender of the request can be retrieved with remoteAddress.

### Absolute URI
The URI passed in an HTTP request is usually relative. If you wish to retrieve the absolute URI corresponding to the request, you can get it with absoluteURI

### End handler
The endHandler of the request is invoked when the entire request, including any body has been fully read.

### Reading Data from the Request Body
Often an HTTP request contains a body that we want to read. As previously mentioned the request handler is called when just the headers of the request have arrived so the request object does not have a body at that point.

This is because the body may be very large (e.g. a file upload) and we don’t generally want to buffer the entire body in memory before handing it to you, as that could cause the server to exhaust available memory.

To receive the body, you can use the handler on the request, this will get called every time a chunk of the request body arrives. Here’s an example:

    request.handler(buffer -> {
      System.out.println("I have received a chunk of the body of length " + buffer.length());
    });

The object passed into the handler is a Buffer, and the handler can be called multiple times as data arrives from the network, depending on the size of the body.

In some cases (e.g. if the body is small) you will want to aggregate the entire body in memory, so you could do the aggregation yourself as follows:

    Buffer totalBuffer = Buffer.buffer();
    request.handler(buffer -> {
      System.out.println("I have received a chunk of the body of length " + buffer.length());
      totalBuffer.appendBuffer(buffer);
    });
    
    request.endHandler(v -> {
      System.out.println("Full body received, length = " + totalBuffer.length());
    });

This is such a common case, that Vert.x provides a bodyHandler to do this for you. The body handler is called once when all the body has been received:

    request.bodyHandler(totalBuffer -> {
      System.out.println("Full body received, length = " + totalBuffer.length());
    });

### Pumping requests
The request object is a ReadStream so you can pump the request body to any WriteStream instance.

See the chapter on streams and pumps for a detailed explanation.

### Handling HTML forms

HTML forms can be submitted with either a content type of application/x-www-form-urlencoded or multipart/form-data.

For url encoded forms, the form attributes are encoded in the url, just like normal query parameters.

For multi-part forms they are encoded in the request body, and as such are not available until the entire body has been read from the wire.

Multi-part forms can also contain file uploads.

If you want to retrieve the attributes of a multi-part form you should tell Vert.x that you expect to receive such a form before any of the body is read by calling setExpectMultipart with true, and then you should retrieve the actual attributes using formAttributes once the entire body has been read:

    server.requestHandler(request -> {
      request.setExpectMultipart(true);
      request.endHandler(v -> {
        // The body has now been fully read, so retrieve the form attributes
        MultiMap formAttributes = request.formAttributes();
      });
    });

### Handling form file uploads

Vert.x can also handle file uploads which are encoded in a multi-part request body.

To receive file uploads you tell Vert.x to expect a multi-part form and set an uploadHandler on the request.

This handler will be called once for every upload that arrives on the server.

The object passed into the handler is a HttpServerFileUpload instance.

    server.requestHandler(request -> {
      request.setExpectMultipart(true);
      request.uploadHandler(upload -> {
        System.out.println("Got a file upload " + upload.name());
      });
    });

File uploads can be large we don’t provide the entire upload in a single buffer as that might result in memory exhaustion, instead, the upload data is received in chunks:

    request.uploadHandler(upload -> {
      upload.handler(chunk -> {
        System.out.println("Received a chunk of the upload of length " + chunk.length());
      });
    });

The upload object is a ReadStream so you can pump the request body to any WriteStream instance. See the chapter on streams and pumps for a detailed explanation.

If you just want to upload the file to disk somewhere you can use streamToFileSystem:

    request.uploadHandler(upload -> {
      upload.streamToFileSystem("myuploads_directory/" + upload.filename());
    });

WARNING
Make sure you check the filename in a production system to avoid malicious clients uploading files to arbitrary places on your filesystem. See security notes for more information.


## Sending back responses
The server response object is an instance of HttpServerResponse and is obtained from the request with response.

You use the response object to write a response back to the HTTP client.

### Setting status code and message

The default HTTP status code for a response is 200, representing OK.

Use setStatusCode to set a different code.

You can also specify a custom status message with setStatusMessage.

If you don’t specify a status message, the default one corresponding to the status code will be used.

### Writing HTTP responses

To write data to an HTTP response, you use one the write operations.

These can be invoked multiple times before the response is ended. They can be invoked in a few ways:

With a single buffer:

    HttpServerResponse response = request.response();
    response.write(buffer);

With a string. In this case the string will encoded using UTF-8 and the result written to the wire.

    HttpServerResponse response = request.response();
    response.write("hello world!");

With a string and an encoding. In this case the string will encoded using the specified encoding and the result written to the wire.

    HttpServerResponse response = request.response();
    response.write("hello world!", "UTF-16");

Writing to a response is asynchronous and always returns immediately after the write has been queued.

If you are just writing a single string or buffer to the HTTP response you can write it and end the response in a single call to the end

The first call to write results in the response header being being written to the response. Consequently, if you are not using HTTP chunking then you must set the Content-Length header before writing to the response, since it will be too late otherwise. If you are using HTTP chunking you do not have to worry.

### Ending HTTP responses

Once you have finished with the HTTP response you should end it.

This can be done in several ways:

With no arguments, the response is simply ended.

    HttpServerResponse response = request.response();
    response.write("hello world!");
    response.end();

It can also be called with a string or buffer in the same way write is called. In this case it’s just the same as calling write with a string or buffer followed by calling end with no arguments. For example:

    HttpServerResponse response = request.response();
    response.end("hello world!");

### Closing the underlying connection

You can close the underlying TCP connection with close.

Non keep-alive connections will be automatically closed by Vert.x when the response is ended.

Keep-alive connections are not automatically closed by Vert.x by default. If you want keep-alive connections to be closed after an idle time, then you configure setIdleTimeout.

### Setting response headers

HTTP response headers can be added to the response by adding them directly to the headers:

    HttpServerResponse response = request.response();
    MultiMap headers = response.headers();
    headers.set("content-type", "text/html");
    headers.set("other-header", "wibble");

Or you can use putHeader

    HttpServerResponse response = request.response();
    response.putHeader("content-type", "text/html").putHeader("other-header", "wibble");

Headers must all be added before any parts of the response body are written.

### Chunked HTTP responses and trailers

Vert.x supports HTTP Chunked Transfer Encoding.

This allows the HTTP response body to be written in chunks, and is normally used when a large response body is being streamed to a client and the total size is not known in advance.

You put the HTTP response into chunked mode as follows:

    HttpServerResponse response = request.response();
    response.setChunked(true);

Default is non-chunked. When in chunked mode, each call to one of the write methods will result in a new HTTP chunk being written out.

When in chunked mode you can also write HTTP response trailers to the response. These are actually written in the final chunk of the response.

To add trailers to the response, add them directly to the trailers.

    HttpServerResponse response = request.response();
    response.setChunked(true);
    MultiMap trailers = response.trailers();
    trailers.set("X-wibble", "woobble").set("X-quux", "flooble");

Or use putTrailer.

    HttpServerResponse response = request.response();
    response.setChunked(true);
    response.putTrailer("X-wibble", "woobble").putTrailer("X-quux", "flooble");

### Serving files directly from disk

If you were writing a web server, one way to serve a file from disk would be to open it as an AsyncFile and pump it to the HTTP response.

Or you could load it it one go using readFile and write it straight to the response.

Alternatively, Vert.x provides a method which allows you to serve a file from disk to an HTTP response in one operation. Where supported by the underlying operating system this may result in the OS directly transferring bytes from the file to the socket without being copied through user-space at all.

This is done by using sendFile, and is usually more efficient for large files, but may be slower for small files.

Here’s a very simple web server that serves files from the file system using sendFile:

    vertx.createHttpServer().requestHandler(request -> {
      String file = "";
      if (request.path().equals("/")) {
        file = "index.html";
      } else if (!request.path().contains("..")) {
        file = request.path();
      }
      request.response().sendFile("web/" + file);
    }).listen(8080);

Sending a file is asynchronous and may not complete until some time after the call has returned. If you want to be notified when the file has been writen you can use sendFile

NOTE
If you use sendFile while using HTTPS it will copy through user-space, since if the kernel is copying data directly from disk to socket it doesn’t give us an opportunity to apply any encryption.
WARNING
If you’re going to write web servers directly using Vert.x be careful that users cannot exploit the path to access files outside the directory from which you want to serve them. It may be safer instead to use Vert.x Web.

### Pumping responses

The server response is a WriteStream instance so you can pump to it from any ReadStream, e.g. AsyncFile, NetSocket, WebSocket or HttpServerRequest.

Here’s an example which echoes the request body back in the response for any PUT methods. It uses a pump for the body, so it will work even if the HTTP request body is much larger than can fit in memory at any one time:

    vertx.createHttpServer().requestHandler(request -> {
      HttpServerResponse response = request.response();
      if (request.method() == HttpMethod.PUT) {
        response.setChunked(true);
        Pump.pump(request, response).start();
        request.endHandler(v -> response.end());
      } else {
        response.setStatusCode(400).end();
      }
    }).listen(8080);


## HTTP Compression
HTTP 압축을 간편하게 지원합니다. 클라이언트에게 응답을 전송하기 전에 응답의 body 부분을 자동으로 압축할 수 있습니다. 

만일 클라이언트가 HTTP 압축을 지원하지 않는다면 압축하지 않은 응답으로 재 전송 합니다. 이로써 HTTP 압축을 지원하든 하지 않든 두가지 유형의 클라이언트를 모두 지원할 수 있게 합니다. 압축을 사용하려면 setCompressionSupported 메서드를 사용하면 됩니다.

압축은 기본적으로 비활성 되어있습니다.

HTTP 압축이 활성화 되어있다면 서버는 클라이언트의 Accpet-Encoding 헤더를 통해서 클라이언트가 압축을 지원하는지를 체크합니다. 보통 deflate 와 gzip을 사용합니다. 둘다 Vert.x는 지원합니다.

헤더가 존재하면 서버는 응답의 body를 자동으로 지원하는 방식중에 하나로 압축해서 클라이언트로 전송합니다.

압축은 네트워크 트래픽을 줄이는 효과가 있지만 CPU 부하가 있습니다. 

## Creating an HTTP client
기본 옵션으로 HttpClient 인스턴스를 생성할 수 있습니다.

    HttpClient client = vertx.createHttpClient();

클라이언트에 설정값을 지정하고 싶다면 이렇게 합니다. 

    HttpClientOptions options = new HttpClientOptions().setKeepAlive(false);
    HttpClient client = vertx.createHttpClient(options);

## Making requests
http client 는 매우 유연한 구조를 가지고 있어서 다양한 방법으로 요청을 생성할 수 있습니다.
동일한 host/port를 이용해서 반복적으로 요청을 생성해야 하는 경우가 있습니다. 요청 생성시마다 반복되는 코드를 줄이기 위해서 기본 host/port를 설정 할 수 있습니다. 

    HttpClientOptions options = new HttpClientOptions().setDefaultHost("wibble.com");
    // Can also set default port if you want...
    HttpClient client = vertx.createHttpClient(options);
    client.getNow("/some-uri", response -> {
      System.out.println("Received response with status code " + response.statusCode());
    });

만약 같은 클라이언트를 이용해서 수많은 다른 host/port 로 요청을 보내야 하는 경우라면 간단하게 host/port를 기입해주는 방법이 있습니다.

    HttpClient client = vertx.createHttpClient();
    
    // Specify both port and host name
    client.getNow(8080, "myserver.mycompany.com", "/some-uri", response -> {
      System.out.println("Received response with status code " + response.statusCode());
    });
    
    // This time use the default port 80 but specify the host name
    client.getNow("foo.othercompany.com", "/other-uri", response -> {
      System.out.println("Received response with status code " + response.statusCode());
    });

host/port 를 명시하는 두개의 메소드 모두 client를 이용해서 요청을 생성하는 모든 방법을 제공합니다.

### Simple requests with no request body
GET, OPTIONS, HEAD 처럼 요청에 body가 없는 상태로 HTTP 요청을 생성해야하는 경우가 있습니다. 
Vert.x에서 가장 간결하게 할 수 있는 방법은 Now 로 시작하는 메서드들을 사용하는 겁니다. 예를들면 getNow
이 메서드들은 http 요청을 생성하고 하나의 method 호출로 전송하고 응답이 오면 호출될 핸들러를 명시할수 있습니다. 

    HttpClient client = vertx.createHttpClient();
    // Send a GET request
    client.getNow("/some-uri", response -> {
      System.out.println("Received response with status code " + response.statusCode());
    });
    
    // Send a GET request
    client.headNow("/other-uri", response -> {
      System.out.println("Received response with status code " + response.statusCode());
    });

### Writing general requests
요청 method를 어떤것을 사용할지 실행중에 결정해야하는 경우도 있을 겁니다. 이러한경우 범용으로 사용할수 있는 request 메서드를 제공합니다. 실행시간에 HTTP method를 넘겨 줄 수 있습니다.

    HttpClient client = vertx.createHttpClient();
    
    client.request(HttpMethod.GET, "some-uri", response -> {
      System.out.println("Received response with status code " + response.statusCode());
    }).end();
    
    client.request(HttpMethod.POST, "foo-uri", response -> {
      System.out.println("Received response with status code " + response.statusCode());
    }).end("some-data");

### Writing request bodies
요청을 생성할때 body에 데이터를 써야하는 경우나 전송전에 헤더를 작성해야하는 경우가 있을 겁니다. post 메서드나 범용 메서드인 request 메서드를 통해서 사용할 수 있습니다.
이 메서드들은 요청을 즉시 전송하지 않고 HttpClientRequest 인스턴스를 리턴합니다. 이 인스턴스를 이용해서 body나 헤더를 작성할 수 있습니다.

    HttpClient client = vertx.createHttpClient();
    
    HttpClientRequest request = client.post("some-uri", response -> {
      System.out.println("Received response with status code " + response.statusCode());
    });
    
    // Now do stuff with the request
    request.putHeader("content-length", "1000");
    request.putHeader("content-type", "text/plain");
    request.write(body);
    
    // Make sure the request is ended when you're done with it
    request.end();
    
    // Or fluently:
    client.post("some-uri", response -> {
      System.out.println("Received response with status code " + response.statusCode());
    }).putHeader("content-length", "1000").putHeader("content-type", "text/plain").write(body).end();
    
    // Or event more simply:
    client.post("some-uri", response -> {
      System.out.println("Received response with status code " + response.statusCode());
    }).putHeader("content-type", "text/plain").end(body);

문자열을 UTF-8로 인코딩하거나 별도의 인코딩을 지정해줄수도 있고 버퍼를 통해 쓸수도 있습니다.

    request.write("some data");
    
    // Write string encoded in specific encoding
    request.write("some other data", "UTF-16");
    
    // Write a buffer
    Buffer buffer = Buffer.buffer();
    buffer.appendInt(123).appendLong(245l);
    request.write(buffer);

그냥 단일 문자열이나 버퍼를 HTTP 요청에 쓰는 경우 end 메서드에 넘겨줄 내용을 전달 할 수도 있습니다.

    request.end("some simple data");
    
    // Write buffer and end the request (send it) in a single call
    Buffer buffer = Buffer.buffer().appendDouble(12.34d).appendLong(432l);
    request.end(buffer);

write 메서드를 처음 호출할때 wire에 작성되어있는 헤더에쓰는 결과가 반환됩니다. 실제 쓰기는 비동기적으로 이루어지고 호출 응답이 있을때까지는 아무일도 일어나지 않을 겁니다.
body를 사용하는 Non-chunked HTTP 요청의 경우에는 Content-Length 헤더가 반드시 있어야 합니다. 따라서 chunked HTTP를 사용하지 않는다면 요청을 쓰기전에 Content-Length 헤더를 세팅해주어야만 합니다. 
요청에 보낼 문자열이나 버퍼를 넘기는 형태로 end 메서드를 호출하는 경우라면 Vert.x 가 자동적으로 요청을 쓰기전에 Content-Length 헤더값을 계산해서 세팅할 겁니다. 

만약 chunked HTTP를 사용한다면 Centent-Length 헤더를 세팅할 필요가 없습니다. 

### Writing request headers
아래와 같이 headers 메서드를 이용하면 multiMap에 헤더정보들을 세팅할 수 있습니다. 

    MultiMap headers = request.headers();
    headers.set("content-type", "application/json").set("other-header", "foo");

headers는 MultiMap 인스턴스이며 add, set, remove 메서드를 사용할 수 있습니다. http 헤더에는 특정 키에 하나이상의 값을 세팅할 수 있습니다.

또한 putHeader 메서드를 사용할 수 도 있습니다.

    request.putHeader("content-type", "application/json").putHeader("other-header", "foo");

요청에 헤드정보를 작성하려면 body부분이 기록되기전에 모두 작성되어야 합니다.

### Ending HTTP requests
HTTP 요청이 완료되었으면 마지막에 end 메서드를 호출해야만 합니다.

요청을 마무리하는 시점에 아직 쓰여지지 않은 헤더나, 완료로 표시해야되는 헤더들이 작성됩니다. 
요청은 여러가지 방법으로 마무리 할 수 있습니다. 전달인자가 없는 요청의 경우에는 간단하게 마무리 할 수 있습니다.

    request.end();

문자열이나 버퍼가 호출시에 제공되어야 하는 경우에는 end 메서드에 파라미터로 넘기거나 인자없이 end메서드를 호출하는 경우에는 write 메서드로 작성해줍니다.

    request.end("some-data");
    
    // End it with a buffer
    Buffer buffer = Buffer.buffer().appendFloat(12.3f).appendInt(321);
    request.end(buffer);

### Chunked HTTP requests
Vert.x는 HTTP 요청에 Chunked Transfer encoding 을 지원합니다.

요청 body를 chunk에 작성하도록 하는 것입니다. 보통 크기가 큰 body의 경우에 크기를 알지 못한채 서버에 스트림형태로 전송됩니다. 
setChunked 를 이용해서 요청을 chunk 에 넣을수 있습니다.
chunked 모드 에서는 모든 write 메서드 호출은 새로운 chunk에 쓰여지게 됩니다. 그러므로 미리 헤더에 Content-Length를 세팅할 필요가 없습니다.

    request.setChunked(true);
    
    // Write some chunks
    for (int i = 0; i < 10; i++) {
      request.write("this-is-chunk-" + i);
    }
    
    request.end();


### Request timeouts
setTimeout 메서드를 통해서 타임아웃을 세팅해줄 수 있습니다. 요청이 타임아웃기간동안 어떠한 데이터도 반환하지 않는 경우 예외 핸들러에(제공한다면)예외가 전달되고 요청은 종료됩니다.

### Handling exceptions
HttpClientRequest 인스턴스에 예외핸들러를 세팅해주면 요청시 발생하는 예외상황을 처리할 수 있습니다.

    HttpClientRequest request = client.post("some-uri", response -> {
      System.out.println("Received response with status code " + response.statusCode());
    });
    request.exceptionHandler(e -> {
      System.out.println("Received exception: " + e.getMessage());
      e.printStackTrace();
    });

2xx 가 아닌 응답에 대한 처리는 예외핸들러에서 지원하지 않으므로 HttpClientResponse 코드에서 처리 되어야 합니다.

    HttpClientRequest request = client.post("some-uri", response -> {
      if (response.statusCode() == 200) {
        System.out.println("Everything fine");
        return;
      }
      if (response.statusCode() == 500) {
        System.out.println("Unexpected behavior on the server side");
        return;
      }
    });
    request.end();

IMPORTANT
XXXNow 메서드는 예외핸들러를 처리할 수 없습니다. 


### Specifying a handler on the client request
클라이언트 요청 객체를 생성을 호출할때 응답핸들러를 제공하는 대신에 handler 메서드를 사용할 수 있습니다. 대신 요청이 생성된 이후 나중에 요청 객체 자체에 핸들러를 설정할 수는 없습니다. 

    HttpClientRequest request = client.post("some-uri");
    request.handler(response -> {
      System.out.println("Received response with status code " + response.statusCode());
    });

### Using the request as a stream
HttpClientRequest 인스턴스는 모든 ReadStream 인스턴스로부터 스트림을 전송할수 있는 WriteStream이기도 합니다. 
예를들어서 디스크의 파일을 http 요청 바디로 전송할수 있습니다.

    request.setChunked(true);
    Pump pump = Pump.pump(file, request);
    file.endHandler(v -> request.end());
    pump.start();



## Handling http responses
HttpClientRequest 객체에 핸들러를 직접 세팅하거나 request 메소드에 명시하는 방법으로 HttpClientResponse 의 인스턴스를 핸들링 할 수 있습니다. 응답의 상태코드를 확인하거나 상태 메시지는 statusCode / statusMessage 메서드를 통해서 확인 할 수 있습니다.

    client.getNow("some-uri", response -> {
      // the status code - e.g. 200 or 404
      System.out.println("Status code is " + response.statusCode());
    
      // the status message e.g. "OK" or "Not Found".
      System.out.println("Status message is " + response.statusMessage());
    });

### Using the response as a stream
HttpClientResponse 인스턴스는 모든 WriteStream 인스턴스에 펌프 할수 있는 ReadStream 이기도 합니다. 

### Response headers and trailers
Http 응답은 헤더를 포함할수 있습니다. headers 메서드로 헤더정보들을 확인할 수 있습니다. 
헤더 객체는 MultiMap 으로 반환되며 하나의 키에 하나이상의 값이 존재할 수 있습니다.

    String contentType = response.headers().get("content-type");
    String contentLength = response.headers().get("content-lengh");
    
Chunked HTTP 응답은 트레일러를 포함할수 있습니다. 응답 body의 마지막 chunk에 전송됩니다.
trailers 메서드를 통해서 확인할 수 있고 MultiMap 객체입니다.

### Reading the request body
응답의 헤더를 읽는데 성공했다면 응답핸들러가 호출됩니다. 

응답에 body가 포함되었다면 헤더가 읽힌 시점부터 여러개의 조각 형태로 도착합니다. 응답 핸들러를 호출하기 전에 모든 body의 내용이 도착할때까지 기다릴수 없습니다. 응답 내용이 매우 크면 대기시간이 길어질수 있고 메모리도 고갈될 수 있기 때문입니다. 

응답 body의 부분들이 도착하게 되면, body 조각을 버퍼로 표현해서 핸들러가 호출됩니다.

    client.getNow("some-uri", response -> {
      response.handler(buffer -> {
        System.out.println("Received a part of the response body: " + buffer);
      });
    });

응답 body가 그렇게 크지 않거나, 메모리에 모두 로딩된 채로 처리하고 싶은 경우라면 코드상에서 합칠 수 있습니다. 

    client.getNow("some-uri", response -> {
      // Create an empty buffer
      Buffer totalBuffer = Buffer.buffer();
      response.handler(buffer -> {
        System.out.println("Received a part of the response body: " + buffer.length());
        totalBuffer.appendBuffer(buffer);
      });
      response.endHandler(v -> {
        // Now all the body has been read
        System.out.println("Total response body length is " + totalBuffer.length());
      });
    });

또한 편리하게 bodyHandler 를 이용하면 응답을 모두 읽어낸 이후 모든 body 내용을 처리 할 수 있습니다. 

    client.getNow("some-uri", response -> {
      response.bodyHandler(totalBuffer -> {
        // Now all the body has been read
        System.out.println("Total response body length is " + totalBuffer.length());
      });
    });

### Response end handler
response 객체의 endHandler 모든 응답 body가 읽혀있거나 body가 없는 경우에 헤더를 모두 읽은 이후 응답핸들러가 호출된경우 호출됩니다.

### Reading cookies from the response
response 의 cookies 메서드를 통해서 쿠키 목록을 가져올 수 있습니다.
응답에서 Set-Cookie 헤더를 가지고 파싱해서 쓸수도 있습니다.

### 100-Continue handling
HTTP 1.1 명세에 의하면 클라이언트가 Expect: 100-Continue 헤더를 세팅할수 있고 나머지 요청 body를 존송하기 전에 요청헤더에 전송할 수 있습니다.
서버는 나머지 body를 전송해도 좋다는 의미로 잠정적인 Status: 100 (Continue) 상태를 응답합니다. 

여기의 아이디어는 많은 양의 데이터가 전송되기 전에 서버가 데이터를 받아들이거나 거절할수 있도록 합니다. 많은 양의 데이터를 전송했는데 서버에서 받아들이지 않는다면 네트워크 대역이 낭비되거나 서버가 데이터를 읽어서 무시하는데 로드가 걸릴 수 있기 때문입니다.

Vert.x sms 클라이언트 요청 객체에 continueHandler를 세팅할 수 있게 했습니다. 서버가 데이터를 받을수 있어서 Status: 100 (Continue) 응답을 주게되면 실행됩니다. 요청의 헤드를 전송하기 위한 sendHead 메서드와 결합해서 사용할 수 있습니다. 
The idea here is it allows the server to authorise and accept/reject the request before large amounts of data are sent. Sending large amounts of data if the request might not be accepted is a waste of bandwidth and ties up the server in reading data that it will just discard.

Vert.x allows you to set a continueHandler on the client request object

This will be called if the server sends back a Status: 100 (Continue) response to signify that it is ok to send the rest of the request.

This is used in conjunction with `sendHead`to send the head of the request.

Here’s an example:

HttpClientRequest request = client.put("some-uri", response -> {
  System.out.println("Received response with status code " + response.statusCode());
});

request.putHeader("Expect", "100-Continue");

request.continueHandler(v -> {
  // OK to send rest of body
  request.write("Some data");
  request.write("Some more data");
  request.end();
});
Enabling compression on the client
The http client comes with support for HTTP Compression out of the box.

This means the client can let the remote http server know that it supports compression, and will be able to handle compressed response bodies.

An http server is free to either compress with one of the supported compression algorithms or to send the body back without compressing it at all. So this is only a hint for the Http server which it may ignore at will.

To tell the http server which compression is supported by the client it will include an Accept-Encoding header with the supported compression algorithm as value. Multiple compression algorithms are supported. In case of Vert.x this will result in the following header added:

Accept-Encoding: gzip, deflate
The server will choose then from one of these. You can detect if a server ompressed the body by checking for the Content-Encoding header in the response sent back from it.

If the body of the response was compressed via gzip it will include for example the following header:

Content-Encoding: gzip
To enable compression set setTryUseCompression on the options used when creating the client.

By default compression is disabled.

Pooling and keep alive
Http keep alive allows http connections to be used for more than one request. This can be a more efficient use of connections when you’re making multiple requests to the same server.

The http client supports pooling of connections, allowing you to reuse connections between requests.

For pooling to work, keep alive must be true using setKeepAlive on the options used when configuring the client. The default value is true.

When keep alive is enabled. Vert.x will add a Connection: Keep-Alive header to each HTTP request sent.

The maximum number of connections to pool for each server is configured using setMaxPoolSize

When making a request with pooling enabled, Vert.x will create a new connection if there are less than the maximum number of connections already created for that server, otherwise it will add the request to a queue.

When a response returns, if there are pending requests for the server, then the connection will be reused, otherwise it will be closed.

This gives the benefits of keep alive when the client is loaded but means we don’t keep connections hanging around unnecessarily when there would be no benefits anyway.

Pipe-lining
The client also supports pipe-lining of requests on a connection.

Pipe-lining means another request is sent on the same connection before the response from the preceding one has returned. Pipe-lining is not appropriate for all requests.

To enable pipe-lining, it must be enabled using setPipelining. By default pipe-lining is disabled.

When pipe-lining is enabled requests will be written to connections without waiting for previous responses to return.

When pipe-line responses return at the client, the connection will be automatically closed when all in-flight responses have returned and there are no outstanding pending requests to write.

Server sharing
When several HTTP servers listen on the same port, vert.x orchestrates the request handling using a round-robin strategy.

Let’s take a verticle creating a HTTP server such as:

io.vertx.examples.http.sharing.HttpServerVerticle
vertx.createHttpServer().requestHandler(request -> {
  request.response().end("Hello from server " + this);
}).listen(8080);
This service is listening on the port 8080. So, when this verticle is instantiated multiple times as with: vertx run io.vertx.examples.http.sharing.HttpServerVerticle -instances 2, what’s happening ? If both verticles would bind to the same port, you would receive a socket exception. Fortunately, vert.x is handling this case for you. When you deploy another server on the same host and port as an existing server it doesn’t actually try and create a new server listening on the same host/port. It binds only once to the socket. When receiving a request it calls the server handlers following a round robin strategy.

Let’s now imagine a client such as:

vertx.setPeriodic(100, (l) -> {
  vertx.createHttpClient().getNow(8080, "localhost", "/", resp -> {
    resp.bodyHandler(body -> {
      System.out.println(body.toString("ISO-8859-1"));
    });
  });
});
Vert.x delegates the requests to one of the server sequentially:

Hello from i.v.e.h.s.HttpServerVerticle@1
Hello from i.v.e.h.s.HttpServerVerticle@2
Hello from i.v.e.h.s.HttpServerVerticle@1
Hello from i.v.e.h.s.HttpServerVerticle@2
...
Consequently the servers can scale over available cores while each Vert.x verticle instance remains strictly single threaded, and you don’t have to do any special tricks like writing load-balancers in order to scale your server on your multi-core machine.

Using HTTPS with Vert.x
Vert.x http servers and clients can be configured to use HTTPS in exactly the same way as net servers.

Please see configuring net servers to use SSL for more information.

WebSockets
WebSockets are a web technology that allows a full duplex socket-like connection between HTTP servers and HTTP clients (typically browsers).

Vert.x supports WebSockets on both the client and server-side.

WebSockets on the server

There are two ways of handling WebSockets on the server side.

WebSocket handler

The first way involves providing a websocketHandler on the server instance.

When a WebSocket connection is made to the server, the handler will be called, passing in an instance of ServerWebSocket.

server.websocketHandler(websocket -> {
  System.out.println("Connected!");
});
You can choose to reject the WebSocket by calling reject.

server.websocketHandler(websocket -> {
  if (websocket.path().equals("/myapi")) {
    websocket.reject();
  } else {
    // Do something
  }
});
Upgrading to WebSocket

The second way of handling WebSockets is to handle the HTTP Upgrade request that was sent from the client, and call upgrade on the server request.

server.requestHandler(request -> {
  if (request.path().equals("/myapi")) {

    ServerWebSocket websocket = request.upgrade();
    // Do something

  } else {
    // Reject
    request.response().setStatusCode(400).end();
  }
});
The server WebSocket

The ServerWebSocket instance enables you to retrieve the headers, path path}, query and uri URI} of the HTTP request of the WebSocket handshake.

WebSockets on the client

The Vert.x HttpClient supports WebSockets.

You can connect a WebSocket to a server using one of the websocket operations and providing a handler.

The handler will be called with an instance of WebSocket when the connection has been made:

client.websocket("/some-uri", websocket -> {
  System.out.println("Connected!");
});
Writing messages to WebSockets

If you wish to write a single binary WebSocket message to the WebSocket you can do this with writeBinaryMessage:

Buffer buffer = Buffer.buffer().appendInt(123).appendFloat(1.23f);

websocket.writeBinaryMessage(buffer);
If the WebSocket message is larger than the maximum websocket frame size as configured with setMaxWebsocketFrameSize then Vert.x will split it into multiple WebSocket frames before sending it on the wire.

Writing frames to WebSockets

A WebSocket message can be composed of multiple frames. In this case the first frame is either a binary or text frame followed by zero or more continuation frames.

The last frame in the message is marked as final.

To send a message consisting of multiple frames you create frames using WebSocketFrame.binaryFrame , WebSocketFrame.textFrame or WebSocketFrame.continuationFrame and write them to the WebSocket using writeFrame.

Here’s an example for binary frames:

WebSocketFrame frame1 = WebSocketFrame.binaryFrame(buffer1, false);
websocket.writeFrame(frame1);

WebSocketFrame frame2 = WebSocketFrame.continuationFrame(buffer2, false);
websocket.writeFrame(frame2);

// Write the final frame
WebSocketFrame frame3 = WebSocketFrame.continuationFrame(buffer2, true);
websocket.writeFrame(frame3);
In many cases you just want to send a websocket message that consists of a single final frame, so we provide a couple of shortcut methods to do that with writeFinalBinaryFrame and writeFinalTextFrame.

Here’s an example:

websocket.writeFinalTextFrame("Geronimo!");

// Send a websocket messages consisting of a single final binary frame:

Buffer buff = Buffer.buffer().appendInt(12).appendString("foo");

websocket.writeFinalBinaryFrame(buff);
Reading frames from WebSockets

To read frames from a WebSocket you use the frameHandler.

The frame handler will be called with instances of WebSocketFrame when a frame arrives, for example:

websocket.frameHandler(frame -> {
  System.out.println("Received a frame of size!");
});
Closing WebSockets

Use close to close the WebSocket connection when you have finished with it.

Streaming WebSockets

The WebSocket instance is also a ReadStream and a WriteStream so it can be used with pumps.

When using a WebSocket as a write stream or a read stream it can only be used with WebSockets connections that are used with binary frames that are no split over multiple frames.

Automatic clean-up in verticles
If you’re creating http servers and clients from inside verticles, those servers and clients will be automatically closed when the verticle is undeployed.