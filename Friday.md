# 随笔

截图小软件： Snipaste

String userAgent = "Mozilla/5.0 (Windows NT 6.1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/29.0.1547.66 Safari/537.36";// 模拟浏览器

// 查询所有的主题
bin/kafka-topics.sh --zookeeper  192.168.1.113:2001 --list

// 查询所有的消费者组
bin/kafka-consumer-groups.sh --bootstrap-server kafkaIP:port --list

// 查询消费者组下消费者信息
bin/kafka-consumer-groups.sh --bootstrap-server kafkaIP:port --describe --group 消费者组名

// 查询topic的详细信息
bin/kafka-topics.sh --zookeeper zookeeperIP:port --topic topic名称 --describe




// 查看某个消费者组的消费详情：
bin/kafka-consumer-groups.sh --bootstrap-server kafkaIP:port--describe --group 消费者组名