# Git 协作简明指南

## 先记住三件事

- **commit**：给当前修改存一张快照，并留一句说明。
- **push**：把本地的快照传到 GitHub。
- **pull**：把 GitHub 上的新改动取下来。

## 第一次使用

1. 把你的 GitHub 用户名告诉队长，让队长在仓库的 `Settings → Collaborators` 里邀请你。
2. 在 GitHub 上接受邀请。
3. 在机器狗或电脑上准备一个放代码的目录，然后执行：

   ```bash
   git clone https://github.com/jianchen114/gogogo_2027.git
   cd gogogo_2027
   git config user.name "你的名字"
   git config user.email "你的 GitHub 邮箱"
   ```

4. 配置 GitHub 登录（HTTPS 用 Token，或者用 SSH 公钥）。不要把 Token 写进代码或提交到仓库。

## 每次修改的流程

```bash
git pull
# 修改代码……
git status
git add .
git commit -m "简短说明这次改了什么"
git push
```

## 提交说明怎么写

写清楚“改了什么”，例如：

```text
dog1: 增加电量读取测试
修复串口打开失败时的报错提示
调参：降低前进速度，避免打滑
```

不要只写“111”“测试”“改一下”。

## 现在先遵守的约定

- 目前主线是 `master`，先不要自己开新分支；等分工确定后再统一约定分支。
- 改之前先 `git pull`，改完就 `commit` 并 `push`。
- 不要提交 `__pycache__/`、虚拟环境、视频、日志、模型权重、密码或 Token。
- 不要使用 `git push --force`，遇到冲突先停下来问队友。
