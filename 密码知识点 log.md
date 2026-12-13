lf5{ag024c483549d7fd@@1} 一张纸条上凌乱的写着2 1 6 5 3 4

分组移位，6 个一组，按照顺序移回来

随波逐流破解古典密码

john

- john --format=Raw-MD5 --wordlist=rockyou.txt hash.txt
  指定密码算法，指定字典
- john --wordlist=rockyou.txt --rules hash.txt
  对原始字典中的单词进行变换，生成新的候选密码
- **不同文件类型的哈希提取**
  - zip2john secret.zip > zip.hash
    john --wordlist=rockyou.txt zip.hash
    john --show zip.hash
  - rar2john secret.rar > rar.hash
    john --wordlist=rockyou.txt rar.hash
    john --show rar.hash
  - pdf2john secret.pdf > pdf.hash
    john --wordlist=rockyou.txt pdf.hash
    john --show pdf.hash
  - ssh2john id_rsa > ssh.hash
    john --wordlist=rockyou.txt ssh.hash
    john --show ssh.hash

- 会话使用方法

  创建任务

  john --session=zip_task --wordlist=rockyou.txt zip.hash

  查看任务状态

  john --status=zip_task

  中断任务

  在运行终端按 Ctrl+C

  恢复任务

  john --restore=zip_task

factordb 分解 RSA 的 n

```
python3 <<'PY'
heredoc> from factordb.factordb import FactorDB
n=1058756604181685917958185571746711428601045466594619627088399455470892502310139608978164573773765910533535849969889860275644658086339362201840191861497991951344100284004205747279828567835277683
f = FactorDB(n)
f.connect()
print(f.get_factor_list())
```

RSA 反求 flag

```
python3 <<'PY'

RSA 已知参数

p = 1028958990524737053684710601579541358951121941830424465787421500402979454162767998695657016657089
q = 1028958990524737053813817202885487470905621649371448210192286417686411343429032183061026344650547
e = 65537
c = 643011921358774538378881505518732362708757638007688649119354348647468190640688857686213431516881297805187671774564672497176686191162897918672339254715366498963369868410476737543157157149810569

1. 计算 RSA 模数

n = p * q

2. 计算欧拉函数

phi = (p - 1) * (q - 1)

3. 求私钥指数

d = pow(e, -1, phi)

4. RSA 解密

m = pow(c, d, n)

print("n =", n)
print("phi =", phi)
print("d =", d)
print("m =", m)

5. 将整数转换为字节

plaintext = m.to_bytes((m.bit_length() + 7) // 8, "big")
print("plaintext =", plaintext)

PY
```

