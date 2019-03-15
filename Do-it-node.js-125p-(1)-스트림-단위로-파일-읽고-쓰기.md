파일을 읽거나 쓸 때 
데이터가 전달되는 통로인 스트림 단위로 처리할 수도 있다. (데이터 단위가 아닌)
스트림(Stream)은 프로그램과 입출력장치를 연결하기 위해 소프트웨어로 구현 된 통로로서, 운영체제가 제공한다.

<br>
<br>

파일에서 읽을때
 * createReadStream(path, [options])       // 파일을 읽기 위한 스트림 객체를 만듭니다.

파일에 쓸때
 * createWriteStram(path, [options])       // 파일을 쓰기 위한 스트림 객체를 만듭니다.     

/* 옵션으로는 flags, encoding, autoClose 속성이 들어 있는 자바스크립트 객체를 전달할 수 있다. */