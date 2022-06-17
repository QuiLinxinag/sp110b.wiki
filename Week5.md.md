## 詳細介紹及資料來源
# [c6](https://github.com/ccc-c/c6/wiki)

c4 編譯完成後，會產生一種《機器碼》放在記憶體內。

## 以下是 c6 編譯器的用法，<自我編譯>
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