#안내
이 문서는 Localhost에서 JakduK 프로젝트 개발환경 구축에 대해 설명하는 문서이다.

#필요한 것들
JakduK 구동에 필요한것들에 대해 알아보자.
##꼭 필요한 것들
없으면 시작도 못하는 것들이다. 무조건 실치하자.
* JDK 1.8.x
* MongoDB 2.x.x
* Tomcat > 8.x.x

##있으면 좋고 없어도 상관 없음
BtrFS는 스토리지 서버를 구축할때 이용한다. Localhost에서는 따로 스토리지 서버를 만드는것보다 Localhost 파일 시스템을 이용하는게 더 낫다. elasticsearch는 검색 엔진이다. 없어도 JakduK이 돌아가는데 큰 문제는없다. 검색만 못할뿐..
* BtrFS
* elasticsearch 1.7.x

#개발환경 구성
JakduK를 설치할 시스템은 Linux다. Linux도 배포판이 다양한데 JakduK 프로젝트를 테스트 해본 배포판은 CentOS 6.6, Ubuntu 14.04, Mint 12.1 등이 있다. 따라서 이러한 배포판에서는 JakduK가 잘 돌아가는 것을 보장한다.
## JDK 설치
JDK를 설치하는 방법은 패키지 매니저(Redhat 계열은 yum, Debian 계열은 apt-get)를 이용하여 설치하는 것과, Oracle 홈페이지에 가서 다운로드하여 직접 설치하는 방법이 있다. 어떻게 설치하든 자유이며, 웹상에 설치하는 법이 워낙 많으니 따로 여기서 언급하지는 않겠다.

[ORACLE JDK DOWNLOAD](http://www.oracle.com/technetwork/java/javase/downloads/index.html)