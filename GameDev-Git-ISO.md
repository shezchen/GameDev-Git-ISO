# Git + GitHub + Rider 游戏开发团队标准工作流指南

> **适用范围**：Unity 游戏开发团队  
> **版本**：2026年1月  
> **工具栈**：Git + GitHub + JetBrains Rider

---

## 📋 目录

1. [核心概念](#核心概念)
2. [日常开发流程](#日常开发流程)
3. [命令行详细操作](#命令行详细操作)
4. [Rider 图形化操作](#rider-图形化操作)
5. [冲突解决](#冲突解决)
6. [团队协作规范](#团队协作规范)
7. [Unity 项目特殊注意事项](#unity-项目特殊注意事项)

---

## 核心概念

### Pull 的两种整合方式

#### 1. Merge（合并）
- **原理**：创建新的合并提交，保留完整分支历史
- **历史结构**：非线性，有分叉
- **优点**：安全，不改写历史，适合团队协作
- **缺点**：历史记录复杂

```bash
# 执行流程
git fetch origin        # 下载远程更新
git merge origin/main   # 创建合并提交
```

#### 2. Rebase（变基）
- **原理**：将本地提交"重放"到远程最新提交之后
- **历史结构**：线性，一条直线
- **优点**：历史清晰
- **缺点**：改写提交 SHA，已推送的提交 rebase 后需要强制推送

```bash
# 执行流程
git fetch origin
git rebase origin/main  # 重写本地提交历史
```

### Force Push 的两种方式

| 命令 | Rider 操作 | 安全性 | 使用场景 |
|------|-----------|--------|---------|
| `git push --force` | （需手动在终端执行） | ❌ 危险 | 极少使用 |
| `git push --force-with-lease` | **Rider "Force Push" 按钮** | ✅ 安全 | Rebase 后推送 |

**重要**：Rider 的 "Force Push" 按钮等同于 `git push --force-with-lease`（已被 JetBrains 官方文档确认）。

---

## 日常开发流程

### 标准流程（Feature Branch + Rebase + PR）

```
┌─────────────────────────────────────────────────┐
│ 1. 从最新 main 创建功能分支                      │
│ 2. 开发并提交                                    │
│ 3. 变基到最新 main（可选但推荐）                 │
│ 4. 推送到远程                                    │
│ 5. GitHub 上创建 Pull Request                    │
│ 6. Code Review（如有需要）                       │
│ 7. GitHub 上合并（Rebase 或 Squash）             │
│ 8. 删除远程分支                                  │
│ 9. 本地更新并清理                                │
└─────────────────────────────────────────────────┘
```

---

## 命令行详细操作

### 1. 开始新功能

```bash
# 确保 main 是最新的
git checkout main
git pull origin main

# 创建语义化分支名
git checkout -b feature/enemy-ai        # 新功能
git checkout -b fix/scene-loading-bug   # Bug 修复
git checkout -b refactor/inventory      # 重构
```

**分支命名规范**：
```
feature/功能名    - 新功能开发
fix/问题描述      - Bug 修复
refactor/模块名   - 代码重构
hotfix/紧急修复   - 生产环境紧急修复
chore/任务描述    - 杂项（配置、工具等）
```

---

### 2. 开发阶段

```bash
# 开发、测试、修改...

# 查看改动
git status
git diff

# 添加文件到暂存区
git add Assets/Scripts/EnemyAI.cs
# 或添加所有改动
git add .

# 提交（写清晰的提交信息）
git commit -m "实现敌人巡逻逻辑"
git commit -m "添加敌人攻击状态机"
```

**提交信息规范**：
- 使用动词开头（实现、添加、修复、优化、重构）
- 简洁明了，一句话说清改动
- 如有关联 Issue，添加引用（如 `#123`）

---

### 3. 准备提交 PR（变基到最新 main）

```bash
# 获取最新远程状态
git fetch origin

# 变基到最新 main（保持历史线性）
git rebase origin/main

# 如果有冲突
# 1. 解决冲突文件
# 2. 标记为已解决
git add <冲突文件>
# 3. 继续 rebase
git rebase --continue

# 如果 rebase 过程出错，可以中止
git rebase --abort
```

---

### 4. 推送到远程

```bash
# 首次推送（创建远程分支）
git push -u origin feature/enemy-ai

# 如果 rebase 后需要强制推送（安全版本）
git push --force-with-lease origin feature/enemy-ai
```

**⚠️ 重要**：
- ✅ 本地未推送的提交 rebase → 安全
- ❌ 已推送的提交 rebase → 需要强制推送（仅限个人分支）
- ❌ 共享分支（main、develop）→ 永远不要强制推送

---

### 5. PR Review 期间 main 有更新

```bash
# 再次变基到最新 main
git fetch origin
git rebase origin/main

# 强制推送更新 PR
git push --force-with-lease origin feature/enemy-ai
```

---

### 6. PR 合并后本地清理

```bash
# 切回 main 分支
git checkout main

# 拉取最新（包含你的合并）
git fetch origin --prune    # --prune 清理远程已删除的分支引用
git pull origin main

# 删除本地功能分支
git branch -d feature/enemy-ai

# 验证分支已清理
git branch -a
```

**配置自动清理**（推荐）：
```bash
git config --global fetch.prune true
# 之后每次 git fetch 自动清理
```

---

### 7. 快捷命令配置（可选）

```bash
# 设置别名
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status
git config --global alias.pushf 'push --force-with-lease'

# 使用示例
git co main
git pushf origin feature/enemy-ai
```

---

## Rider 图形化操作

### 1. 创建分支

**快捷键**：`Ctrl+Shift+` (反引号) 或 `Alt+9` 打开 Git 工具窗口

**操作步骤**：
1. 点击右下角分支名或 `Git` → `Branches...`
2. 点击 `+ New Branch`
3. 输入分支名（如 `feature/enemy-ai`）
4. 勾选 `Checkout branch`
5. 点击 `Create`

---

### 2. 提交改动

**快捷键**：`Ctrl+K`

**操作步骤**：
1. 按 `Ctrl+K` 打开 Commit 工具窗口
2. 在左侧勾选要提交的文件
3. 查看右侧 Diff（可按 `Ctrl+D` 查看详细改动）
4. 在底部 **Commit Message** 框输入提交信息
5. 点击 **Commit** 按钮

**Commit 前检查**（推荐配置）：
- 点击 Commit 按钮旁的齿轮图标 ⚙️
- 勾选：
  - ✅ **Reformat code**（代码格式化）
  - ✅ **Optimize imports**（优化引用）
  - ✅ **Check TODO**（检查 TODO 项）

---

### 3. 推送到远程

**快捷键**：`Ctrl+Shift+K`

**操作步骤**：
1. 按 `Ctrl+Shift+K` 打开 Push 对话框
2. 检查要推送的提交列表
3. （首次推送）点击目标分支名，输入远程分支名
4. 选择推送方式：
   - **Push**：普通推送（快进）
   - **Force Push**（下拉菜单）：等同于 `--force-with-lease`
5. 点击 **Push** 按钮

**Force Push 操作**（Rebase 后）：
1. 在 Push 对话框中
2. 点击 **Push** 按钮旁的下拉箭头 ▼
3. 选择 **Force Push**（这就是 `--force-with-lease`）

---

### 4. 拉取最新代码

**快捷键**：`Ctrl+T`

**操作步骤**：
1. 按 `Ctrl+T` 打开 Update Project 对话框
2. 选择更新策略：
   - **Merge**（默认，推荐）
   - **Rebase**（线性历史）
3. 点击 **OK**

---

### 5. Rebase 操作

**方法 A：通过 Branches 菜单**
1. `Git` → `Branches...` 或 `Ctrl+Shift+` (反引号)
2. 选择 `main` 分支
3. 右键 → `Rebase Current onto Selected`
4. 如有冲突，Rider 会打开冲突解决界面

**方法 B：通过 Git 工具窗口**
1. `Alt+9` 打开 Git 工具窗口
2. 在 Log 标签页，右键点击目标提交
3. 选择 `Rebase Current onto Selected`

---

### 6. 解决冲突（Rider 三向合并）

**冲突发生时**：
1. Rider 自动弹出冲突文件列表
2. 双击冲突文件打开 **Merge Dialog**（三向对比）
   - 左侧：`Your Version`（你的改动）
   - 中间：`Result`（最终结果）
   - 右侧：`Their Version`（远程改动）
3. 点击 **Accept Left**（接受你的） / **Accept Right**（接受远程）
4. 或手动编辑中间的 Result
5. 点击 **Apply** → **Mark as Resolved**
6. 所有冲突解决后，点击 **Continue Rebase**

---

### 7. 查看提交历史

**快捷键**：`Alt+9` 切换到 Git 工具窗口

**操作**：
- **Log** 标签页：查看提交图形
- 右键提交：
  - `Show Diff`：查看改动
  - `Copy Revision Number`：复制提交 SHA
  - `Cherry-Pick`：选择性应用提交

---

### 8. 删除分支

**操作步骤**：
1. `Git` → `Branches...`
2. 找到要删除的分支
3. 右键 → `Delete`
4. 确认删除

**清理远程已删除的分支引用**：
1. `Git` → `Fetch`
2. Rider 会自动清理（如果配置了 `fetch.prune`）

---

## 冲突解决

### Unity 场景文件冲突（特殊处理）

**预防措施**：
1. 团队沟通：避免多人同时编辑同一场景
2. 使用 Multi-Scene Editing（拆分场景）
3. 及时提交和拉取

**发生冲突时**：
1. 如果冲突简单，使用 Rider 三向合并
2. 如果场景冲突复杂：
   - **选项 A**：接受一方的版本，手动重新应用另一方的改动
   - **选项 B**：使用 Unity Smart Merge（配置 .gitattributes）
   ```gitattributes
   *.unity merge=unityyamlmerge
   *.prefab merge=unityyamlmerge
   ```

### 代码冲突

```bash
# 查看冲突文件
git status

# 在 Rider 中打开冲突文件（自动识别冲突标记）
<<<<<<< HEAD
你的代码
=======
远程代码
>>>>>>> origin/main

# 解决后标记为已解决
git add <文件名>
git rebase --continue
```

---

## 团队协作规范

### 1. 分支保护规则（GitHub 设置）

**推荐配置**（`main` 分支）：
- ✅ Require pull request reviews before merging
- ✅ Require status checks to pass before merging
- ✅ Require branches to be up to date before merging
- ❌ Allow force pushes（禁止强制推送到 main）

### 2. PR 合并策略选择

**在 GitHub PR 页面**：

| 策略 | 效果 | 适用场景 |
|------|------|---------|
| **Rebase and merge** | 保留所有提交，线性历史 | 大功能，步骤清晰 |
| **Squash and merge** | 压缩为一个提交 | 小功能、Bug 修复（推荐） |
| **Merge commit** | 创建合并提交 | 需要保留分支历史 |

**Unity 项目推荐**：
- 小功能/Bug → **Squash**（历史简洁）
- 大功能（多人协作）→ **Rebase**（保留步骤）

### 3. Commit Message 规范

```
类型(模块): 简短描述

详细描述（可选）

关联 Issue: #123
```

**类型**：
- `feat`: 新功能
- `fix`: Bug 修复
- `refactor`: 重构
- `docs`: 文档更新
- `chore`: 杂项（构建、工具）
- `test`: 测试

**示例**：
```
feat(敌人AI): 实现巡逻和追击状态切换

- 添加 PatrolState 和 ChaseState
- 使用状态机管理状态转换
- 优化寻路性能

Closes #42
```

---

## Unity 项目特殊注意事项

### 1. 必备配置文件

#### .gitignore（Unity 标准）
```gitignore
# Unity 生成文件
[Ll]ibrary/
[Tt]emp/
[Oo]bj/
[Bb]uild/
[Bb]uilds/
[Ll]ogs/

# IDE 文件
*.csproj
*.sln
.vs/
.idea/

# Unity 缓存
*.pidb
*.booproj
*.svd
*.pdb
*.mdb
*.opendb
*.VC.db

# OS 文件
.DS_Store
Thumbs.db
```

#### .gitattributes（Unity Smart Merge）
```gitattributes
# Unity YAML
*.unity merge=unityyamlmerge eol=lf
*.prefab merge=unityyamlmerge eol=lf
*.asset merge=unityyamlmerge eol=lf

# 二进制文件（LFS）
*.png filter=lfs diff=lfs merge=lfs -text
*.jpg filter=lfs diff=lfs merge=lfs -text
*.fbx filter=lfs diff=lfs merge=lfs -text
*.unitypackage filter=lfs diff=lfs merge=lfs -text
```

### 2. Git LFS（大文件存储）

```bash
# 安装 Git LFS
git lfs install

# 配置要跟踪的文件类型
git lfs track "*.psd"
git lfs track "*.fbx"
git lfs track "*.png"

# 拉取 LFS 文件
git lfs pull
```

### 3. 团队协作最佳实践

**场景分工**：
- 🎯 **避免**：多人同时编辑同一场景
- ✅ **推荐**：
  - 使用 Multi-Scene 拆分场景
  - 明确场景负责人
  - 频繁提交和拉取

**Prefab 工作流**：
- ✅ 尽量使用 Nested Prefab
- ✅ 小粒度拆分 Prefab（减少冲突）
- ⚠️ Prefab Override 要谨慎

**大文件处理**：
- ✅ 使用 Addressables 管理资源
- ✅ 配置 Git LFS
- ❌ 不要提交无用的大文件

---

## 常见问题 FAQ

### Q1: Push 被拒绝，提示 "non-fast-forward"？
**原因**：远程有新提交，你的本地落后了。

**解决**：
```bash
git fetch origin
git rebase origin/main  # 或 git merge origin/main
git push
```

### Q2: Rebase 后 Push 被拒绝？
**原因**：Rebase 改写了提交 SHA。

**解决**：
```bash
git push --force-with-lease origin <分支名>
```
**⚠️ 仅限个人分支！**

### Q3: 如何撤销刚才的 Commit（还没 Push）？
```bash
# 撤销提交，保留改动
git reset --soft HEAD~1

# 撤销提交和改动（危险！）
git reset --hard HEAD~1
```

**Rider 操作**：
1. `Alt+9` 打开 Git 工具窗口
2. 右键最新提交 → `Undo Commit...`
3. 选择 `Soft`（保留改动）或 `Hard`（丢弃改动）

### Q4: 如何查看某个文件的历史版本？
**Rider 操作**：
1. 在 Solution Explorer 中右键文件
2. `Git` → `Show History`
3. 选择提交，右键 → `Show Diff with Previous Version`

### Q5: 如何临时保存改动（切换分支）？
```bash
# 方式 1：Stash（Git 原生）
git stash save "临时保存的改动"
git checkout other-branch
# 切回来后
git stash pop

# 方式 2：Shelf（Rider 推荐）
```

**Rider 操作**：
1. `Ctrl+K` 打开 Commit 窗口
2. 选择改动文件 → 右键 → `Shelve Changes...`
3. 切换分支后，`Unshelve Changes...` 恢复

---

## 快速命令查询表

| 操作 | 命令行 | Rider 快捷键 |
|------|--------|-------------|
| 提交 | `git commit -m "msg"` | `Ctrl+K` |
| 推送 | `git push` | `Ctrl+Shift+K` |
| 拉取 | `git pull` | `Ctrl+T` |
| 创建分支 | `git checkout -b <name>` | `Ctrl+Shift+` (反引号) |
| 切换分支 | `git checkout <name>` | `Ctrl+Shift+` (反引号) |
| 查看历史 | `git log` | `Alt+9` → Log |
| 查看改动 | `git diff` | `Ctrl+D`（Commit 窗口中） |
| Rebase | `git rebase origin/main` | Branches → Rebase Current onto... |
| 解决冲突 | `git add` + `git rebase --continue` | Rider 自动引导 |

---

## 团队推荐工作流总结

```bash
# ========== 开始新功能 ==========
git checkout main
git pull origin main
git checkout -b feature/new-feature

# ========== 开发 ==========
# 编码、测试...
git add .
git commit -m "实现 XXX 功能"

# ========== 提交 PR 前 ==========
git fetch origin
git rebase origin/main              # 变基到最新
git push -u origin feature/new-feature

# ========== GitHub 上 ==========
# 1. 创建 PR
# 2. Code Review
# 3. 选择 "Squash and merge" 或 "Rebase and merge"
# 4. 勾选 "Delete branch"

# ========== 本地清理 ==========
git checkout main
git fetch origin --prune
git pull origin main
git branch -d feature/new-feature

# ========== 下一个功能 ==========
git checkout -b feature/next-feature
```

---

## 附录：Git 原理速查

### Merge vs Rebase 可视化

**Merge**：
```
            D -- E
           /      \
A -- B -- C        M  ← 合并提交
           \      /
            F -- G
```

**Rebase**：
```
A -- B -- C -- D -- E -- F' -- G'  ← 线性历史
```

### Force Push 的安全性

| 场景 | `--force` | `--force-with-lease` |
|------|-----------|----------------------|
| 本地未推送的提交 rebase | ⚠️ 可用但过度 | ✅ 最佳实践 |
| 已推送的个人分支 rebase | ❌ 危险 | ⚠️ 需确认无人依赖 |
| 共享分支（main）rebase | 💥 禁止 | 💥 禁止 |

---

**文档版本**：v1.0  
**最后更新**：2026年1月31日  
**维护者**：[团队名称]

---

> 💡 **提示**：新成员入职时，请结合本文档进行 Git 工作流培训。  
> 📚 **参考资源**：
> - [JetBrains Rider Git 文档](https://www.jetbrains.com/help/rider/Using_Git_Integration.html)
> - [Git 官方文档](https://git-scm.com/doc)
> - [Unity 版本控制最佳实践](https://docs.unity3d.com/Manual/Versioncontrol.html)
