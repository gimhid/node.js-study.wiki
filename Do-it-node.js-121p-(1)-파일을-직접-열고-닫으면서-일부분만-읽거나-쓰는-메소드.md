<pre>
open(path, flags, [mode], [callback])                         // 파일을 연다.(flags = 파일을 열기위한 모드설정 r, w, w+ a+ / [mode] : 선택적 항목으로, 파일시스템 접근모드 설정
 )
read(fd, buffer, offset, length, position, [callback])        // 지정한 부분의 파일 내용을 읽어들인다.
write(fd, buffer, offset, length, position, [callback])       // 파일의 지정한 부분에 데이터를 쓴다.
close(fd, [callback])                                         // 파일을 닫는다.
</pre>