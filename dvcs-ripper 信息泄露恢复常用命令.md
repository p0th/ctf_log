# **dvcs-ripper 信息泄露恢复常用命令**

[返回主文件](/Users/mac/Desktop/27 长城杯/web 知识点 log.md)

在 CTF Web 题目中，dvcs-ripper 主要用于恢复 Web 服务器意外暴露的版本控制系统目录。日常使用时不需要记住所有参数，掌握不同版本控制系统的恢复命令和常见参数组合即可。

以下以授权 CTF 靶场为例。

## **1. 五种版本控制系统的基础恢复命令**

| 类型      | 泄露目录 | 恢复命令               |
| --------- | -------- | ---------------------- |
| Git       | `.git/`  | `rip-git.pl -v -u URL` |
| SVN       | `.svn/`  | `rip-svn.pl -v -u URL` |
| Mercurial | `.hg/`   | `rip-hg.pl -v -u URL`  |
| Bazaar    | `.bzr/`  | `rip-bzr.pl -v -u URL` |
| CVS       | `CVS/`   | `rip-cvs.pl -v -u URL` |

### **Git 恢复**

```
mkdir git_result && cd git_result

rip-git.pl -v -u http://target.com/.git/
```

### **SVN 恢复**

```
mkdir svn_result && cd svn_result

rip-svn.pl -v -u http://target.com/.svn/
```

### **Mercurial 恢复**

```
mkdir hg_result && cd hg_result

rip-hg.pl -v -u http://target.com/.hg/
```

### **Bazaar 恢复**

```
mkdir bzr_result && cd bzr_result

rip-bzr.pl -v -u http://target.com/.bzr/
```

### **CVS 信息收集**

```
mkdir cvs_result && cd cvs_result

rip-cvs.pl -v -u http://target.com/CVS/
```

注意：CVS 主要收集仓库信息，不支持像 Git 一样完整恢复仓库。

## **2. 常用参数组合**

| 使用场景          | 参数组合       | 作用                               |
| ----------------- | -------------- | ---------------------------------- |
| 基础恢复          | `-v -u URL`    | 下载并显示详细过程                 |
| HTTPS 证书异常    | `-s -v -u URL` | 忽略 SSL 证书验证                  |
| 使用 HTTP 代理    | `-p PROXY`     | 通过代理请求（仅支持该参数的脚本） |
| 自定义 User-Agent | `-a "UA"`      | 修改请求头                         |
| 指定分支          | `-b BRANCH`    | 指定分支参数                       |
| 指定输出目录      | `-o DIR`       | Git 脚本指定输出位置               |
| 自动创建目录      | `-m -o DIR`    | Git 按 URL 创建独立目录            |
| 多进程下载        | `-t 10`        | Git 并行任务                       |
| Redis 缓存        | `-e HOST:PORT` | Git 使用 Redis                     |
| 保留已有文件      | `-n`           | Git 不覆盖已存在文件               |

## **3. 实战常见命令示例**

### **示例一：HTTPS 站点的 Git 泄露**

```
rip-git.pl \
  -s \
  -v \
  -u https://target.com/.git/
```

适合 HTTPS 证书存在异常的情况。

### **示例二：通过代理恢复 Git**

你的 Kali Docker 使用 Mac 宿主机的 7897 端口时，可以使用：

```
rip-git.pl \
  -p http://host.docker.internal:7897 \
  -v \
  -u http://target.com/.git/
```

注意：Git 脚本支持 `-p`，其他脚本是否支持需要分别检查。

### **示例三：指定输出目录**

```
rip-git.pl \
  -m \
  -o ~/ctf/results \
  -v \
  -u http://target.com/.git/
```

### **示例四：自定义 User-Agent**

```
rip-git.pl \
  -a "Mozilla/5.0" \
  -v \
  -u http://target.com/.git/
```

### **示例五：指定分支**

```
rip-git.pl \
  -b main \
  -v \
  -u http://target.com/.git/
```

## **4. 恢复完成后的检查命令**

这部分很重要。恢复仓库只是第一步，真正需要关注的是源码和历史提交中的敏感信息。

对于 Git：

```
# 查看当前文件
ls -la

# 查看提交历史
git log --oneline --all

# 查看所有分支
git branch -a

# 检查仓库对象完整性
git fsck --full

# 查看某次提交
git show <commit_id>

# 查看历史中删除的文件
git log --all --diff-filter=D --summary

# 搜索敏感信息
grep -RniE 'flag|password|secret|token|api_key' . \
  --exclude-dir=.git
```

对于 SVN：

```
svn status
svn info
```

对于 HG：

```
hg log
hg manifest
```

对于 BZR：

```
bzr log
bzr status
```

## **5. 一张表记住 CTF 中的常见恢复流程**

1. **发现版本控制目录泄露**

   例如 `.git/`、`.svn/`、`.hg/`、`.bzr/`、`CVS/`。

2. **确定版本控制系统类型**

   根据目录名称选择对应的 `rip-*.pl`。

3. **执行恢复**

   使用 `-v -u URL`，必要时添加 SSL 或代理参数。

4. **检查恢复结果**

   查看文件、目录结构和仓库完整性。

5. **检查历史记录**

   重点寻找删除的配置文件、旧版本源码和敏感凭据。

## **6. 最值得保存的命令速查表**

| 工具 | 基础命令                               |
| ---- | -------------------------------------- |
| Git  | `rip-git.pl -v -u http://target/.git/` |
| SVN  | `rip-svn.pl -v -u http://target/.svn/` |
| HG   | `rip-hg.pl -v -u http://target/.hg/`   |
| BZR  | `rip-bzr.pl -v -u http://target/.bzr/` |
| CVS  | `rip-cvs.pl -v -u http://target/CVS/`  |

**最后提醒：** 如果你只是做 CTF Web 方向的日常训练，建议优先熟练掌握 Git 泄露恢复，尤其是 `.git` 对象恢复、历史提交审计和删除文件恢复。这几个环节在解题中往往比记忆大量参数更有价值。