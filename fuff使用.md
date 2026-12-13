[返回主文件](/Users/mac/Desktop/27 长城杯/web 知识点 log.md)

弱口令

fuff -w /path/to/wordlist -u url -X requestMethod -H specifyHead"Content-Type".etc -d "requestParameters" -f

扫描 url

ffuf -u url/FUZZ -w /path/to/wordlist -f

-recursion          Scan recursively. Only FUZZ keyword is supported, and URL (-u) has to end in it. (default: false)

对当前目录进行递归扫描

-e                  Comma separated list of extensions. Extends FUZZ keyword.

把扩展名追加到字典中的每个 FUZZ 字典词后面。

ffuf -u http://example.com/FUZZ \
     -w common.txt \
     -e .php,.txt,.html,.bak

**URL 路径 Fuzz**

```
ffuf -u http://target.com/FUZZ -w wordlist.txt
```

**URL 参数 Fuzz**

```
ffuf -u "http://target.com/index.php?id=FUZZ" -w numbers.txt
```

**POST 请求体 Fuzz**

```
ffuf -u http://target.com/login \
     -X POST \
     -d "username=admin&password=FUZZ" \
     -w passwords.txt \
     -H "Content-Type: application/x-www-form-urlencoded"
```

**HTTP 请求头 Fuzz**

```
ffuf -u http://target.com/ \
     -H "User-Agent: FUZZ" \
     -w user-agents.txt
```

**多个 FUZZ 位置**

使用不同关键词

```
ffuf -u "http://target.com/FUZZ?id=W2" \
     -w directories.txt:FUZZ \
     -w numbers.txt:W2
```

