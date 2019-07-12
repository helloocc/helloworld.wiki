- 去除文件空白行
``` 
lines = list(filter(None, (line.strip() for line in reader)))
```