- 코끼리를 냉장고에 넣는 방법 블로그 발췌

NodeJS 스트림을 이용한 입출력
이전 글에서 데이터 단위 입출력을 사용했다. 작은 용량의 데이터를 읽고 쓰는데에는 데이터 단위 입출력을 사용해도 문제가 되지 않지만 대용량 데이터인 경우 문제가 되기도 한다.

다음은 input.txt에서 읽은 대용량 파일을 readFileSync()를 통해 읽어온 후 writeFileSync()메서드를 통해 output.txt 파일에 출력하는 경우입니다.

<pre>
var fs = require('fs');
 
var data = fs.readFileSync('./input.txt', 'utf8');     // input.txt파일로부터 데이터 입력받음
 
var option = { encoding: 'utf8', flag: 'w' };
fs.writeFileSync('./output.txt', data, option);        // 입력받은 데이터를 output.txt로 출력
</pre> 
 
이 경우 input.txt 파일의 데이터가 100mb 라고 한다면 100mb의 텍스트를 입력을 통해 모두 다 읽어온 후 
output.txt에 모두 출력해주어야 합니다. 
여기서 중요한 점은 input.txt의 모든 데이터를 readFileSync()를 통해 읽어온 후에야 
output.txt로 출력 가능하다는 것입니다.

*일반 입출력 사용시
input.txt -> 입력스트림 -> 메모리에 데이터 전부 로딩 -> 출력스트림

만약 해당 어플리케이션 웹서버에서 동작한다면 readFileSync()를 사용했을때 
모든 데이터를 읽어 메모리에 올리게 되고 이는 많은 서버의 자원을 사용하게 됩니다. 
만약 동시에 여러명의 사용자가 동시에 이런 작업을 요청했다면 엄청난 부하가 걸리게 될 것입니다.

스트림을 이용하면 한번에 하나의 덩어리(chunk)씩 스트림으로 읽습니다.
또한 파이프로 클라이언트로의 출력스트림과 pipe를 통해 연결해주면 한덩어리씩 읽은것을 그대로 연결된 출력 스트림으로 보내게 되므로 자원을 엄청나게 효율적으로 절약할 수 있습니다.


*스트림을 통한 데이터 입출력 사용시
input.txt -> 입력스트림 -> 파이프 -> 출력스트림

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