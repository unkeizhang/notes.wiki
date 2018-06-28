## fork函数
系统建立IPC通讯（消息队列、信号量和共享内存） 时必须指定一个ID值。通常情况下，该id值通过ftok函数得到。

### fork原型
#### 头文件
    #include <sys/types.h>  
    #include <sys/ipc.h>  

#### 函数原型：
    key_t ftok( const char * fname, int id )
fname就是你指定的文件名（已经存在的文件名），一般使用当前目录，如：

    key_t key;  
    key = ftok(".", 1);

这样就是将fname设为当前目录。  
id是子序号。虽然是int类型，但是只使用8bits(1-255）。  
在一般的UNIX实现中，是将文件的索引节点号取出，前面加上子序号得到key_t的返回值。  
如指定文件的索引节点号为65538，换算成16进制为0x010002，而你指定的ID值为38，换算成16进制为0x26，则最后的key_t返回值为0x26010002。  
查询文件索引节点号的方法是： ls -i  
当删除重建文件后，索引节点号由操作系统根据当时文件系统的使用情况分配，因此与原来不同，所以得到的索引节点号也不同。  
如果要确保key_t值不变，要么确保ftok的文件不被删除，要么不用ftok，指定一个固定的key_t值，比如:  

    #define IPCKEY 0x111  
    char path[256];  
    sprintf( path, "%s/etc/config.ini", (char*)getenv("HOME") );  
    msgid=ftok( path, IPCKEY );  

同一段程序，用于保证两个不同用户下的两组相同程序获得互不干扰的IPC键值。  
由于etc/config.ini（假定）为应用系统的关键配置文件，因此不存在被轻易删除的问题——即使被删，也会很快被发现并重建（此时应用系统也将被重启）。  
ftok()的设计目的也在于此。