# 备份备注（ai-avatar-video）

> 本文件由备份流程自动添加，记录来源、审计结论与风险点，不代表安全背书。
> 榜单来源：https://weixin.qq.com/sph/AMBX0ZNXsh（微信视频号「AI早咖啡」· Skill 安装榜 2026-12-10）

## 对应榜单条目

第 05 项 ai-avatar-video（商业公司 Creatify · 8,900/天 · 累计 96.8 万）

## 基本信息

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/creatify-ai/ai-avatar-video |
| 备份仓库 | https://github.com/cenjinqing/jscode_ai-avatar-video |
| 关系 | fork，默认分支 main |
| 许可证 | MIT |
| 星标 | 40（2026-12-10 查询） |
| 体积 | 约 0.1 MB |
| 语言 | Markdown |
| 分支 / tag 页数 | 上游 1 / 1，备份 1 / 1（每页 100 条） |

## 用途

给照片配成会说话的人。Claude agent skill，调用 Creatify 平台 1,500+ 数字人头像做 talking-head 视频。

## 审计结论

仓库仅 `LICENSE`、`README.md`、`SKILL.md` 三个文件，无脚本、无 hooks、无 CI、无依赖。**干净**——纯提示词技能。

## 风险与注意事项

实际出片必须调用 Creatify 商业 API（需自己的 key 与额度），技能本身不含模型。

## 与上游同步

本仓库是 fork，可在 GitHub 页面点击 **Sync fork**；本地同步：

```bash
git remote add upstream https://github.com/creatify-ai/ai-avatar-video.git
git fetch upstream && git merge upstream/main
```
