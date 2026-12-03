<p align="center">
  <img src="https://raw.githubusercontent.com/843616120/843616120/main/stream.svg" width="100%" alt="Berry · 数据工程与实时计算">
</p>

你好，我是 **Berry** 👋 我用 Java 和 Flink 做实时数据处理。我喜欢拿一个具体问题来验证作业的行为：一条点击比文章先到，它最后还能算进热榜吗？

## 📰 实时热点新闻检测

在 **hotnews-realtime** 里，Flink 把 Kafka 中的文章和用户行为按文章 ID 关联。每 10 分钟，作业根据点击、分享和评论排出各分类的前五名。Redis 保存最新榜单，MySQL 保留历史结果。

我把开发时反复查的三个问题整理成了笔记：

| 问题 | 项目笔记 |
| --- | --- |
| 事件乱序到达，窗口什么时候结算？ | [事件时间与 Watermark](https://github.com/843616120/hotnews-realtime/blob/main/docs/02-事件时间与Watermark笔记.md) |
| 作业重启后，怎样核对恢复前后的结果？ | [Checkpoint 与一致性](https://github.com/843616120/hotnews-realtime/blob/main/docs/04-Checkpoint%20与一致性笔记.md) |
| 写入端变慢，反压会传到哪里？ | [反压压测与容量规划](https://github.com/843616120/hotnews-realtime/blob/main/docs/05-反压压测与容量规划.md) |

[查看项目源码与运行说明 →](https://github.com/843616120/hotnews-realtime)

## 🛠️ 技术栈

| | 项目中用到的工具 |
| --- | --- |
| 数据接入与计算 | `Java` · `Apache Kafka` · `Apache Flink` |
| 状态与结果存储 | `RocksDB` · `MySQL` · `Redis` |
| 测试与本地运行 | `Python` · `SQL` · `Docker Compose` |
