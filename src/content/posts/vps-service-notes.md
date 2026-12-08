---
title: 给小 VPS 做一次服务整理
published: 2026-10-05
description: 记录我整理一台 Debian 小服务器时用到的目录、端口和备份习惯。
tags: [VPS, Debian, 运维]
category: VPS技术
draft: false
lang: zh_CN
---

## 为什么突然想整理

服务器用久了，最容易出现的情况就是：当初为了试东西临时跑了个服务，后来忘了它还在；配置文件散在几个目录里，哪天要迁移才发现自己也说不清哪些东西不能删。

这次我没打算大改，先把正在运行的东西列出来，再决定哪些要留。对个人用的小 VPS 来说，能看懂、能恢复，比把面板装得很全更重要。

## 先把现状记下来

我先看服务和监听端口：

```bash
systemctl --type=service --state=running
ss -tulpn
df -h
free -h
```

看到不熟悉的端口时，不急着关，先查它对应哪个进程、配置文件在哪。确认是之前测试留下的服务，再停掉并禁用：

```bash
sudo systemctl stop example.service
sudo systemctl disable example.service
```

这里的 `example.service` 要换成机器上的实际服务名。直接照抄命令肯定不行，先确认名字再操作。

## 把文件放到固定位置

我习惯把自己维护的服务放在 `/opt`，数据单独放到 `/var/lib` 或者服务自己的目录里。这样升级时不容易把配置和数据混在程序文件里：

```text
/opt/my-service/       程序或 Compose 文件
/etc/my-service/       配置和环境变量
/var/lib/my-service/   持久化数据
```

不需要每台机器都严格照这个结构来，但至少把路径写进自己的部署记录。半年后再回来看，会省不少猜测的时间。

## 备份要能还原

以前我会觉得“有定时备份就行”，后来发现更关键的是知道备份里有什么，以及是否真的能解开。现在至少会把配置、数据库和服务数据分开备份，并偶尔在临时目录里抽查归档：

```bash
tar -czf my-service-config.tar.gz /etc/my-service /opt/my-service
tar -tzf my-service-config.tar.gz | head
```

数据库最好用对应数据库的导出工具，别在服务还写数据时直接复制它的文件目录。备份文件也别长期只放在同一台 VPS 上，机器出问题时，本地那份往往也一起没了。

## 收尾

整理完之后，我给每个还在跑的服务留了一行说明：用途、监听端口、数据目录、备份位置和恢复方式。内容不复杂，但下次更新或迁移时能少走弯路。

小服务器不用追求什么都自动化。先把自己装过什么、数据放在哪、坏了怎么恢复说清楚，就已经比“能跑就行”踏实很多。
