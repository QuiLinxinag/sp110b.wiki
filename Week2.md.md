[教授PPT](https://www.slideshare.net/ccckmit/2-73472886)
## CPU0架構
* CPU0=ALU + 暫存器 + 控制單元
## CPU0架構圖
![image](https://user-images.githubusercontent.com/79678137/174214405-f26e05e6-564c-4f8b-9f55-014948cf8946.png)
## CPU0的暫存器
* R0
> 唯獨暫存器。R0的值永遠都是常數零。
* R1-R15
> 15個可存取暫存器

> R12:狀態暫存器(Status Word,SW)
> R13:推疊暫存器(Stack pointer register,SP)
> R14:連結暫存器(Link Register,LR)
> R15:程式暫存器(Program Count,PC)

## 電腦基本結構
* CPU
* Memory
* Bus
* Input
* Output
## 馮紐曼電腦的結構
![image](https://user-images.githubusercontent.com/79678137/174215780-bc452e91-7e08-4938-a0b0-e83480bee46e.png)
## CPU0的四大類指令
![image](https://user-images.githubusercontent.com/79678137/174215918-932c5280-65f8-4107-a615-581c9f50b859.png)
![image](https://user-images.githubusercontent.com/79678137/174215933-41327bb7-45a3-4f7c-9fb1-b1975f0fdb89.png)
![image](https://user-images.githubusercontent.com/79678137/174215960-6df06d4d-8662-42b4-ac6b-c8b3eab008d7.png)
![image](https://user-images.githubusercontent.com/79678137/174216043-1c8d27f5-49ce-4ea6-a55d-e7307a6e43e7.png)
## 定址模式
### cpu0的定址模式:
1. 立即定址(LDI)
2. 相對定址(LD、ST、LDB、STB)
3. 索引定址(LDR、STR、LBR、SBR)
## 組譯器
### 通常需要兩階段:
1. 決定變數的位置 
2. 相對位置
