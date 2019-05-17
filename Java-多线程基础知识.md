- ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) `#f03c15`
- ![#c5f015](https://placehold.it/15/c5f015/000000?text=+) `#c5f015`
- ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) `#1589F0`
# 1.Java内存模型
&nbsp;&nbsp;&nbsp;&nbsp;Java内存模型的主要目标是定义程序中的各个变量的访问规则，即在虚拟机中将变量存储到内存和存内存中取出变量这样的底层细节。Java内存模型规定了所有的变量（包括实例字段、静态字段和构成数组对象的元素，但是不包括局部变量和方法参数，因为后者是线程私有的，不会被共享）都存储在主内存（Main Memory：对应的是Java堆中对象的示例数据部分,更低层次来说就是硬盘上），每条线程还有自己的工作内存（Working Memory：对应的是虚拟机栈中的部分内容，可能是寄存器或者高速缓存中）,**线程的工作内存中保存了被该线程使用到的变量的主内存副本拷贝，不能直接读写主内存中的变量。**  

&nbsp;&nbsp;&nbsp;&nbsp;主内存和工作内存之间具体的交互协议，Java内存模型中定义了以下八种操作来完成：  
+ Lock/Unlock:作用于主内存的变量，它把一个变量标识为一条线程独占的状态/把一个处于锁定状态的变量释放出来。   
![#f03c15](https://placehold.it/15/f03c15/000000?text=+) 主变量的内存和线程没有直接关系，怎么联系上？  
+ Read/Load:将主内存的变量传输并放入到线程的工作内存的变量副本中。  
+ Use/Assign:使用工作内存的变量。  
+ Store/Write:将工作内存中得到的变量值传入并写入主内存的变量中。

# 2.volatile型变量的特殊规则
&nbsp;&nbsp;&nbsp;&nbsp;关键字volatile可以说是Java虚拟机提供的最轻量级的同步机制。当一个变量被定义成volatile类型的时候，任何一个线程修改了这个变量的值，其它的变量是可以立即得知的，也就是说volatile变量在各个线程的工作内存中不存在一致性问题（每次使用前都要刷新），但是Java里面的运算并非原子操作，导致volatile变量的运算在并发下一样是不安全的。



# 5.Java线程状态

+ 新建（NEW）状态：线程对象被创建后，就进入了新建状态。
> Thread thread = new Thread()。

+ 可运行（RUNNABLE）状态：线程对象创建后，其它线程（比如 main 线程）调用了该对象的 start() 方法，才表示线程开始执行。当线程执行时，处于 RUNNBALE 状态，表示线程所需的一切资源都已经准备好了。该状态的线程位于可运行线程池中，等待被线程调度选中，获取 cpu 的使用权。
> thread.start()

+ 阻塞（BLOCKED）状态：如果线程在执行过程终于到了 synchronized 同步块，就会进入 BLOCKED 阻塞状态，这时线程就会暂停执行，直到获得请求的锁。

+ 等待（WAITING）状态：当线程等待另一个线程通知调度器一个条件时，它自己进入等待状态。在调用Object.wait方法或Thread.join方法，或者是等待java.util.concurrent库中的Lock或Condition时，就会出现这种情况；

+ 计时等待（TIMED_WAITING）状态：Object.wait、Thread.join、Lock.tryLock和Condition.await 等方法有超时参数，还有 **Thread.sleep** 方法、LockSupport.parkNanos 方法和 LockSupport.parkUntil 方法，这些方法会导致线程进入计时等待状态，如果超时或者出现通知，都会切换会可运行状态；

+ 终止（TERMINATED）状态：当线程执行完毕，则进入该状态，表示结束。

![avatar](https://img-blog.csdn.net/20130513144515474)  
![avatar](https://upload-images.jianshu.io/upload_images/7896890-7b69db5925631d29.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)    

线程共包括以下5种状态。
1. 新建状态(New)         : 线程对象被创建后，就进入了新建状态。例如，Thread thread = new Thread()。
2. 就绪状态(Runnable): 也被称为“可执行状态”。线程对象被创建后，其它线程调用了该对象的start()方法，从而来启动该线程。例如，thread.start()。处于就绪状态的线程，随时可能被CPU调度执行。
3. 运行状态(Running) : 线程获取CPU权限进行执行。需要注意的是，线程只能从就绪状态进入到运行状态。
4. 阻塞状态(Blocked)  : 阻塞状态是线程因为某种原因放弃CPU使用权，暂时停止运行。直到线程进入就绪状态，才有机会转到运行状态。阻塞的情况分三种：
    (01) 等待阻塞 -- 通过调用线程的wait()方法，让线程等待某工作的完成。
    (02) 同步阻塞 -- 线程在获取synchronized同步锁失败(因为锁被其它线程所占用)，它会进入同步阻塞状态。
    (03) 其他阻塞 -- 通过调用线程的sleep()或join()或发出了I/O请求时，线程会进入到阻塞状态。当sleep()状态超时、join()等待线程终止或者超时、或者I/O处理完毕时，线程重新转入就绪状态。
5. 死亡状态(Dead)    : 线程执行完了或者因异常退出了run()方法，该线程结束生命周期。






