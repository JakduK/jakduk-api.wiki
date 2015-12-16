#안내
이 문서는 Localhost에서 JakduK 프로젝트 개발환경 구축에 대해 설명하는 문서이다. 이 문서에서는 Eclipse를 통해 JakduK를 빌드하고 Localhost에서 실행해보는것 까지 알아볼 것이다.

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
##MongoDB 설치##
MongoDB 홈페이지에 가면 설치하는 방법을 쉽게 잘 설명해 두었다. 이곳을 방문하자!

[Install MongoDB](https://docs.mongodb.org/v3.0/administration/install-on-linux/)

##Tomcat 설치##
Apache Tomcat도 패키지 매니저로 설치하는것과 Apache Tomcat 홈페이지에서 직접 다운로드하여 설치하는 방법이 있다. 무엇을 설치하든 그것은 자유지만, 이 문서에서는 다운로드 하여 설치하는것으로 하겠다.

[Apache Tomcat](http://tomcat.apache.org/)

##Eclipse 설치##
Eclipse 최신 버전을 다운로드 하여 설치하자.

[Download Eclipse](https://www.eclipse.org/downloads/)

##JakduK 프로젝트 설치##
JakduK 프로젝트는 github.org에 소스코드가 올라가 있다. git clone 명령어로 가져오면 된다. (먼저 git이 설치되어 있어야 한다.)
Localhost의 적당한 폴더에서 다음의 명령어를 실행한다.

`# git clone https://github.com/Pyohwan/JakduK.git`

Eclipse를 실행한다음 Import -> Maven -> existing Maven Projects 로 이동한 다음에 위에서 git clone 한 소스코드를 선택하자.

