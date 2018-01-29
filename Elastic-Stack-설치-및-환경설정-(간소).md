### 주의

* 다양한 설치법 중 한 가지를 소개합니다
* 테스트 환경 설정이므로 실 사용시에는 사용자 needs에 맞게 설정하기를 권장합니다.
* AWS EC2에서 Elastic IP 설정을 안하면 서버를 Stop/Start 할 때 마다 kibana.yml에서 elasticsearch IP 주소를 변경해야 합니다.

### 목록

* [Java 1.8 Upgrade](#java)
* [Elasticsearch 설치](#install_elasticsearch)
* [Logstash 설치](#install_logstash)
* [Kibana 설치](#install_kibana)

---

<a name='java'></a>
### Java 1.8 Upgrade 

#### 설치된 Java 버전 확인

`$ java -version`

[[ images/install/java_version_before.png | height = 500px | width = 1024px]]

#### Java 1.7 제거

```
$ sudo yum remove java-1.7.0-openjdk.x86_64 -y
```

#### Java 1.8 설치

```
sudo yum install java-1.8.0-openjdk-devel.x86_64 -y
```

#### Java 버전 다시 확인 

`$ java -version`

[[ images/install/java_version_after.png | height = 500px | width = 1024px]]

---

<a name='install_elasticsearch'></a>
### Elasticsearch 설치

``` 
$ cd /etc/yum.repos.d/
$ sudo wget https://raw.githubusercontent.com/higee/elastic/class2/Week3_Elasticsearch/code/Install/elasticsearch.repo
$ sudo yum install elasticsearch-5.6.4 -y
$ sudo su
$ cd /etc/elasticsearch
$ wget https://raw.githubusercontent.com/higee/elastic/class2/Week3_Elasticsearch/code/Install/elasticsearch/jvm.options
$ wget https://raw.githubusercontent.com/higee/elastic/class2/Week3_Elasticsearch/code/Install/elasticsearch/elasticsearch.yml
$ ps -p 1
$ sudo chkconfig --add elasticsearch
$ sudo -i service elasticsearch start
```

---

<a name='install_logstash'></a>
### Logstash 설치

#### Logstash 다운로드

`$ wget https://artifacts.elastic.co/downloads/logstash/logstash-5.6.4.tar.gz`

[[ images/install/download_logstash.gif | height = 500px | width = 1024px]]

#### Logstash 설치 파일 압축 해제

`$ tar -xzvf logstash-5.6.4.tar.gz`

[[ images/install/uncompress_logstash.gif | height = 500px | width = 1024px]]

#### Logstash 설치 파일 제거

`$ rm logstash-5.6.4.tar.gz`

---

<a name='install_kibana'></a>
### Kibana 설치

```
$ cd /etc/yum.repos.d/
$ sudo wget https://raw.githubusercontent.com/higee/elastic/class2/Week3_Elasticsearch/code/Install/kibana/kibana.repo
$ sudo yum install kibana-5.6.4 -y
$ sudo chkconfig --add kibana

$ sudo wget
$ vim kibana.yml

$ sudo -i service kibana start
```

---


### Source

* [elastic reference - JVM Heap Size](https://www.elastic.co/guide/en/elasticsearch/reference/current/heap-size.html)
* [elastic reference - File Descriptor](https://www.elastic.co/guide/en/elasticsearch/reference/current/file-descriptors.html)
* [elastic reference - Virtual Memory](https://www.elastic.co/guide/en/elasticsearch/reference/current/vm-max-map-count.html)