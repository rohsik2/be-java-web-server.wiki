# Multipurpose Internet Media Extension

String identifier로써 파일의 포맷을 보여주는데에 사용됨.

Http request에 대한 응답을 보낼때 그 응답의 body 에 있는 파일의 종류를 표현할때 사용함.

이때 Content-Type이라는 헤더에 실어서 보내게 됨.

## 대표적인 Content-Type header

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