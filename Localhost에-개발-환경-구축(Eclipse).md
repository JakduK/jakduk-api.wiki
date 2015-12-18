#안내
이 문서는 Localhost에서 JakduK 프로젝트 개발환경 구축에 대해 설명하는 문서이다.  
이 문서에서는 Eclipse를 통해 JakduK를 빌드하고 Localhost에서 실행해보는것 까지 알아볼 것이다.  
진행중 문제가 생기면 [모르모트의 환경설정 수기](https://github.com/Pyohwan/JakduK/issues/6)를 참고하면 도움이 될 것이다. 

#필요한 것들
JakduK 구동에 필요한것들에 대해 알아보자.
##꼭 필요한 것들
없으면 시작도 못하는 것들이다. 무조건 실치하자.
* JDK 1.8.x
* MongoDB 2.x.x
* Tomcat > 8.x.x
* git
* Node.js의 bower

##있으면 좋고 없어도 상관 없음
BtrFS는 스토리지 서버를 구축할때 이용한다. Localhost에서는 따로 스토리지 서버를 만드는것보다 Localhost 파일 시스템을 이용하는게 더 낫다. elasticsearch는 검색 엔진이다. 없어도 JakduK이 돌아가는데 큰 문제는없다. 검색만 못할뿐..
* BtrFS
* elasticsearch 1.7.x

#개발환경 구성
JakduK를 설치할 시스템은 Linux다. Linux도 배포판이 다양한데 JakduK 프로젝트를 테스트 해본 배포판은 CentOS 6.6, Ubuntu 14.04, Mint 12.1 등이 있다. 따라서 이러한 배포판에서는 JakduK가 잘 돌아가는 것을 보장한다.

JDK, Tomcat, Node가 설치된 경로는 자유롭게 정해서 할 수 있지만 이 문서에서는 /usr/local/ 에 설치할 것이다.

## JDK 설치
JDK를 설치하는 방법은 패키지 매니저(Redhat 계열은 yum, Debian 계열은 apt-get)를 이용하여 설치하는 것과, Oracle 홈페이지에 가서 다운로드하여 직접 설치하는 방법이 있다. 어떻게 설치하든 자유이며, 웹상에 설치하는 법이 워낙 많으니 따로 여기서 언급하지는 않겠다.

[ORACLE JDK DOWNLOAD](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

설치 경로 : /usr/local/java

##MongoDB 설치##
MongoDB 홈페이지에 가면 설치하는 방법을 쉽게 잘 설명해 두었다. 이곳을 방문하자!

[Install MongoDB](https://docs.mongodb.org/v3.0/administration/install-on-linux/)

##Tomcat 설치##
Apache Tomcat도 패키지 매니저로 설치하는것과 Apache Tomcat 홈페이지에서 직접 다운로드하여 설치하는 방법이 있다. 무엇을 설치하든 그것은 자유지만, 이 문서에서는 다운로드 하여 설치하는것으로 하겠다.

[Apache Tomcat](http://tomcat.apache.org/)

설치 경로 : /usr/local/tomcat
* 참고로 JakduK에서는 log 파일을 /usr/local/tomcat/logs 경로에 쌓고 있다. 만일 이 경로를 바꾸고 싶다면, JakduK/jakduk-web/resources/log4j.xml을 열어 경로를 바꿔주면 된다.

##git 설치##
JakduK 프로젝트는 github.org 저장소에 올라가있으므로 git clone 명령어를 이용하여 소스 코드를 얻을 수 있다. git을 쓸수 없는 환경이라면 github.org에서 zip 파일로 다운로드 해도 된다. git은 Linux에서 쉽게 설치가 가능하다.

Redhat

`# yum install git`

Debian

`# sudo apt-get install git`

##Node.js 및 bower 설치##
프론트엔드 JS 파일 버전 관리를 해주는 bower를 사용하기 위해서는 Node.js가 먼저 설치되어야 한다.

[Install Node.js](https://nodejs.org/en/)

설치 경로 : /usr/local/node

Node.js가 설치 되었다면 bower도 설치하자

`# npm install -g bower`

##Eclipse 설치##
Eclipse 최신 버전을 다운로드 하여 설치하자.

[Download Eclipse](https://www.eclipse.org/downloads/)

##JakduK 프로젝트 설치##
JakduK 프로젝트는 github.org에 소스코드가 올라가 있다. git clone 명령어로 가져오면 된다. (먼저 git이 설치되어 있어야 한다.)
Localhost의 적당한 폴더에서 다음의 명령어를 실행한다.

`# git clone https://github.com/Pyohwan/JakduK.git`

JakduK에서 사용하는 JS파일들을 설치해야 한다.
[JakduK 설치폴더]/jakduk-web 로 이동하여 bower 명령어를 실행한다.

`# bower install`

bower로 설치중 의존성이 있는 JS의 버전을 선택하지 못해 보기 중에 하나를 고르라고 한다. 아래의 예는 angular 버전을 고르라는 소린데 가장 높은 버전 1.4.8이 있는 5번을 선택하자. 이런식으로 다른 JS도 물어본다면 가장 높은 버전을 선택해 주면 된다.
```
Unable to find a suitable version for angular, please choose one:
    1) angular#>=1.3.0 which resolved to 1.3.20 and is required by angular-bootstrap#0.14.3, angular-slick-carousel#3.1.3 
    2) angular#~1.3.0 which resolved to 1.3.20 and is required by angular-slick#0.2.1 
    3) angular#>= 1.2.0 which resolved to 1.3.20 and is required by angular-ladda#0.3.1 
    4) angular#^1.1.5 which resolved to 1.3.20 and is required by angular-file-upload#2.2.0 
    5) angular#1.4.8 which resolved to 1.4.8 and is required by angular-animate#1.4.8, angular-cookies#1.4.8, angular-sanitize#1.4.8, angular-touch#1.4.8 
    6) angular#~1.4.0 which resolved to 1.4.8 and is required by angular-summernote#0.5.2, JakduK 
    7) angular#>= 1.0.8 which resolved to 1.4.8 and is required by angular-lazy-img#1.2.2 
    8) angular#>=1.2.0 which resolved to 1.4.8 and is required by ng-infinite-scroller-origin#1.2.1 
    9) angular#^1.2.9 which resolved to 1.4.8 and is required by angular-loading-bar#0.8.0 
    10) angular#^1.4.7 which resolved to 1.4.8 and is required by angular-bootstrap-lightbox#0.10.0Prefix the choice with ! to persist it to bower.json

? Answer:: 
```

###Eclipse에서 JakduK 연동###
Eclipse를 실행한다음 Import -> Maven -> existing Maven Projects 로 이동한 다음에 위에서 git clone 한 소스코드를 선택하자.

Eclipse의 왼쪽 Project Explorer에 보면 jakduk-common, jakduk-parent, jakduk-web 세개의 프로젝트가 나오면 된다.

###Localhost에 맞는 JakduK 설정###
MongoDB 연결 정보가 있는 파일을 다음과 같이 고친다.

/jakduk-web/resources-local/config/db/mongo.properties
```
mongo.db.name=jakduk_test
mongo.host.name=localhost
mongo.host.port=27017
```

게시판에서 그림을 업로드 시 저장되는 경로이다. 사용자 환경에 맞게 설정하면 된다.

/jakduk-web/resources-local/config/storage/file.properties
```
storage.temp.path = /home/pyohwan/tmp
storage.image.path = /home/pyohwan/storage/image/
storage.thumbnail.path = /home/pyohwan/storage/thumbnail/
```
###Ecpipse에서 Tomcat 연동###
Eclipse에서 Window -> Preferences -> Server -> Runtime Environments에서 Add 버튼을 누른다. 다운로드한 Tomcat 버전을 선택한 후 Tomcat을 설치한 경로를 지정해 주면 된다.

Eclipse의 하단 창에서 Servers 탭을 눌러보면, Tomcat v8.0 Server at localhost [Stooped,Republish]가 있는데 이것을 더블클릭 하자. Server Locations의 Deploy path를 webapps로 바꾼다.
![jakduk_eclipse01](https://cloud.githubusercontent.com/assets/1825642/11830215/1c4eb6ae-a3e6-11e5-9397-62b8e21a4a63.jpeg)

Servers 탭의 Tomcat v8.0 Server at localhost [Stooped,Republish] 오른 클릭 -> Add and Remove 선택.
왼쪽 Available에 있는 jakduk-web를 Configured로 옮긴다.

##JakduK 실행##
위의 과정을 모두 수행하였다면, Eclipse 하단의 Servers탭에서 Tomcat을 실행해볼 수 있다.
브라우저에 다음의 주소를 입력해보자.
[http://localhost:8080/jakduk-web/](http://localhost:8080/jakduk-web/)

###JakduK 관리자 계정 생성###
먼저 JakduK 관리자 계정이 필요하다. 관리자로 사용할 계정을 하나 생성하자.

![_jakduk](https://cloud.githubusercontent.com/assets/1825642/11832753/36ccd07e-a3ff-11e5-857b-78d26f97d07f.png)

현재 만들어진 계정의 권한은 '일반'이므로 '관리자'로 권한 상승이 필요하다.
터미널에서 mongo를 실행하자.
```
> use jakduk_test;
> db.user.find();
{ "_id" : ObjectId("5670f3b2e4b03f3068a9e28d"), "_class" : "com.jakduk.model.db.User", "email" : "admin@jakduk.com", "username" : "admin", "password" : "60416e087212bb6baf068eafb9fd5d02ee3f65eb265c352e459b7aae27ee4aa225650b73d05123d7", "roles" : [ 10 ], "about" : "" }
```

방금 추가한 관리자 데이터가 하나 나온다. 이 관리자 계정의 roles에 관리자 권한인 '90'을 추가해 주어야 한다. _id 필드에 위에서 find()한 _id 값을 넣어주면 된다.
```
> db.user.update({"_id" : ObjectId("5670f3b2e4b03f3068a9e28d")}, {$set:{"roles" : [10,90]}});
```

JakduK 웹페이지로 돌아가서 관리자 계정으로 로그인 한 후 관리자 페이지에 접속한다.
[http://localhost:8080/jakduk-web/admin](http://localhost:8080/jakduk-web/admin)

Init Data 탭의 Init Board Category 항목을 선택하자.

이것으로 Localhost에 JakduK 프로젝트 구축이 끝났다.