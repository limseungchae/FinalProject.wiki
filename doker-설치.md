도커: https://url.kr/63vg4o


![20230614125523](https://github.com/limseungchae/FinalProject/assets/107556175/aceb02f0-092e-4ee5-b53a-229eeba7786a)


설치

새로운 centos79환경에서 시작함.
//ec2 기본설정
vi  /etc/hosts
프라이빗 ip centos79
127.0.0.1 localhost

localectl  set-locale  LANG=ko_KR.utf8
hostnamectl  set-hostname  centos79
timedatectl  set-timezone  Asia/Seoul
reboot

// 도커 설치
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
yum install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
// 도커 시작
sudo systemctl start docker
// 도커 실행
sudo docker run hello-world
// 부팅시 자동실행
systemctl enable docker.service
systemctl enable containerd.service


// 도커 정보 확인
docker info
// 도커 버전 확인
docker -v
// ip 확인해보기
ip addr

이전과 달리 3번이 생기게 된다. 도커의 격리된 공간과 외부가 통신할때 사용하는 ip주소이다.

// 도커 설치 이미지 확인
// ** 주의 아무거나 받으면 안되고, official이 붙거나, 아닌경우 좀 확인해봐야 한다.

docker search minecraft
docker search jenkins
docker search mariadb

description의 이름을 보고 받는다.
docker 허브에서 이름으로 검색하기

// 이미지 파일 다운
docker pull mariadb:10.6.14

// 이미지 파일 확인
docker images

// 이미지 파일 시작
docker run  --name mariadb10614 \
-p 3306:3306 \
--env MARIADB_USER=bigdata \
--env MARIADB_PASSWORD=bigdata2023 \
--env MARIADB_ROOT_PASSWORD=bigdata2023 \
-v mariadb_data:/var/lib/mysql \
-v mariadb_conf:/etc/mysql/conf.d \
mariadb:10.6.14

//sql
create database bigdata;

grant all privileges on bigdata.* to 'bigdata'@'%';

flush privileges;

docker  inspect  mariadb:10.6.14

// 도커 
docker exec -it  mariadb10614  /bin/bash

docker  ps

// 도커 정지
docker  stop   mariadb10614

// 도커 시작
docker start mariadb10614

**FTP로 옮겨놓은 도커이미지 로드하기(06/13일 수업때 배포한 이미지 있어야 합니다.)
// 도커 파일 이미지로 불러오기
docker load </home/centos/docker_oracle_11.2.0.2_xe.tar.gz

// 스왑파일 만들기
dd  if=/dev/zero  of=/swapfile  bs=1024  count=2097152
mkswap /swapfile
swapon /swapfile
chmod 600 /swapfile

// 오라클 이미지 파일 시작
docker run --name oracle11xe \
--shm-size=1g  -d \
-p 1521:1521 -p 9999:8080 \
-e ORACLE_PWD=bigdata2023 \
-e TZ="Asia/Seoul" \
-v oracle11xe_data/u01/app/oracle/oradata \
oracle/database:11.2.0.2-xe 

docker  logs  oracle11xe 

// bigdata 계정 생성
create tablespace ts_bigdata
datafile '/u01/app/oracle/oradata/XE/ts_bigdata.dbf'
size 100M autoextend on next 50M;

create user bigdata identified by bigdata2023
default tablespace ts_bigdata
temporary tablespace TEMP; 

grant connect, resource to bigdata;

alter user hr identified by hr account unlock;


oracle11xe 도커 이미지 안에서 실행(exec) sqlplus system/bigdata2023@//localhost:1521/XE 명령어를.
docker exec -ti oracle11xe \
sqlplus system/bigdata2023@//localhost:1521/XE

@?/rdbms/admin/utlsampl.sql

// **젠킨스 설치: 수업시간에 배포한 이미지2
docker run --name jenkins-docker -d \
-p 9562:8080 -p 50000:50000 \
-v /home/jenkins:/var/jenkins_home \
-u root \
-e TZ=Asia/Seoul \
-u root jenkins/jenkins:lts

// 수업시간에 오래걸렸던 jenkins 플러그인도 도커를 통해 받으면 빠르다!

yum install -y unzip

cd /home/centos

unzip jenkins_plugins_401_230610.zip

rm -rf *.zip
rm -rf *.gz
docker cp . jenkins-docker:/var/jenkins_home/plugins

ls /home/jenkins/plugins

docker restart jenkins-docker

// 암호 확인
docker logs jenkins-docker
4f4fa6e74bec4c5cbb4fd779431baefa
