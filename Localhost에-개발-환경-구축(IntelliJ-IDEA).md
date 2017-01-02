# 안내
이 문서는 Localhost에서 jakduk-api 프로젝트 개발환경 구축에 대해 설명하는 문서이다.  
이 문서에서는 IntelliJ IDEA를 통해 jakduk-api를 빌드하고 Localhost에서 실행해보는것 까지 알아볼 것이다.  

# 히스토리
* 2017.01.02 v0.7.7 반영
* 2016.01.31 처음 등록

# 필요한 것들
jakduk-api 구동에 필요한것들에 대해 알아보자.
## 꼭 필요한 것들
없으면 시작도 못하는 것들이다. 무조건 실치하자.
* JDK 1.8.x
* MongoDB 2.x.x
* git
* Node.js의 bower

## 있으면 좋고 없어도 상관 없음
BtrFS는 스토리지 서버를 구축할때 이용한다. Localhost에서는 따로 스토리지 서버를 만드는것보다 Localhost 파일 시스템을 이용하는게 더 낫다. elasticsearch는 검색 엔진이다. 없어도 jakduk-api이 돌아가는데 큰 문제는없다. 검색만 못할뿐..
* BtrFS
* elasticsearch 2.4.x

# 개발환경 구성
JakduK를 설치할 시스템은 Linux다. Linux도 배포판이 다양한데 JakduK 프로젝트를 테스트 해본 배포판은 CentOS 6.6, Ubuntu 14.04, Mint 12.1 등이 있다. 따라서 이러한 배포판에서는 JakduK가 잘 돌아가는 것을 보장한다.

## JDK 설치
JDK를 설치하는 방법은 패키지 매니저(Redhat 계열은 yum, Debian 계열은 apt-get)를 이용하여 설치하는 것과, Oracle 홈페이지에 가서 다운로드하여 직접 설치하는 방법이 있다. 어떻게 설치하든 자유이며, 웹상에 설치하는 법이 워낙 많으니 따로 여기서 언급하지는 않겠다.

[ORACLE JDK DOWNLOAD](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

설치 경로 : /usr/local/java

## MongoDB 설치
MongoDB 홈페이지에 가면 설치하는 방법을 쉽게 잘 설명해 두었다. 이곳을 방문하자!
[Install MongoDB](https://docs.mongodb.org/v3.0/administration/install-on-linux/)

## git 설치
jakduk-api 프로젝트는 github.org 저장소에 올라가있으므로 git clone 명령어를 이용하여 소스 코드를 얻을 수 있다. git을 쓸수 없는 환경이라면 github.org에서 zip 파일로 다운로드 해도 된다. git은 Linux에서 쉽게 설치가 가능하다.

Redhat

`# yum install git`

Debian

`# sudo apt-get install git`

## IntelliJ IDEA 설치
IntelliJ IDEA를 사용하기 위해서는 먼저 라이선스가 필요하다. 라이선스가 없다면 30일간 trial 버전을 다운로드하여 사용할 수 있다.
[Download IntelliJ IDEA](https://www.jetbrains.com/idea/#chooseYourEdition)

## jakduk-api 프로젝트 설치
jakduk-api 프로젝트는 github.org 레포지터리에 소스코드가 올라가 있다. IntelliJ IDEA에서 JakduK 프로젝트를 설치하고 연동하는 방법을 알아보자

### IntelliJ IDEA에서 jakduk-api 연동
맨 아래 Check out from Version Control을 선택하자. 

jakduk-api의 git clone URL
* https://github.com/JakduK/jakduk-api.git

물론, 터미널에서 먼저 git clone 명령으로 소스 코드를 내려받기한 후, IntelliJ IDEA에서 Import Project 해도 된다. 하지만 이 문서에서는 Check out from Verstion Control 기준으로 설명하겠다.
![2015-12-18 22 29 31](images/setup/idea_1.png)

github를 선택하면 github.org의 계정 정보를 입력하라고 나올것이다. 계정 정보를 입력하고 다음과 같이 JakduK의 Repository URL을 입력하자.
![2015-12-19 00 38 38](images/setup/idea_2.png)

왼쪽 화면의 Project 탭을 열어보면 다음과 같이 jakduk-api 모듈이 펼쳐질 것이다.
![jakduk_project01](images/setup/idea_10.png)

만일 Dependency jar를 모두 다운로드 하지 않았다면, Gradle 탭을 열어 Refresh 버튼을 누른다.
![2015-12-19 00 38 38](images/setup/idea_11.png)

Project Structure 설정 창을 띄워서 Project SDK가 1.8인지 그리고 Project language level이 8 인지 확인하자.
![2015-12-19 00 47 53](images/setup/idea_4.png)

이제 ApiApplication을 실행할 것이다. jakduk-api는 Spring Boot 기반이라 main 메소드를 실행하면 된다. Spring Boot의 임베디드 톰캣을 띄워줄 것이다.
![jakduk_edit_configurations01](images/setup/idea_12.png)

### Localhost에 맞는 JakduK 설정
Elasticsearch 정보다. 만약 설치를 안했다면 3줄 모두 지우자.
```
spring.data.elasticsearch.cluster-name=jakduk-elasticsearch
spring.data.elasticsearch.cluster-nodes=172.30.1.9:9300,172.30.1.37:9300
spring.data.elasticsearch.repositories.enabled=false

```

MongoDB 연결 정보가 있는 파일을 다음과 같이 고친다.

```
mongo.db.name=jakduk_test
mongo.host.name=http://localhost:27017
```

게시판에서 그림을 업로드 시 저장되는 경로이다. 사용자 환경에 맞게 설정하면 된다.

```
storage.image.path = /home/pyohwan/storage/image/
storage.thumbnail.path = /home/pyohwan/storage/thumbnail/
```

### swagger 접속
jakduk-api swagger를 접속해보자.
* http://localhost:8080/swagger-ui.html

![jakduk](images/setup/idea_15.png)


### jakduk-api 관리자 계정 생성
먼저 jakduk-api 관리자 계정이 필요하다. 관리자로 사용할 계정을 하나 생성하자. swagger의 /api/user (이메일 기반 회원 가입)을 이용하여 적당한 JSON을 생성하여 Try It out! 버튼을 클릭한다.

![jakduk](images/setup/idea_16.png)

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

### Batch 실행 하는 법
jakduk-api에서 사용하는 배치가 몇가지 있는데, batch 모듈을 참고하면 된다. 실행하는 법은 다음과 같다.

어떤 Job을 실행할지는 /jakduk-api/batch/src/main/java/com/jakduk/batch/configuraion/ 아래에 있는 Job 클래스 파일들 중 하나를 선택하면 된다. 
중 아래의 사진처럼 xxxJob Bean의 이름을 복사 하였다가 VM 옵션에 넣어준다.
![jakduk](images/setup/idea_14.png)

BatchApplicaiton을 Edit Configuraions을 눌러 VM options에 다음과 같은 설정을 넣어준다.
```
-Dspring.batch.job.names=initElasticsearchIndexJob -Dspring.batch.job.enabled=true
```
![jakduk](images/setup/idea_13.png)
마지막으로 BatchApplication을 Run 하면 된다.

### 게시판 말머리 데이터 입력 (jakduk-web 프로젝트가 필요하다.)
jakduk-api와 jakduk-web를 동시에 실행해야 한다.
[http://localhost:8080/admin](http://localhost:8080/admin)

Init Data 탭의 Init Board Category 항목을 선택하자.

