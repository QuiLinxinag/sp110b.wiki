## 資料來源
# [c6](https://github.com/ccc-c/c6/wiki)

## 自我編譯
```
$ gcc c6.c -o c6

$ ./c6 test/hello.c
hello, world
exit(0) cycle = 9

$ ./c6 c6.c test/hello.c
hello, world
exit(0) cycle = 9    
exit(0) cycle = 28793
```