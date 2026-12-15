# Donetick

简化任务与家务，支持协作管理日常事项。

上游 https://github.com/donetick/donetick

提交 d899231e2100030183e5ac2ffa60fd6fab5a36f6

镜像 donetick/donetick@sha256:2a9bc9ef5e874d74351b8711d2950bb4cd7df83ab24cf6cbab5f97b1450a5673

发布策略：接入 `lazycat-action` 自动检查上游更新与构建 `.lpk`（不自动提交应用商店审核，通过 `.github/workflows/update.yml` 自动出包与发布 Release）。

本地构建命令为 `lzc-cli project build`。
