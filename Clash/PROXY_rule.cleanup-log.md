# PROXY_rule.yaml 重复规则清理记录

- 日期：2027-01-01
- 分支：master
- 处理原则：当自定义代理规则与已有专业规则集重复时，以专业规则集为准，从 PROXY_rule.yaml 删除重复项；其他未与专业规则集重复的自定义规则保留。
- 清理前备份：[`PROXY_rule.yaml.backup-20270101`](./PROXY_rule.yaml.backup-20270101)

## 删除的规则

| 删除规则 | 重复来源 | 判断依据 |
|---|---|---|
| `DOMAIN,fhnfile.oss-cn-shenzhen.aliyuncs.com` | China/China.yaml | 域名包含 `aliyun`，已被国内规则集的 `DOMAIN-KEYWORD,aliyun` 覆盖 |
| `DOMAIN-SUFFIX,googleapis.com` | Google/Google.yaml | Google 专业规则集已包含该域名后缀 |
| `DOMAIN-KEYWORD,github` | GitHub/GitHub.yaml | GitHub 专业规则集已包含 GitHub 关键词及相关域名 |
| `DOMAIN-SUFFIX,npmjs.org` | GitHub/GitHub.yaml | GitHub 专业规则集已包含 `npmjs.org` |

## 保留说明

- `tmdb`、`tmdb.org`、`themoviedb.org`、`api.thetvdb.com` 等与当前配置中的专用服务规则集未发现直接重复；即使在通用 Proxy 规则中有覆盖，也保留自定义代理规则，避免改变其原有策略组归属。
- Docker、个人站点、下载站及其他自定义条目未发现与已配置专业规则集的明确重复，均保留。
- 本次仅清理上述 4 条，不调整规则分组、顺序或策略组。

## 验证

- 已创建清理前完整备份。
- 主规则文件已提交更新；后续重新读取文件核对删除项。
