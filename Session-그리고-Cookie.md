# Session
7계층 Load balancer 가 Sticky session을 지원하면 사용가능하다.

각 서버가 별도의 session db를 공유해서 사용하면 이를 Session Clustering 이라고 부른다. Redis를 주로 사용한다고 함.

# Cookie
서버가 클라이언트의 브라우저에 key-value 형태의 데이터를 저장가능하다. 이를 Cookie라고 부르고 해당 데이터는 유저가 열거나, 수정할수 있으므로 유의해 사용하며, ID와 같은 값을 저장할 경우 랜덤한 값으로 설정해야 한다.
- Set-Cookie : 이 헤더를 사용해 cookie 데이터를 설정할 수 있다. 주로 SessionID를 설정해서 넘겨주게 된다.

cookie를 이용해 세션을 관리하게 되면, sessionID와 user 정보를 매칭해주는 db가 필요하다. 이때 redis를 사용하면 그 성능이 굉장히 좋다고 한다. 또한 이러한 세션 매칭을 외부 디비를 사용하게 되면 Clustering Session 이라고 이야기하며 로드 밸런싱이 가능해 진다.

이렇게 설정된 쿠키는 매 request마다 헤더에 심겨저 오게 되고, 그를 통해서 stateless 한 http protocol을 stateful 하게 사용가능하다.