1. ~~transaction with flag, 该标志位如果设置了，sequence如果不满足条件，不再进入缓冲池等待，直接返回~~ （2020.12.31）   
   done: 标志位为，0x40000000，也即 1073741824  （2021.01.07)

2. ~~return transaction flags even the flags is zero~~ (2021.01.20)