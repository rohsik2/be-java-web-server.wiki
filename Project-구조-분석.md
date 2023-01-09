```java
try (ServerSocket listenSocket = new ServerSocket(port)) {
        logger.info("Web Application Server started {} port.", port);

        // 클라이언트가 연결될때까지 대기한다.
        Socket connection;
        while ((connection = listenSocket.accept()) != null) {
            Thread thread = new Thread(new RequestHandler(connection));
            thread.start();
        }
}
```

기본적으로 위에 있는 코드를 통해 메인 함수를 통해 실행된 웹서버가 리스닝을 진행한다. 

리퀘스트가 들어올 경우 서비스는 새로운 RequestHandler 객체를 만들어 해당 리퀘스트를 담당한다.

```java
    try (InputStream in = connection.getInputStream(); OutputStream out = connection.getOutputStream()) {
            DataOutputStream dos = new DataOutputStream(out);
            byte[] body = "Hello World".getBytes();
            response200Header(dos, body.length);
            responseBody(dos, body);
    }

```
RequestHandler는 위와 같이 inputstream, outputstream을 이용해서 request를 받고 response를 쓰고 있다.

해당 코드 안에서 우리의 로직을 완성해 리턴을 하면 된다.

예제로 response200Header, responseBody 2가지 함수가 존재하고 있고, Header에서는 Header를 Body에서는 Message body를 만들어 리턴하고 있다.

이때 in, out은 stream임에 주의해야한다. stream을 통해 메세지가 추가로 올 수도있고, 추가로 올 경우 우리의 코드가 문제가 생기지 않도록 처리하는것이 어려울것 같다.

