# RemoteControllerCsharp

C#으로 작성된 간단한 원격 제어 클라이언트/서버 예제입니다. WinForms를 사용하여 구현되었습니다.
타켓프레임워크가 .NET4.0에서 .NET 4.8로 업그레이드 되었습니다.
개발환경이 기존 Visual Studio 2015 (v14)에서 Visual Studio 2022 (v17)로 업그레이드 되었습니다.

USAGE: 먼저 2대의 PC를 준비합니다. 한대는 타켓PC로, 다른 한대는 원격제어를 시도하는 PC로 사용됩니다. 

* Main window (초기 실행 시 보이는 화면으로 Host를 누르면 원격제어 받는 타켓 PC가 됩니다.) 
![alt tag](setupform.jpg)  

다른 PC에서 앱을 실행 후 위 타켓PC의 IP를 입력하고, Connect 버튼을 누르면 타켓 PC에 연결됩니다.

* 타켓 PC에 접속한 결과  
![alt tag](hostform.png)

Notes:  
- 기존 소스에서 원격PC와 로컬PC에서 마우스 위치 오차가 나오는 부분을 수정 하였습니다.
- 기존 로컬IP인 127.0.0.1 대신에 앱을 실행한 PC의 실제 IP 주소를 자동으로 가져오도록 수정 하였습니다.
- PC에서 앱을 실행하는 방법은 bin/Release/RemoteControl.exe 파일을 실행하면 됩니다. (Visual Studio에서 F5를 눌러 디버깅 모드로 실행할 수도 있습니다.)