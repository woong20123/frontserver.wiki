## 프로젝트 다운로드 ##
zip파일을 통한 다운로드

* https://bitbucket.org/jinny20123/modernserver/downloads/로 이동해서 다운받기

![소스코드 다운로드.png](https://bitbucket.org/repo/789z4G/images/1121555202-%EC%86%8C%EC%8A%A4%EC%BD%94%EB%93%9C%20%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C.png)

* 다운받은 zip파일을 원하시는 폴더에 압축을 해제 합니다

## 프로젝트 환경설정 ##
visual studio 2019 설치 필요

###라이브러리 압축풀기###

* 압축을 해제한 폴더 경로의 \Lib\ 폴더로 이동합니다. 

* Lib들의 압축을 풀어줍니다. 

![라이브러리.png](https://bitbucket.org/repo/789z4G/images/1652295123-%EB%9D%BC%EC%9D%B4%EB%B8%8C%EB%9F%AC%EB%A6%AC.png)

* 위의 그림과 같이 셋팅해줍니다.

### 프로젝트 실행 ###

* ModernServer.sln 파일을 더블클릭해서 프로젝트를 시작합니다. 

* 솔루션 플랫폼을 x64로 셋팅합니다.

* Example프로젝트인 PokerServe가 수행 될 수 있도록 활성 솔루션을 DebugPoker로 설정합니다. 

![솔루션구성.png](https://bitbucket.org/repo/789z4G/images/1644015021-%EC%86%94%EB%A3%A8%EC%85%98%EA%B5%AC%EC%84%B1.png)

* 솔루션을 전체 빌드합니다. 

### 사용 라이브러리 목록 ###
\Lib\ 폴더로 이동하면 프로젝트에서 사용중인 라이브러리를 확인 할 수 있습니다. 

* boost
* tbb
* gTest
* Mysql
* zookeeper

### 라이브러리 dll 파일 복사 ###

Debug 구동시

* \x64\Debug 폴더에 dll 파일을 복사합니다.
* tbb 경로 Lib\tbb44_20160128oss\bin\intel64\vc14
* mysql 경로 Lib\mysql_winx64\lib64

![dll.png.jpg](https://bitbucket.org/repo/789z4G/images/3394241077-dll.png.jpg)

### config 파일 셋팅 ###

Config\Poker\config 폴더를 실행 파일이 있는 곳으로 복사합니다.