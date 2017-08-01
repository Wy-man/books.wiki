
# cobaltstrike3.6破解  
cobaltstrike3.6解压完成后进入其安装路径。  
提取解压cobaltstrike.jar文件到新建在ROOT下的Cobalt Strike文件夹--打开common文件夹--找到License.class文件。  
右键点击打开终端进入命令行界面：`jad License.class`  **使用jad命令反编译License.class文件，得到License.jad文件**  
**重命名License.jad文件后序为。Java文件**`mv License.jad License.java`  
**Vim打开License.java文件找到日期值为21L修改使用日期为999…L(天)**  
**把修改后数据打包并覆盖原本的License.class文件**
`javac -classpath ../ License.java`  
把生成的License.class文件覆盖cobaltstrike.jar—>common下的License.class原文件  
./cobaltstrike启动客户端程序
现在可以看到有效期已经变为9999.天了。破解完成。