# Git 批量操作命令

批量操作目录中所有 Git 仓库：提交推送、拉取、合并分支。

## 参数

$ARGUMENTS: 子命令和选项，格式见下方

## 子命令

```
/git                          # 默认：批量提交推送当前分支
/git push                     # 同上，显式写法
/git pull                     # 批量拉取当前分支的远程更新
/git merge <branch>           # 把指定分支拉取并合并到当前分支
/git ~/projects               # 指定目录，批量提交推送
/git pull ~/projects          # 指定目录，批量拉取
```

**子命令识别规则：**
- 第一个参数是 `push`/`pull`/`merge` → 子命令
- 第一个参数是路径或 "所有" → 默认 push 子命令 + 指定目录
- 无参数 → push + 当前目录

---

## 通用步骤

### 1. 扫描 Git 仓库

```bash
find <目录> -name ".git" -type d -maxdepth 3 2>/dev/null
```

### 2. 检测每个仓库的当前分支

```bash
git -C <仓库> branch --show-current
```

---

## 子命令 A：push（默认） — 批量提交推送

### 核心规则：二进制文件统一管理

**二进制文件必须放在 `bin/` 目录中，由 `.gitignore` 统一忽略！**

标准 .gitignore 应包含：
```gitignore
/bin/
*.log
nohup.out
*.tmp
*.temp
*.swp
*~
.idea/
.vscode/
node_modules/
vendor/
.DS_Store
```

### 执行流程

对每个仓库：

**2.1 检查状态**
```bash
cd <仓库> && git status --porcelain
```
输出为空则跳过。

**2.2 预检查：验证二进制文件位置**
```bash
# 确保 .gitignore 包含 /bin/
grep -q "^/bin/$" .gitignore 2>/dev/null || echo "/bin/" >> .gitignore

# 检查二进制文件是否在错误位置
for f in $(find . -maxdepth 4 -type f ! -name "*.*" ! -path "./.git/*" ! -path "./bin/*" ! -path "./node_modules/*" ! -path "./vendor/*" 2>/dev/null); do
    if file "$f" 2>/dev/null | grep -qE "(ELF|Mach-O|executable)"; then
        # 停止并警告，不自动修复
    fi
done
```
发现错误位置的二进制文件 → **停止该仓库的提交，警告用户**。

**2.3 清理日志文件**
```bash
[ -f "nohup.out" ] && rm nohup.out
git rm --cached nohup.out 2>/dev/null || true
```

**2.4 查看变更 → 生成提交信息**
- 遵循 Conventional Commits 格式
- 末尾添加 `Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>`

**2.5 暂存、提交、推送**
```bash
git add -A
git commit -m "<提交信息>"
git pull --rebase && git push
```

推送到**当前分支对应的远程分支**（不切换分支）。

---

## 子命令 B：pull — 批量拉取

从远程拉取当前分支的最新代码到本地。

### 执行流程

对每个仓库：

**1. 检查是否有未提交的更改**
```bash
git -C <仓库> status --porcelain
```

**2. 根据是否有本地更改选择策略**

| 情况 | 策略 |
|------|------|
| 无本地更改 | `git pull` |
| 有本地更改（已暂存或未暂存） | `git stash` → `git pull` → `git stash pop` |

**3. 拉取**
```bash
cd <仓库>
current_branch=$(git branch --show-current)

# 无本地更改
git pull origin "$current_branch"

# 有本地更改
git stash push -m "auto-stash before pull"
git pull origin "$current_branch"
git stash pop
```

**4. 冲突处理**

如果 `git pull` 产生冲突：
- 尝试自动解决（见下方冲突解决策略）
- 无法自动解决 → 记录冲突仓库，继续处理其他仓库，最后汇总报告

如果 `git stash pop` 产生冲突：
- 尝试自动解决
- 无法自动解决 → 提示用户手动解决，stash 保留在 stash list 中

---

## 子命令 C：merge — 合并指定分支

将指定分支合并到当前分支。常用场景：把 main 的最新代码合并到功能分支。

### 用法

```
/git merge main              # 把 main 合并到当前分支
/git merge origin/main       # 把远程 main 合并到当前分支
/git merge feature/xxx       # 把 feature/xxx 合并到当前分支
```

### 执行流程

对每个仓库：

**1. 预检查**
```bash
cd <仓库>
current_branch=$(git branch --show-current)
target_branch="<用户指定的分支>"
```

- 检查是否有未提交的更改 → 如有，**停止并提示先提交**
- 检查目标分支是否存在（本地或远程）

**2. 拉取目标分支最新代码**
```bash
# 如果目标分支包含 origin/ 前缀，直接 fetch
# 否则先 fetch 远程同名分支
git fetch origin "$target_branch" 2>/dev/null || true
```

**3. 合并**
```bash
# 优先使用远程版本，确保是最新的
if git rev-parse "origin/$target_branch" >/dev/null 2>&1; then
    git merge "origin/$target_branch" --no-ff -m "merge: $target_branch into $current_branch"
else
    git merge "$target_branch" --no-ff -m "merge: $target_branch into $current_branch"
fi
```

**4. 冲突处理**

合并产生冲突时 → 使用下方冲突解决策略。

---

## 冲突自动解决策略

当 pull 或 merge 产生冲突时，按以下优先级处理：

### 第一步：识别冲突类型

```bash
git diff --name-only --diff-filter=U
```

### 第二步：按文件类型自动解决

| 文件类型 | 策略 | 说明 |
|---------|------|------|
| `go.sum` | `git checkout --theirs <file>` | 依赖锁文件，用远程版本后重新 go mod tidy |
| `package-lock.json` | `git checkout --theirs <file>` | 用远程版本后重新 npm install |
| `pnpm-lock.yaml` | `git checkout --theirs <file>` | 用远程版本后重新 pnpm install |
| `yarn.lock` | `git checkout --theirs <file>` | 用远程版本后重新 yarn install |
| `*.pb.go` | `git checkout --theirs <file>` | 自动生成文件，用远程版本 |
| `*_gen.go` | `git checkout --theirs <file>` | 自动生成文件，用远程版本 |

解决后执行：
```bash
git add <file>
# 如果是 go.sum → go mod tidy && git add go.sum
# 如果是 package-lock.json → npm install && git add package-lock.json
# 如果是 pnpm-lock.yaml → pnpm install && git add pnpm-lock.yaml
```

### 第三步：源代码冲突

对于 `.go`、`.ts`、`.tsx`、`.js`、`.vue` 等源代码文件：

1. **读取冲突文件内容**，分析冲突标记 `<<<<<<<` / `=======` / `>>>>>>>`
2. **尝试智能合并**：
   - 如果冲突只涉及 import 语句 → 合并两边的 import，去重排序
   - 如果冲突只涉及注释变更 → 保留远程版本
   - 如果双方修改了不同的函数/方法 → 保留两边的修改
3. **无法自动判断时 → 停止，展示冲突内容，询问用户**：
   ```
   ⚠ <仓库>/<文件> 有源代码冲突，无法自动解决：

   <<<<<<< HEAD (当前分支)
   [本地代码]
   =======
   [远程代码]
   >>>>>>> origin/main

   选择：
   1. 保留当前分支版本 (ours)
   2. 保留目标分支版本 (theirs)
   3. 手动解决（跳过该仓库）
   ```

### 第四步：解决完成

所有冲突解决后：
```bash
# 检查是否还有未解决的冲突
remaining=$(git diff --name-only --diff-filter=U)
if [ -z "$remaining" ]; then
    git commit --no-edit  # 使用默认合并提交信息
fi
```

---

## 输出汇总

所有仓库处理完后输出汇总表：

### push 模式
```
📊 Git 批量推送完成

  仓库              | 分支              | 状态
  golang-opt        | feature/xxx       | ✓ 已推送 (3 files, +120 -45)
  front-h5          | feature/xxx       | ✓ 已推送 (1 file, +10 -2)
  front-admin       | main              | ⏭ 跳过（无变更）
  hyue              | feature/xxx       | ⛔ 阻止（发现二进制文件）
```

### pull 模式
```
📊 Git 批量拉取完成

  仓库              | 分支              | 状态
  golang-opt        | feature/xxx       | ✓ 已拉取 (fast-forward)
  front-h5          | feature/xxx       | ✓ 已拉取 (stash + pull + pop)
  front-admin       | main              | ✓ 已是最新
  hyue              | feature/xxx       | ⚠ 冲突已自动解决 (go.sum)
```

### merge 模式
```
📊 Git 批量合并完成（main → 当前分支）

  仓库              | 当前分支          | ← 合并       | 状态
  golang-opt        | feature/xxx       | ← main       | ✓ 已合并
  front-h5          | feature/xxx       | ← main       | ✓ 已合并
  front-admin       | main              | ← main       | ⏭ 跳过（同一分支）
  hyue              | feature/xxx       | ← master     | ⚠ 冲突待解决
```

---

## 注意事项

- **二进制文件**：必须在 `bin/` 目录，发现错误位置时停止并警告
- **不强制推送**：永远不用 `--force`
- **不切换分支**：所有操作在当前分支上执行
- **冲突安全**：无法自动解决时停止并询问，不会丢失代码
- **每个仓库独立**：一个仓库失败不影响其他仓库
- **merge 前必须干净**：有未提交更改时不执行 merge，提示先提交
- **pull 自动 stash**：有本地更改时自动 stash/pop，避免中断工作流

## 示例

```
/git                          # 批量提交推送当前目录所有仓库
/git push                     # 同上
/git ~/projects               # 批量提交推送指定目录
/git pull                     # 批量拉取所有仓库
/git merge main               # 把 main 合并到所有仓库的当前分支
/git merge origin/develop     # 把远程 develop 合并到当前分支
```
