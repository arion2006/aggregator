# 本 Fork 的部署说明（aggregator 免费节点聚合）

- 入口工作流：`.github/workflows/process.yaml`（Process），每 6 小时运行一次（cron `05 */6 * * *`，UTC），也可手动触发：Actions → Process → Run workflow。
- 配置文件：仓库根目录 `aggregator-config.json`（仓库密钥 `SUBSCRIBE_CONF` 的值就是这个文件名，改配置后提交推送即生效，下一次运行读取新配置）。
  - 来源在 `crawl` 段：`github`（内置搜索公开订阅链接）+ `telegram.channels`（频道名列表，可增删）。
  - 输出在 `groups.aggregator.targets`：clash / singbox / v2ray 三个格式。
  - 存储在 `storage`：engine=gist，凭据走仓库密钥 `PUSH_TOKEN`（classic PAT，仅 gist 权限），不要把令牌写进任何文件。
- 产物：同一个 Gist（id 见 aggregator-config.json 的 storage.items）内的 clash.yaml / singbox.json / v2ray.txt；订阅地址 = 对应文件的 raw 链接。运行失败时不会推送，Gist 保留上一次结果。
- 已删除上游自带的 collect / checkin / refresh 工作流（需要另外的密钥与账号配置，未启用以避免失败噪音）；delete.yaml 为每周清理旧运行记录，保留。
- 变量 `ENABLE_SPECIAL_PROTOCOLS=true`：保留 vless / hysteria2 等新协议节点。
