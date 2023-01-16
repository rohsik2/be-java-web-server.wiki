# Http - HyperText Transfer Protocol
internet을 사용하기 위해서 정보를 주고받는 프로토콜로, World Wide Web이 탄생할 수 있는 배경이 된 프로토콜이다.

URL을 웹 브라우저에 넣게 되면 HTTP request를 서버로 보내게 되고, 이 요청을 받은 서버는 HTTP Response를 클라이언트에게 보내주게 된다. 이때 Request, Response를 조직하는 방법에 대해서 알아보자.

## HTTP Request
```
GET /index.html HTTP/1.1
Host: www.example.com
User-Agent: MyBrowser/1.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Connection: keep-alive
Upgrade-Insecure-Requests: 1

```
첫 줄(request line)에 HttpMethod, URL, http protocol version이 공백으로 구분되어있다.
이후 Host, User-Agent, Accept와 같은 각각의 헤더들에 대한 정보들로 이어져 구성이 되어있다.

### Http Method
#### CRUD
- GET : 특정 리소스를 가져올때 주로 사용함.
- POST : 새로운 데이터를 서버에 등록할때 주로 사용함.
- PUT : 기존 데이터의 내용을 업데이트할때 주로 사용함. - 이때는 해당 객체를 구성하기 위한 모든 데이터를 보냄.
- DELETE : 특정 데이터를 삭제할 경우 사용함.
- PATCH : 기존 데이터의 내용을 일부만 보내고 일부만 업데이트함.

#### NON-CRUD
- HEAD : GET과 비슷하지만 헤더만 받음으로 내용의 변경여부를 확인할때 주로 사용함.
- CONNECT : 네트워크 커넥션을 서버와 만들고 싶을때 사용함.
- OPTIONS : Allowed method를 가져오는 method. 해당 메소드를 통해 서버가 어떤 요청에 응답하는지 알 수 있다.
- TRACE : Debugging 용으로 사용하는 method

#### 멱등성 
POST를 제외한 모든 method들은 여러번 요청해도 그 결과가 달라지지 않아야 한다. 이를 멱등성이라고 부른다.

### Requested Resource
인터넷상에서 리소스를 표현하는 방법은 크게 3가지가 존재한다.

#### URI, URN, URL
- URI : Uniform Resource Identifier 어떤 정보든 리소스를 특정가능하면 URI이다.
- URN : Uniform Resource Name 이름을 통해 특정 리소스를 찾는 방법으로 모든 파일과 리소스에 고유 이름이 붙는다.
- URL : Uniform Resource Locator 위치를 통해 특정 리소스를 찾는 방법으로 주소체계와 비슷하다.



## Http Response
Http response는 크게 헤더와 바디로 나누어져 있고, 바디에는 주 컨텐츠가 헤더에는 여러 메타 데이터들이 들어있다.

```
HTTP/1.1 200 OK
Date: Mon, 01 Jan 2018 00:00:00 GMT
Server: MyServer/1.0
Content-Type: text/html; charset=UTF-8
Content-Length: 1234
Last-Modified: Sun, 31 Dec 2017 23:59:59 GMT
Connection: keep-alive

<!DOCTYPE html>
<html>
<head>
  <title>Example</title>
</head>
<body>
  <p>Hello World!</p>
</body>
</html>
```

### Http Headers
헤더의 첫번째 줄은 status line으로 불리며, 해당 라인에서는 http의 버전, 상태코드, 상태메세지가 존재한다.

#### Status Codes
- 200 OK : 요청에 잘 응답 했을때 사용한다.
- 201 CREATED : post 와 같이 특정 리소스를 만드는 요청에 성공했을때 사용한다.
- 204 NO CONTENT : 요청을 잘 처리했으나 보내줄 body가 없을 경우 사용한다.
- 302 FOUND : 회원가입 이후 리다이렉팅 할때 주로 사용함. 3xx 코드들은 주로 이렇게 사용하는 경우가 많음.
- 400 BAD REQUEST : 요청을 잘 받았으나 포맷에 맞지 않을 경우 사용한다.
- 500 INTERNAL SERVER ERROR : 내부적으로 요청을 처리중 문제가 발생할 경우 리턴하며 최악이다.

해당 코드들 뒤에 붙는 메세지는 strictly 정해지지 않았음. 해당 내용들은 Mozilla 에서 추천하는 방식 일뿐, 각각의 implementation 방법에 따라서 달라질 수 있음.

### Multipurpose Internet Media Extension

- String identifier로써 파일의 포맷을 보여주는데에 사용됨.
- Http request에 대한 응답을 보낼때 그 응답의 body 에 있는 파일의 종류를 표현할때 사용함.
- 이때 Content-Type이라는 헤더에 실어서 보내게 됨.


### 대표적인 Content-Type header

- 기본적으로 type/subtype 형태로 구성되어있음.
- application/json : json 형태의 정보를 application이 받아서 사용하도록 보낸다.
- text/html : html docs
- text/css  : css docs
- image/{image_type} : 해당 이미지 타입들
- application/pdf,json,javascript : 각 타입의 파일들
- appication/octet-stream : 특별히 정해지지 않은 binaryfile들
- audio/mpeg : 소리파일
- video/mp4 : mp4 file들

단, 이런한 MIME type 들은 정확한 specification을 통해서 모두가 공통으로 정해두고 사용하기 보다는, platform, implementation에 의해서 달라질 수 있다.