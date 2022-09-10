# 도입이유
고립된 개발환경(isolated development environment)를 구현 필요
* 개발자간의 개발환경 차이로 인한 문제 해소
* 배포시 환경(리눅스, Node 16)과 동일하게 구성하여 원활한 배포환경 구축
<br/><br/>

# 사용방법
[참고 Visual Studio Code에서 Docker 컨테이너를 개발 환경으로 사용](https://docs.microsoft.com/ko-kr/training/modules/use-docker-container-dev-env-vs-code/)

1. vscode Extensions에서 **Remote - Containers** 설치
1. `docker-compose up -d`로 컨테이너 실행(이미 실행시 생략)
1. vscode 명령 팔레트(F1키 입력시 노출)에서 **reopen in container**을 검색 Remote Containers: 컨테이너에서 다시 열기를 클릭
1. 또는 vscode 좌하단의 아래 버튼 클릭 하여 **reopen in container** 검색
<img width="361" alt="vscode-remote-container-execute" src="https://user-images.githubusercontent.com/98215200/189316625-33593be8-38bf-46df-b275-3fd7d94d790f.png">
