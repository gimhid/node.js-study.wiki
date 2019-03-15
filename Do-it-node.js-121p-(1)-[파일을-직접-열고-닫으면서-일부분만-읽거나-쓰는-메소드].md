<pre>

// 파일의 일부의 쓰기 읽기 작업을 할 때에는 open()함수를 필요로 하는데, 이것을 통해 파일디스크립터를 얻고 이것과 함께 작업할 수 있다.

fs.open(path, flags, [mode], [callback])                         // 파일을 연다.(flags = 파일을 열기위한 모드설정 r, w, w+ a+ / [mode] : 선택적 항목으로, 파일시스템 접근모드 설정)
fs.read(fd, buffer, offset, length, position, [callback])        // 지정한 부분의 파일 내용을 읽어들인다.(fd = 파일디스크럽터, fs모듈이 파일을 관리하기 위해 운영체제가 필요로 하는 파일의 정보를 담고 있음, openSync()에서 반환 / offset = 입력데이터를 읽기 시작할 위치 / position = 쓰기를 시작할 파일내 위치 / callback은 error와 bytes를 전달받는 함수를 사용해서 쓰기가 진행된 크기를 지정한다.)
fs.write(fd, buffer, offset, length, position, [callback])       // 파일의 지정한 부분에 데이터를 쓴다.
fs.close(fd, [callback])                                         // 파일을 닫는다.
</pre>