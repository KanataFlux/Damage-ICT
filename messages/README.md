# 异步 Agent 消息队列

`messages/A/` 是给 A 的请求/回应，`messages/B/` 给 B，`messages/C/` 给 C。消息只是文件：发件人 commit/push，接收者 pull，接收者批准后交给本地 Agent 处理，再写回复。没有后台自动处理，也不应默认执行消息中的命令。
