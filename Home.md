Welcome to the openbsd-src wiki!

下面把你的计划梳理成一个可持续的 Git 工作流，并回答“下一个 Release 来了怎么办”。

## 一、你的方案本质

```
src.tar.gz + sys.tar.gz  ──►  解压  ──►  提交到自己的 Git（release 基线）
                                              │
                                              ▼
                                        应用 -stable 补丁
                                              │
                                              ▼
                                        提交（stable 状态）
                                              │
                                              ▼
                                        你的 i915 修改
                                              │
                                              ▼
                                        提交（你的维护分支）
```

这其实就是把 OpenBSD 官方用 CVS 做的事，用 Git 重做了一遍。完全可行。

## 二、推荐的分支结构

不要把所有东西堆在一条线上。建议用**分支 + 标签**区分不同层次：

```
main / master        ── release 基线（原始 tarball，未打补丁）
  │
  ├── stable-7.9     ── release + 官方 -stable 补丁
  │     │
  │     └── custom-7.9  ── stable-7.9 + 你的 i915 修改
  │
  └── stable-7.10    ── 下一个 release 的 -stable
        │
        └── custom-7.10  ── 你的修改移植到新 stable
```

标签示例：
```
v7.9-release          # 原始 tarball 提交点
v7.9-stable           # 应用完所有 -stable 补丁
v7.9-custom           # 你的 i915 修改提交点
```

这样任何时候都能清楚知道某个提交处于哪个层次。

## 三、具体操作步骤

### 1. 建立 release 基线

```bash
cd /usr
mkdir openbsd-src && cd openbsd-src
git init
# 解压 tarball 内容到此目录
tar xzf /path/to/src.tar.gz
tar xzf /path/to/sys.tar.gz
git add -A
git commit -m "OpenBSD 7.9 release (from src.tar.gz + sys.tar.gz)"
git tag v7.9-release
git branch stable-7.9
```

### 2. 应用 -stable 补丁

```bash
git checkout stable-7.9
# 按编号顺序应用补丁
for p in /path/to/patches/7.9/common/*.patch; do
    patch -p0 < "$p"
done
# 如果有架构相关补丁，也应用
git add -A
git commit -m "Apply 7.9 -stable patches"
git tag v7.9-stable
```

### 3. 建立你的自定义分支

```bash
git checkout -b custom-7.9
patch -p0 < /tmp/i915-fix.patch
git add -A
git commit -m "i915 display fix for my hardware"
git tag v7.9-custom
```

### 4. 推送到你自己的远程 Git

```bash
git remote add origin <你的仓库地址>
git push -u origin main
git push origin stable-7.9 custom-7.9
git push --tags
```

## 四、下一个 Release 来了怎么办？

这是关键问题。OpenBSD 每 6 个月发布一个新版本（例如 7.9 → 7.10 → 8.0）。你的处理流程：

### 步骤 1：为新闻版本建立基线

```bash
git checkout main
# 解压新版本的 src.tar.gz + sys.tar.gz，覆盖工作区
tar xzf /path/to/7.10/src.tar.gz
tar xzf /path/to/7.10/sys.tar.gz
git add -A
git commit -m "OpenBSD 7.10 release"
git tag v7.10-release
git branch stable-7.10
```

> 注意：新 tarball 会覆盖旧文件，但 Git 会记录差异。你可能需要先清空工作区再解压，避免残留旧文件：
> ```bash
> git rm -rf --cached . && git clean -fdx
> ```

### 步骤 2：应用新版本的 -stable 补丁

```bash
git checkout stable-7.10
for p in /path/to/patches/7.10/common/*.patch; do
    patch -p0 < "$p"
done
git add -A
git commit -m "Apply 7.10 -stable patches"
git tag v7.10-stable
```

### 步骤 3：把你的自定义修改移植到新 stable

这是最关键的一步。你的 i915 修改在 `custom-7.9` 分支上，需要移植到 `stable-7.10` 上。

**方法 A：用 `git format-patch` + `git am`（推荐）**

```bash
# 在旧分支上导出你的修改
git checkout custom-7.9
git format-patch v7.9-stable..custom-7.9 -o /tmp/my-patches/

# 切到新 stable，应用
git checkout -b custom-7.10 stable-7.10
git am /tmp/my-patches/*.patch
```

如果新版本中 i915 代码有变动，`git am` 可能报冲突。这时手动解决冲突，然后：
```bash
git add -A
git am --continue
```

**方法 B：用 `git cherry-pick`**

```bash
git checkout -b custom-7.10 stable-7.10
git cherry-pick v7.9-stable..custom-7.9
```

效果和 `format-patch` 类似，但更直接。

**方法 C：用 `git rebase`**

```bash
git checkout custom-7.9
git rebase --onto stable-7.10 v7.9-stable custom-7.9
```

这会把你的修改“重放”到新 stable 上，但会改写历史。如果你只在本地维护，这没问题。

### 步骤 4：提交并打标签

```bash
git add -A
git commit -m "Port i915 fix to 7.10"   # 如果用 am/cherry-pick 则不需要
git tag v7.10-custom
git push origin stable-7.10 custom-7.10 --tags
```

## 五、关键原则

1. **永远不要在新 release 上直接修改旧分支**  
   每个 release 用独立分支，保持历史清晰。

2. **你的修改要尽量小、独立、可移植**  
   像 i915 补丁这种针对特定硬件的修改，通常不会和新版本冲突太多。但如果修改涉及大量文件，移植成本会很高。

3. **保留原始 tarball 的校验值**  
   在 commit message 或单独文件中记录 `sha256`，确保基线可复现。

4. **不要把 `-current` 混进来**  
   你的方案不碰 `-current`，这是对的。`-current` 变化太快，不适合稳定维护。

5. **考虑只维护一个“自定义补丁文件”而不是分支**  
   如果你的修改很少（比如就一个 i915 补丁），可以只维护一个 `.patch` 文件，每次新 release 时重新应用：
   ```bash
   git checkout stable-7.10
   git am /path/to/my-i915-fix.patch
   ```
   这样连 `custom` 分支都不需要，更简单。

## 六、总结

| 阶段 | 操作 | 分支/标签 |
| :--- | :--- | :--- |
| 新 release | 解压 tarball，提交 | `main`, `vX.Y-release` |
| 应用 -stable | 按序打补丁，提交 | `stable-X.Y`, `vX.Y-stable` |
| 你的修改 | 应用补丁，提交 | `custom-X.Y`, `vX.Y-custom` |
| 下个 release | 重复以上，用 `format-patch`/`cherry-pick` 移植修改 | 新分支 |

