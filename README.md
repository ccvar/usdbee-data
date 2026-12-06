# USDBee 开放数据：内地人能办的香港银行卡、海外账户和 U 卡

这里是 [USDBee](https://usdbee.com) 网站全部卡片资料的结构化数据，每周自动从网站同步一次。

每张卡都逐项对照发卡方官网、条款和帮助中心整理，包括：

- 中国大陆居民能不能申请（可申请 / 有条件可办 / 暂停新申请 / 已停止服务 / 限制中国大陆，并说明是按国籍还是按居住地限制）
- 开户条件：是否接受内地身份证、中国护照，能否在内地远程申请，是否需要地址证明
- 费用：开卡费、年费 / 管理费、充值和转账、外币消费、取现
- 资料来源链接和核对日期
- 网上说法核对：X 和比较网站上的说法与官方条款是否一致
- 社区反馈：用户公开帖子里的个人经历（未经核实）

官网没有写明的字段留空，不用推广文章或论坛帖子补全。

## 文件

| 文件 | 内容 |
|---|---|
| [`data/cards.json`](data/cards.json) | 全部卡片的完整数据 |
| [`CARDS.md`](CARDS.md) | 卡片一览表（每周自动生成） |

数据也可以直接从网站获取：<https://usdbee.com/data/cards.json>

## 字段说明

- `status`：`open` 可申请、`limited` 有条件可办、`paused` 暂停新申请、`closed` 已停止服务、`unavailable` 限制中国大陆
- `restriction`：`unavailable` 时说明限制依据，`citizenship` 按国籍、`residence` 按居住地
- `kyc.*`：`yes` / `no` / `partial` / `unknown`（官网未注明）
- `verified_at`：最近一次对照官方资料核对的日期
- `sources`：每条信息的出处
- `claims`：网上说法核对，`verdict` 为 `true` 属实、`partial` 部分属实、`false` 与官方不符、`unverified` 无法核实
- `community`：用户公开帖子的个人经历，我们用自己的话概括，未经核实；`promo` 表示原帖含推广链接

## 使用许可

数据以 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hans) 许可发布。转载、引用或用于产品时，请注明来源 **USDBee（https://usdbee.com）** 并附上链接。

资料只供参考，不构成金融、法律或投资建议。银行和发卡方的规则随时会变，申请前请以官网为准。

---

**English:** Structured data on overseas bank accounts and crypto cards that mainland China residents can (or cannot) apply for, checked against each issuer's official terms, with sources and verification dates. Synced weekly from [usdbee.com](https://usdbee.com). Licensed CC BY 4.0, attribution required.
