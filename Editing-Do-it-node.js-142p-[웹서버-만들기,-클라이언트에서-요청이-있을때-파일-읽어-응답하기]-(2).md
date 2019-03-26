이미지 파일 외에도 텍스트 파일이나 음악파일 등을 클라이언트에 전송할 수 있다.<br>
<br>
res.writeHead() 에서 content-type 헤더값만 적절한 MIME Type으로 설정하면 된다.<br>
<br>
# Content Type의 값
* text/plain : 일반 텍스트 문서
* text/html : HTML 문서
* text/css : CSS 문서
* text/xml : XML 문서
* image/jpeg, image/png : JPEG파일, PNG파일
* videp/mpeg, audio/mp3 : MPEG 비디오 파일, MP3 음악파일
application/zip : ZIP 압축파일
<br>
MIME Type이란 multipurpose Internet Mail Extensions의 약어로, 메시지의 내용이 어떤 형식인지 알려주는 인터넷 표준

