# ChatRoom — C++ 高并发即时通讯服务器

> 自研 epoll Reactor 网络框架 · MySQL/Redis/SQLite 三存储 · TLS 端到端加密 · Protobuf 序列化

## 核心特性
业务：账号 / 好友与拉黑 / 群组与入群审批 / 私聊·群聊·公共聊天 / 离线投递 / 文件断点续传
技术：自研 Reactor 多线程网络栈 / TLS / 连接池 / Protobuf / 后台投递线程池

## 系统架构
（mermaid 图：Client --TLS--> TcpServer(Reactor线程池) --> ChatServer
                              --> MySQL / Redis / SQLite / FileTransferService）

## 技术亮点
1. 权限版本号原子缓存 —— 关系变更递增 generation，热消息路径只比较原子版本，消除重复 SQL
2. 投递状态异步落库 —— 网络线程只写 socket，"已投递"UPDATE 下沉后台队列
3. 跨实例唯一登录 —— 本地占位 + Redis SET NX EX 双重锁 + TTL 后台续期
4. 私聊事务原子性 —— 关系校验与消息写入同临界区，杜绝孤儿消息记录
5. 文件断点续传 —— .part 临时文件 + resume 状态落盘 + SHA256 校验 + 线程池下发

## 快速开始 / 测试（18 个 CTest）/ 目录结构



###### 局域网IP

```
hostname -I
```

------

###### 安装全部依赖

直接执行：

```bash
sudo apt update
```

然后：

```bash
sudo apt install -y \
  build-essential \
  cmake \
  pkg-config \
  default-libmysqlclient-dev \
  libssl-dev \
  libhiredis-dev \
  libsqlite3-dev \
  protobuf-compiler \
  libprotobuf-dev \
  libspdlog-dev \
  redis-server \
  mysql-server \
  unzip \
  openssl
```

检查：

```bash
g++ --version
cmake --version
protoc --version
openssl version
redis-server --version
```

检查 spdlog：

```bash
pkg-config --modversion spdlog
```

如果这些都正常，再继续。

------

###### 启动 MySQL

启动：

```bash
mysql -u root -p
```

------

###### 初始化 MySQL 表

项目有 6 个 SQL 文件。

一次性执行：

```bash
SOURCE /home/white/Programming/code_c++/ChatRoom/sql/001_create_users.sql;
SOURCE /home/white/Programming/code_c++/ChatRoom/sql/002_create_friends_and_events.sql;
SOURCE /home/white/Programming/code_c++/ChatRoom/sql/003_create_messages.sql;
SOURCE /home/white/Programming/code_c++/ChatRoom/sql/004_create_groups_and_offline_delivery.sql;
SOURCE /home/white/Programming/code_c++/ChatRoom/sql/005_create_file_transfers.sql;
SOURCE /home/white/Programming/code_c++/ChatRoom/sql/006_create_friend_blocks.sql;
```

输入密码：

```text
xiyoulinux
```

检查表：

```bash
show tables;
```

应该至少看到：

```text
+----------------------------+
| Tables_in_chatroom         |
+----------------------------+
| chat_groups                |//群组信息
| file_transfer_deliveries   |//文件投递状态表
| file_transfers             |//存储文件传输元数据
| friend_blocks              |//存储拉黑名单
| friend_events              |//好友操作日志
| friend_requests            |//好友申请
| friendships                |//好友关系
| group_join_requests        |//进群申请
| group_members              |//群组成员
| group_message_deliveries   |//群组消息投递私聊表
| group_messages             |//群聊消息实体
| messages                   |//饲料消息实体
| private_message_deliveries |//私聊消息投递状态表
| users                      |//用户账号密码
+----------------------------+
```

```
EXIT;
```

##### 启动 Redis

执行：

```bash
sudo systemctl enable --now redis-server
```

检查：

```bash
sudo systemctl status redis-server
```

------

##### 准备配置文件

先创建必要目录：

```bash
mkdir -p data
mkdir -p data/server_files
mkdir -p downloads
mkdir -p logs
```



##### 生成 TLS 开发证书

先给脚本增加执行权限

```bash
chmod +x scripts/generate_dev_tls_cert.sh
```

执行脚本,传入服务端的IP

```bash
./scripts/generate_dev_tls_cert.sh 172.17.0.1 config/tls
```

然后：

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
```
##### cmake配置
如果成功，执行：

```bash
cmake --build build -j$(nproc)
```
##### 启动
```
./build/chat_server
./build/chat_client 10.30.0.119 9000
```
