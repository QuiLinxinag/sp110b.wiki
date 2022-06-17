# GCC 開發環境

1. Linux : 完全沒問題，最好的做法！
2. Mac : 安裝 Bower 並安裝 gcc !
3. Windows : 安裝 MSYS2 並安裝 gcc !

## 輸出 a.out

```
$ gcc sum.c
```

## 產生組合語言(只做編譯便組合語言，不組譯，也不連結)
```
$ gcc -S main.c -o main.s
$ gcc -S sum.c -o sum.s
```

## 使用 -o 參數

```
$ gcc sum.c -o sum
```

## MSYS2 環境


```
user@DESKTOP-96FRN6B MSYS /d/ccc/book/sp/code/c/30-linux
$ pacman -S glib2
$ pacman -S vim
```
## VScode(額外安裝)
Hexdump 可顯示16進位制