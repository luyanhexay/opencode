# 本地客制化维护手册（Vendor Branch）

本文档用于规范本仓库的长期维护流程，目标是：

- 保留本地客制化修改。
- 低摩擦同步上游更新。
- 让编译分支始终可复现。

## 分支分层

- 上游镜像层：`vendor/upstream-dev`
  - 仅用于同步上游，不做本地开发。
- 功能补丁层：`feature/*`、`fix/*`、`chore/*`、`docs/*`
  - 一分支一主题，保持原子化。
- 集成发布层：`integration/my-production`
  - 只做集成，不直接开发。
- 本地编译层：`local/binary-build`
  - 从集成层快进同步，用于本地构建和二进制产出。

## 远程约定

- `upstream`：官方开源仓库。
- `fork`：个人仓库。

## 日常开发流程

1. 从集成分支切功能分支：

```bash
git switch integration/my-production
git switch -c feature/xxx
```

2. 只提交该功能相关文件，完成后推送到 `fork`。

3. 通过 `cherry-pick` 或 `merge --ff-only` 回灌到集成分支。

4. 将集成分支快进到编译分支并构建：

```bash
git switch local/binary-build
git merge --ff-only integration/my-production
cd packages/opencode
bun install && bun run script/build.ts --single
```

## 同步上游流程（推荐 Rebase）

1. 更新上游锚点：

```bash
git fetch upstream --prune
git switch vendor/upstream-dev
git reset --hard upstream/dev
```

2. 逐个功能分支 rebase 到新上游：

```bash
git switch feature/xxx
git rebase vendor/upstream-dev
```

3. 重建集成分支：

```bash
git switch integration/my-production
git reset --hard vendor/upstream-dev
git cherry-pick <feature-commit-1> <feature-commit-2> ...
```

## 本地环境改动约定

以下文件默认不进入共享分支（除非明确要推广到团队/CI）：

- `.npmrc`
- `bun.lock` 中仅由本地镜像源导致的 URL 变更

建议在提交前检查：

```bash
git status --short
git diff -- bun.lock .npmrc
```

## 紧急修复策略

- 若仅需引入上游单个修复，优先 `cherry-pick` 指定提交。
- 若某个客制化补丁与上游冲突严重，可单独回滚该功能分支，不影响其他补丁。

## 提交与命名建议

- 分支命名：`feature/*`、`fix/*`、`chore/*`、`docs/*`
- 提交信息：`type(scope): summary`
- 每个提交只做一件事，避免混杂功能、重构和环境变更。