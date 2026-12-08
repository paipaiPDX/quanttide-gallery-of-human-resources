# 获取飞书聊天记录工作流

绩效记录的证据来自飞书群聊，本流程把群聊记录取回为可引用的事实清单。

## 前置

- 本机已安装 `lark-cli`，且用户身份已授权：`lark-cli auth status` 中 user 状态为 ready。
- 读取操作均用 `--as user`（以用户本人身份），不用 bot。

## 定位群

```bash
lark-cli im +chat-search --query "群名关键词" --as user
```

从返回中取 `chat_id`（`oc_` 开头）。首次纳入观测的群，把 chat_id 与成员规模登记进对应 group 单元 `performance.md` 的「观测范围」。

## 拉取消息

```bash
# 人读：紧凑 Markdown
lark-cli im +chat-messages-list --chat-id oc_xxx \
  --start 2026-12-07 --end 2026-12-09 --order asc --page-all --concise --as user

# 机读：JSON，供统计
lark-cli im +chat-messages-list --chat-id oc_xxx \
  --start 2026-12-07 --end 2026-12-09 --order asc --page-all --as user --format json
```

- 时间窗口默认昨日起；跨周梳理时按周分窗。
- `--page-all` 自动翻页，最多 1000 页，常规群单窗口足够。

## 成员与租户

```bash
lark-cli im +chat-members-list --chat-id oc_xxx --as user --page-all --format json
```

成员按 `tenant_key` 分桶：公司租户、量潮创新联盟租户（实训基地侧）、外部租户。账号归属是绩效记录分流（tech/academy/institute）的依据。

## 活跃度统计

消息 JSON 与成员 JSON 按发送者 `ou_` 对齐聚类，得到每人分群发言条数。口径注意：

- 只统计 `sender.id_type` 为 `open_id` 的消息；
- 同一人双账号分桶后合并说明；
- 昵称与「用户XXXX」匿名账号在名单中如实保留，指认后再改名。

## 证据引用

绩效条目不粘贴大段原文，证据统一写「证据：群内 X 日 HH:MM 消息」；关键交付物（文件、链接）单独列出。
