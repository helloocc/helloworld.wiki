- 获取工作目录
```py
from os.path import dirname, abspath
FILE_PATH = abspath(__file__)
DIR_PATH = dirname(abspath(__file__))
PAR_DIR = dirname(dirname(abspath(__file__)))
```

- 去除文件空白行
```py
lines = list(filter(None, (line.strip() for line in reader)))
```

- 每隔n个字符切割字符串
```py
lines = [_str[idx:idx+n] for idx,val in enumerate(_str) if idx % n == 0]
```

- 列表生成式
```py
nums = [[0 for y in range(2)] for x in range(5)]
```

- 字典按values值逆序排序
```py
sorted(result.items(), key=lambda item: item[1], reverse=True)
```
- 列表排序，0移到最后
```py
nums = [2, 0, 0, 1, 5]
nums.sort(key=bool, reverse=True)

# nums = [2, 1, 5, 0, 0]
```