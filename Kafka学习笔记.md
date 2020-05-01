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

