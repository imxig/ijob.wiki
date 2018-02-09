1，下载地址：http://kafka.apache.org/downloads

2，解压：tar -xzvf kafka_2.12-1.0.0.tgz

3，配置master：
   cd /http/run/soft/imli/kafka_2.12-1.0.0
   vim config/server.properties  
   ------------------------------------
   broker.id=0  
   listeners=PLAINTEXT://your.hostname.ip:9092  
   advertised.listeners=PLAINTEXT://your.hostname.ip:9092  
   log.dirs=/http/logs/kafka-logs  
   zookeeper.connect=zk1.hostname.ip:2181,zk2.hostname.ip:2181,zk3.hostname.ip:2181
   
   配置slave 1和2
   scp -r kafka 1.slave.imdst.com:/http/run/soft/imli/  
   scp -r kafka 2.slave.imdst.com:/http/run/soft/imli/
   #分别修改server.properties
   broker.id=1 和broker.id=2 

4，启动和关闭
   1）启动： ./kafka-server-start.sh -daemon  ../config/server.properties 
   2）关闭：./kafka-server-stop.sh
   
5，在任意一台机器上测试
   
   1）创建一个名为"mytest-topic"的topic，该topic切分为4份，每一份备份数为3
   
   ./kafka-topics.sh --create --zookeeper master.imdst.com:2181 --replication-factor 3 --partitions 4 --topic mytest-topic  

   2）列出所有topic
   ./kafka-topics.sh --list --zookeeper master.hdp.imdst.com:2181,1.slave.imdst.com:2181,2.slave.imdst.com:2181

   3）在zookeeper中可以查看到自己创建的topic

   cd ~/src/zookeeper/bin  
   ./zkCli.sh
   Connecting to localhost:2181  
   [zk: localhost:2181(CONNECTED) 0] ls /brokers/topics
   [mytest-topic, leoiceo-topic]
   
   
6，操作kafka
   创建topic
   ./kafka-topics.sh --create --zookeeper zk1.hostname.ip:2181 --partitions 1--replication-factor 1 --topic mytest-topic
   
   
   
   
   
   
