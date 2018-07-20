1、字符串采用sds，他的好处是获取length为n(1)
2、预留空间，不会出现溢出的情况
3、redis list 采用双向链表

https://www.cnblogs.com/dinglang/p/6133501.html

节省内存措施：计数器定时回收对象，共享整数对象、压缩列表存储结构
效率：跳表、数组连续存储提升缓存利用率