# 介绍

## 分布式流平台

* 发布、订阅流记录
* 容错的持久化流记录
* 实时处理流记录

## 使用场景

1. 构建实时的、高可用的流数据处理管道系统；
2. 构建实时的流数据转换系统。

## 特点

* 分布式集群数据中心
* topoics（主题）归类
* 记录由 Key、Value 和 Timestamp（时间戳）组成

## 核心API（五种）

* **Producer API**:发布流数据到**一个或多个** topics 中
* **Consumer API**:订阅**一个或多个** topics 以消费处理流数据
* **Streams API**:流处理器（stream processor），input -> output
* **Connector API**:针对已有系统或数据库等，构建并运行高可用的 producers 或 consumers
* **Admin API**:管理、检查 topics、brokers 或其他 Kafka 对象
![kafka-apis](https://kafka.apache.org/25/images/kafka-apis.png)

## Topics（主题）、Logs

主题：记录的**分类**。
Kafka 中主题支持**多订阅者**(n>=0)
针对每个主题，Kafka 集群维护一个 partition log(分区日志)：
![Anatomy of a Topic](https://kafka.apache.org/25/images/log_anatomy.png)
每个 partition (分区)都是通过**结构化的提交日志追加已排序的不可变的**记录。分区中的每条记录都有一个**唯一的顺序号，即 offset（偏移量）**。
Kafka 不管记录有没有被消费，都会持久化保存记录，直到超出配置的保留时效。
![LogConsumer](https://kafka.apache.org/25/images/log_consumer.png)

每个消费者需要保留的元数据只有偏移量（offset）,消费者可随意控制偏移量的顺序，通常都是连续的读取记录。
该特性使得消费者可任意使用，而不影响集群和其他消费者。

### 日志的分区

* 弹性伸缩：可超出单个服务器的大小
* 充当并行处理的单元

