# 1、什么是 Java 中的线程同步？

是什么：是一种机制，在多线程环境下，确保同一时刻，只有一个线程可以执行共享资源的临界区代码。 

为什么：因为在多线程环境下，多个线程同时对共享资源进行访问或写入的操作，可能会导致数据不一致、静态条件、死锁等问题的产生。 

怎么做：通过加锁的方式，来实现临界区的代码在同一时刻只能被一个线程执行。

具体实现：

1. `synchronized` 关键字，通过在方法或者代码块上添加 `synchronized` 关键字，实现同步机制
2. 通过 `ReenTrantLock` 类的 `lock()` 和 `unlock()` 方法实现
3. 通过原子类实现，Java 中的 Atomic 类提供了一系列的原子类，例如：`AtomicInteger`、`AtomicLong`、`AtomicReference` 等，通过这些原子类，可以实现在不使用 java 代码加锁的形式实现同步机制，原理是这些原子类通过硬件级别的原子操作来实现操作的原子性。

共享资源：在多线程或者分布式系统中，多个线程、进程、组件都可以执行访问或者写入的操作的资源，常见的共享资源是数据或者对象，比如：实例变量、静态变量、集合等。 

静态条件：当多个线程竞争同一个资源的时候，线程的输出或者行为，取决于线程被 CPU 调度的时机，而不是程序本身的逻辑。 

临界区：是一段代码，这段代码里写的是，在多线程环境下，对共享资源进行访问或写入的代码逻辑。

`synchronized` 实现同步机制：

1. `synchronized` 加在实例方法上，锁住的对象是调用方法的实例对象
2. `synchronized` 加在静态方法上，锁住的是类对象
3. `synchronized` 加在代码块上，可以指定一个特定的对象作为锁，此方法更加灵活
```
public class Counter {
    private int count = 0;

    // 同步实例方法
    public synchronized void increment() {
        count++;
    }

    // 同步静态方法
    public static synchronized void staticIncrement() {
        // 静态方法的锁是类的 Class 对象
    }
}


public class Counter {
// 创建锁对象
    private final Object lock = new Object();
    private int count = 0;

    public void increment() {
    // 加在代码块上，指定特定对象为锁
        synchronized (lock) {
            count++;
        }
    }
}
```


`ReenTrantLock` 实现同步机制： `ReenTrantLock` 是 java 的 JUC 包下的一个类，提供了 `lock()` 方法加锁和 `unlock` 方法解锁，相比于 `synchronized` 来说更加的灵活，因为它允许手动添加或者释放锁，而 `synchronized` 不允许手动释放，并且它支持公平锁、非公平锁、条件变量等功能。
```
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantLock;

public class Counter {
    private final Lock lock = new ReentrantLock();
    private int count = 0;

    public void increment() {
        lock.lock();  // 获取锁
        try {
            count++;
        } finally {
            lock.unlock();  // 释放锁
        }
    }
}
```

# 2、Java 中的线程安全是什么意思？

线程安全就是多个线程同时访问同一段代码或数据时，不管运行环境怎么调度这些线程，程序都能表现出正确的行为，不会出现数据不一致或者逻辑错乱的情况。

举个例子，假设有个计数器 `count = 0`，两个线程同时执行 `count++`，各执行 100 次。线程安全的情况下，最终结果一定是 200；线程不安全的话，可能是 150、180 这种乱七八糟的数字，因为 `count++` 本身不是原子操作，包含读取、加 1、写回三步，两个线程可能同时读到旧值，然后各自加 1 写回，结果就少了。

线程安全的计数器执行流程：线程 A 和线程 B 通过加锁机制串行访问 count 变量，每次只有一个线程能执行 `count++` 操作。 线程不安全的计数器问题：线程 A 读取 `count=5`，线程 B 同时读取 `count=5`，线程 A 写回 `count=6`，线程 B 也写回 `count=6`，实际上执行了两次自增，但结果只加了 1。

实现线程安全一般有四种思路： 
1）互斥同步：用 `synchronized` 或 `ReentrantLock` 给临界区加锁，同一时刻只让一个线程进入，简单粗暴但有性能开销 

2）线程隔离：用 `ThreadLocal` 让每个线程持有自己的变量副本，压根就不共享，自然不会冲突。数据库连接池常用这招，每个线程从池里拿连接时绑定到自己的 `ThreadLocal` 上 

3）不可变对象：用 `final` 修饰字段，或者像 String 那样设计成不可变，数据只能读不能改，随便多少线程来读都没问题 

4）原子操作：用 `AtomicInteger`、`AtomicLong` 这类原子类，底层靠 CAS 指令实现无锁的原子更新，比加锁轻量，适合简单的计数场景

## 扩展知识

### 线程不安全的根源

要理解线程安全，得先搞清问题出在哪。Java 内存模型规定，每个线程有自己的工作内存，变量的读写先在工作内存里操作，然后再同步到主内存。这就带来三个问题：

- **可见性问题**：线程 A 改了共享变量，线程 B 可能看不到。因为 A 改完可能还在自己的工作内存里没刷到主内存，或者 B 读的是自己工作内存里的旧缓存
- **原子性问题**：一个操作被拆成多步执行，中间可能被其他线程插一脚。比如 `i++` 实际上是 load、add、store 三条指令，任何一步之间都可能被打断
- **有序性问题**：编译器和 CPU 为了优化性能会对指令重排序，单线程下没问题，多线程下可能看到不符合预期的执行顺序

## 面试官追问

提问：`volatile` 和 `synchronized` 有什么区别？什么时候用 `volatile` 就够了？ 
回答：`volatile` 只管可见性和禁止重排序，`synchronized` 还管原子性。如果只是一个线程写、其他线程读的场景，用 `volatile` 就够了，比如一个 boolean 类型的停止标志。如果多个线程都要写，或者操作本身不是原子的，就必须用 `synchronized`。`volatile` 开销比 `synchronized` 小很多，不涉及锁的获取和释放。

# 3、什么是协程？Java 支持协程吗？

协程是用户态的轻量级线程，不由操作系统内核调度，而是由程序自己在用户空间里管理。创建和切换成本极低，内存占用只有几 KB，不像线程那样动辄 1MB。

Java 从 21 开始正式支持协程，叫做虚拟线程，是 Project Loom 的成果。19 和 20 是预览版，21 才转正。 虚拟线程的用法很简单：

## 扩展知识

### 虚拟线程的实现原理

要搞懂虚拟线程，得先理清三个角色： 
虚拟线程是 Java 堆里的普通对象，可以创建几百万个。
平台线程是传统的 Java 线程，1:1 绑定操作系统内核线程，数量有限。
载体线程是动态角色，当平台线程正在执行某个虚拟线程时，这个平台线程就叫载体线程。

调度器是一个 ForkJoinPool，默认线程数等于 CPU 核心数，负责把虚拟线程分配给空闲的载体线程执行。

核心机制是挂载和卸载： 
1）虚拟线程需要执行时，调度器把它挂载到一个空闲的载体线程上，载体线程开始跑虚拟线程里的代码 
2）虚拟线程遇到阻塞操作时，JVM 把它的状态存回堆内存，从载体线程上卸载下来，载体线程空出来去执行别的虚拟线程 
3）阻塞结束后，调度器找一个空闲的载体线程把这个虚拟线程重新挂载上去继续跑，不一定是原来那个载体

传统线程遇到 IO 阻塞会死等，整个线程被占用。虚拟线程遇到阻塞就让出载体，载体可以同时服务很多虚拟线程，这就是能扛百万并发的原因。

### 协程的三大核心特性

- **轻量级**：内存占用只有几 KB 到几十 KB，栈是动态增长的，用多少分配多少。线程的栈创建时就固定分配 1MB，即使用不上也占着。单机跑百万协程没问题，线程几千个就到极限了。
- **用户态调度**：线程由操作系统内核调度，是抢占式的，随时可能被打断。协程由 JVM 调度，是协作式的，只在 yield、await 或阻塞 IO 这些显式让出点才会切换，能减少上下文切换开销。
- **高并发**：传统的线程池 + 阻塞 IO 模型，几千并发线程资源就耗尽了。协程用户态调度开销极低，轻松扛住十万到百万级并发。

### 虚拟线程的适用场景和坑点

适合的场景是 IO 密集型任务，比如 HTTP 请求、数据库查询、RPC 调用。这类任务大部分时间在等响应，用虚拟线程可以在等待时让出载体去服务其他请求。

不适合 CPU 密集型任务，比如大量计算、加解密、压缩。这类任务没有阻塞点让虚拟线程卸载，载体线程被一直占用，和普通线程没区别。

# 4、线程的生命周期在 Java 中是如何定义的？

Java 线程的生命周期定义在 `Thread.State` 枚举里，一共 6 种状态： 
1）`NEW`：线程对象刚 new 出来，还没调用 start 方法 
2）`RUNNABLE`：调用 start 后进入这个状态，注意这里包含了操作系统层面的就绪和运行两个状态，只要没被阻塞就算 `RUNNABLE` 
3）`BLOCKED`：线程想拿 `synchronized` 锁但是没拿到，被挡在同步块外面等着 
4）`WAITING`：调用了 `Object.wait`、`Thread.join` 或 `LockSupport.park`，进入无限期等待，必须被别的线程显式唤醒 
5）`TIMED_WAITING`：和 `WAITING` 类似，但是带超时时间，比如 `Thread.sleep`、`Object.wait(timeout)`、`Thread.join(timeout)` 
6）`TERMINATED`：run 方法执行完毕或者抛了未捕获异常，线程结束

状态转换流程：`NEW` 状态调用 start 方法进入 `RUNNABLE`。`RUNNABLE` 状态如果抢 `synchronized` 锁失败进入 `BLOCKED`，拿到锁回到 `RUNNABLE`。`RUNNABLE` 状态调用 `wait/join/park` 进入 `WAITING`，被 `notify/unpark` 唤醒回到 `RUNNABLE`。`RUNNABLE` 状态调用 `sleep/wait(timeout)/join(timeout)` 进入 `TIMED_WAITING`，超时或被唤醒回到 `RUNNABLE`。`RUNNABLE` 状态 run 方法结束或异常进入 `TERMINATED`。

## 扩展知识

### BLOCKED 和 WAITING 的区别

这俩状态容易混淆，核心区别在于触发原因不同。 `BLOCKED` 专指抢 `synchronized` 锁失败，线程想进同步块但锁被别人占着，只能在门口排队。这个状态是被动的，线程自己没法控制，只能等持有锁的线程释放。 `WAITING` 是线程主动放弃 CPU 进入等待，必须等别的线程来唤醒。`Object.wait` 需要 `notify/notifyAll` 唤醒，`Thread.join` 需要目标线程执行完，`LockSupport.park` 需要 `unpark`。

### Java 线程状态和操作系统线程状态的对应关系

操作系统把线程分成 5 种状态：新建、就绪、运行、阻塞、终止。Java 的 `RUNNABLE` 其实包含了操作系统的就绪和运行两个状态，因为 JVM 没法精确感知线程到底是在 CPU 上跑着还是在就绪队列里排队。

|Java 状态|操作系统状态|
|---|---|
|NEW|新建|
|RUNNABLE|就绪 + 运行|
|BLOCKED|阻塞|
|WAITING|阻塞|
|TIMED_WAITING|阻塞|
|TERMINATED|终止|

### 状态转换的常见坑点

`sleep` 不释放锁：`Thread.sleep` 让线程进入 `TIMED_WAITING`，但如果线程持有 `synchronized` 锁，sleep 期间锁不会释放，其他线程还是拿不到锁。想让出锁要用 wait。 

`wait` 必须在同步块里调用：`Object.wait/notify/notifyAll` 必须在 `synchronized` 块里调用，否则抛 `IllegalMonitorStateException`。因为 wait 要释放锁，没持有锁就没法释放。

`notify` 不保证唤醒哪个线程：如果有多个线程在 wait，notify 只随机唤醒一个，不是先等先唤醒。想唤醒全部要用 `notifyAll`，但唤醒后还要竞争锁，只有一个能拿到。 

`interrupt` 不一定能打断线程：调用 `interrupt` 只是设置中断标志位，如果线程在 `WAITING` 或 `TIMED_WAITING` 状态会抛 `InterruptedException` 并清除标志位，但如果线程在 `RUNNABLE` 状态跑着计算，不会自动停下来，需要代码主动检查 `Thread.interrupted`。

## 面试官追问

提问：`RUNNABLE` 状态的线程一定在执行吗？为什么 Java 不区分就绪和运行状态？ 
回答：不一定在执行，可能就在就绪队列里等 CPU 时间片。Java 不区分是因为 JVM 没法精确感知底层调度，线程在就绪和运行之间切换太快了，查状态的时候可能刚好在切换中间，区分了也不准。另外对应用开发来说，知道线程没被阻塞就够了，具体是不是拿到 CPU 不影响排查问题。

提问：线程从 `WAITING` 状态被唤醒后是直接变成 `RUNNABLE` 还是 `BLOCKED`？ 
回答：得看情况。如果是 `Object.wait` 被唤醒，线程需要重新竞争 `synchronized` 锁，如果锁被别人占着就进 `BLOCKED`，拿到锁才进 `RUNNABLE`。如果是 `LockSupport.park` 被 `unpark`，直接进 `RUNNABLE`，因为 `park/unpark` 不涉及锁竞争。`Thread.join` 被唤醒也是直接进 `RUNNABLE`。

# 5、Java 中线程之间如何进行通信？

Java 线程通信的本质就是让多个线程能够协调干活，核心手段分两类：共享内存和消息传递。

共享内存是最直接的方式，多个线程读写同一块数据。但光能读写还不够，还得解决三个问题：可见性、原子性、有序性。`volatile` 关键字能保证可见性，但搞不定复合操作的原子性；`synchronized` 和 `Lock` 能同时解决这三个问题，但代价是线程要排队。

消息传递则是通过 `wait/notify`、`Condition`、`BlockingQueue` 这些机制，让线程之间互相打招呼。生产者干完活喊一声“有货了”，消费者听到了就去取；消费者发现没货了就等着，直到生产者通知。

最常用的几种通信方式： 
1）`wait/notify` 机制：配合 `synchronized` 使用，线程调用 `wait` 释放锁进入等待，其他线程调用 `notify` 唤醒它 

2）`Lock + Condition`：`ReentrantLock` 的 `newCondition` 可以创建多个等待队列，比 `wait/notify` 灵活 

3）`BlockingQueue`：生产者消费者模型的首选，`put` 和 `take` 方法自带阻塞逻辑 

4）`volatile`：轻量级同步，适合一个线程写、多个线程读的场景


# 6、Java 中如何创建多线程？

1. **实现 Runnable 接口** 重写 `run()` 方法，创建 Thread 对象，启动线程。

```
public class RunnableDemo {
    public static void main(String[] args) {
        new Thread(new MyRunnable()).start();
    }

    static class MyRunnable implements Runnable {
        @Override
        public void run() {
            System.out.println("线程：[MyRunnable]启动了。。。");
        }
    }
}
```

2. **继承 Thread 类** 重写 `run()` 方法。

```
public class ThreadDemo {
    public static void main(String[] args) {
        new MyThread().start();
    }

    static class MyThread extends Thread {
        @Override
        public void run() {
            System.out.println("线程：[MyThread]启动了。。。");
        }
    }
}
```

继承 Thread 类，重写 `run()` 方法。这种方式用得越来越少，因为 Java 只能单继承，继承了 Thread 就没法继承别的类了。

3. **使用 Callable 和 FutureTask**

```
public class CallableAndFutureTaskDemo {
    public static void main(String[] args) throws Exception {
        MyCallable myCallable = new MyCallable();
        FutureTask<String> futureTask = new FutureTask<>(myCallable);
        Thread thread = new Thread(futureTask);
        thread.start();
        // 会阻塞当前 main 线程，直到 MyCallable 线程执行结束之后，获取 call() 方法返回值
        String resultByMyCall = futureTask.get();
        System.out.println(resultByMyCall);
    }

    static class MyCallable implements Callable<String> {
        @Override
        public String call() throws Exception { // 可以抛出异常
            System.out.println("执行了一段时间的操作。。。");
            // 可以有返回值
            return "线程：[MyCallable]启动了。。。";
        }
    }
}
```

4. **使用线程池 ThreadPool**

```
public class ThreadPoolDemo {
    public static void main(String[] args) {
        // 创建一个固定大小的线程池，大小为5
        ExecutorService executor = Executors.newFixedThreadPool(5);

        // 创建五个线程并启动
        for (int i = 0; i < 5; i++) {
            Thread thread = new Thread(() -> {
                System.out.println(Thread.currentThread().getName() + " is running");
            });
            executor.execute(thread);
        }
        executor.shutdown();
    }
}
```

5. **使用 CompletableFuture**

```
public class CompletableFutureDemo {
    public static void main(String[] args) {
        // 使用 runAsync 方法启动一个异步任务
        CompletableFuture<Void> future = CompletableFuture.runAsync(() -> {
            System.out.println(Thread.currentThread().getName() + " is running");
        });
        // 等待异步任务完成
        future.join();
    }
}
```

## 扩展知识 
Runnable 和 Callable 的选择 
这两个接口的核心区别在于返回值和异常处理。Runnable 的 run() 返回 void，也不能抛 checked 异常；Callable 的 call() 能返回任意类型，也能抛异常。

实际选择很简单：任务需要返回结果或者可能抛异常就用 Callable，不需要就用 Runnable。但要注意 Callable 配合 FutureTask 使用时，get() 是阻塞的，如果任务卡住了，调用方也会一直等。生产环境最好用带超时的 get(timeout, unit)。

# 7、你了解 Java 线程池的原理吗？

线程池是一种池化技术，核心思想就是复用线程，避免每来一个任务就 new 一个 Thread。创建销毁线程的开销不小，一个线程起码占用 1MB 左右的栈空间，还有操作系统层面的调度成本。

核心参数的实际含义 ThreadPoolExecutor 的 7 个参数：

1. corePoolSize：核心线程数，线程池平时维持的线程数量。即使这些线程空闲也不会被回收，除非设置了 allowCoreThreadTimeOut。
2. maximumPoolSize：最大线程数，线程池能创建的线程上限。核心线程满了、队列满了才会创建到这个数。
3. keepAliveTime 和 unit：空闲线程的存活时间。超过核心线程数的那部分线程，空闲超过这个时间就被回收。
4. workQueue：任务队列，核心线程忙不过来时任务就在这排队。
5. threadFactory：线程工厂，用来创建线程。可以自定义线程名方便排查问题，比如给线程起名叫 order-pool-thread-1。
6. handler：拒绝策略，队列满了、线程也到顶了，新任务怎么处理。

工作流程是这样的：

1. 任务来了先看核心线程够不够用，不够就创建新线程处理。默认核心线程是懒创建的，有任务才 new，不过可以通过 prestartAllCoreThreads 预热。
2. 核心线程数满了之后，新任务不会立刻创建线程，而是先丢到工作队列里排队。
3. 队列也塞满了，这时候才会创建非核心线程，最多创建到最大线程数。
4. 队列满了、线程也到顶了，再来任务就触发拒绝策略。
5. 线程空闲超过 keepAliveTime，并且当前线程数超过核心线程数，多余的线程会被回收。设置 allowCoreThreadTimeOut 为 true 的话连核心线程也能回收。


# 8、如何合理地设置 Java 线程池的线程数？

线程数怎么设，关键看任务是 CPU 密集型还是 I/O 密集型。 CPU 密集型任务，比如加解密、压缩、复杂计算，CPU 一直在干活，这时候线程开太多没意义，线程切换反而浪费时间。经验值是 CPU 核心数 + 1，多出来的 1 个是为了应对偶发的页缺失等中断。

I/O 密集型任务，比如读数据库、调远程接口、读文件，线程大部分时间在等 I/O 返回，CPU 闲着。这时候可以多开线程，让 CPU 在等待期间去处理其他任务。经验值是 CPU 核心数 * 2，甚至更多。

但这两个公式只是起点，不是答案。实际生产环境里，一台机器上跑着好几个服务，每个服务还有多个线程池，算出来的理论值根本用不上。正确的做法是根据业务压测结果不断调整，观察 CPU 利用率、响应时间、队列堆积情况来确定最优值。

## 面试官追问：
提问：怎么判断一个任务是 CPU 密集还是 I/O 密集？ 
回答：看任务执行期间 CPU 在不在干活。用 top 或者 jstack 看线程状态，如果大部分时间是 RUNNABLE 说明 CPU 在算，是 CPU 密集型；如果大部分时间是 WAITING 或 TIMED_WAITING 说明在等 I/O，是 I/O 密集型。还可以算等待时间和计算时间的比值，比值越大越偏 I/O 密集。

# 9、Java 线程池有哪些拒绝策略？

线程池的拒绝策略是在任务队列满且线程数达到最大值时触发的兜底机制。JDK 内置了 4 种策略：

1）`AbortPolicy`：直接抛 `RejectedExecutionException`，这是默认策略。调用方能立即感知任务被拒，适合核心业务场景，比如订单支付必须让上游知道这单没处理。 

2）`CallerRunsPolicy`：谁提交的任务谁执行。调用者线程被拉去干活，自然就提交不了新任务，相当于一个反压机制。适合允许短暂阻塞调用线程的场景，比如后台日志异步写入。 

3）`DiscardOldestPolicy`：踢掉队列里排队最久的那个任务，把当前任务塞进去。使用的时候要小心，老任务可能比新任务更重要。 

4）`DiscardPolicy`：静默丢弃，不抛异常也不执行。只适合那些丢了也无所谓的场景，比如埋点上报。

# 10、Java 并发库中提供了哪些线程池实现？它们有什么区别？

线程池不允许使用 `Executors` 去创建，而是通过 `ThreadPoolExecutor` 的方式，这样的处理方式让写的同学更加明确线程池的运行规则，规避资源耗尽的风险。

`Executors` 类提供五种静态工厂方法用于创建不同类型的线程池：

1. **FixedThreadPool（固定线程池）**：核心和最大线程数相同，队列无界，适合数量确定的稳定任务，但可能导致内存溢出。
2. **SingleThreadExecutor（单线程执行器）**：只有一个线程，按顺序执行任务，适合需要顺序执行的场景。
3. **CachedThreadPool（缓存线程池）**：核心线程数为 0，最大线程数近乎无限，适合短时间大量短任务，但可能频繁创建销毁线程。
4. **ScheduledThreadPool（计划线程池）**：用于定时或周期性执行任务，底层使用 `DelayedWorkQueue` 实现延时任务。
5. **WorkStealingPool（工作窃取池）**：JDK8 引入，利用 `ForkJoinPool` 实现，线程处理完自己任务后，可以窃取其他线程队列里的任务。

5 种线程池看着不一样，但除了 WorkStealingPool，其他 4 种本质上都是 ThreadPoolExecutor，只是构造参数不同：

|线程池类型|corePoolSize|maxPoolSize|keepAliveTime|workQueue|
|---|---|---|---|---|
|FixedThreadPool|n|n|0|LinkedBlockingQueue|
|CachedThreadPool|0|MAX_VALUE|60s|SynchronousQueue|
|SingleThreadExecutor|1|1|0|LinkedBlockingQueue|
|ScheduledThreadPool|n|MAX_VALUE|0|DelayedWorkQueue|

理解这张表就能明白它们的行为差异：FixedThreadPool 线程数定死、任务排队；CachedThreadPool 来多少活创建多少线程；SingleThreadExecutor 永远只有 1 个干活的。

# 11、Java线程池核心线程数在运行过程中能修改吗？如何修改

Java 线程池核心线程数在运行过程中能修改吗？如何修改？

可以动态修改。`ThreadPoolExecutor` 提供了 `setCorePoolSize()` 和 `setMaximumPoolSize()` 方法，能在线程池运行过程中调整核心线程数和最大线程数。

```
ThreadPoolExecutor executor = new ThreadPoolExecutor(4, 8, 60, TimeUnit.SECONDS,
    new LinkedBlockingQueue<>(100));

// 运行过程中动态调整
executor.setCorePoolSize(8);    // 核心线程数从 4 改成 8
executor.setMaximumPoolSize(16); // 最大线程数从 8 改成 16
```

调用 `setCorePoolSize()` 后会立即生效，但有个细节要注意：

1. 如果新值比当前核心线程数大，线程池会在有新任务提交时逐步创建线程，直到达到新的核心线程数
2. 如果新值比当前核心线程数小，多出来的线程不会立即销毁，而是等空闲超时后才会被回收

# 12、Java 线程池中 shutdown 与 shutdownNow 的区别是什么？

`shutdown()` 和 `shutdownNow()` 都是关闭线程池的方法，核心区别在于对待已提交任务的态度。 `shutdown()` 是温柔地关门：不再接受新任务，但队列里排队的任务和正在执行的任务都会跑完。线程池进入 `SHUTDOWN` 状态，等所有任务执行完毕才真正终止。

`shutdownNow()` 是粗暴地拉闸：不接受新任务，尝试中断正在执行的任务，队列里没执行的任务直接打包返回给你。线程池进入 `STOP` 状态，但要注意，“尝试中断”不等于一定能停，任务能不能被中断取决于它自己有没有响应中断信号。

`shutdown` 和 `shutdownNow` 的执行流程对比：

- `shutdown()`：拒绝新任务 → 等待队列任务执行 → 等待执行中任务完成 → `TERMINATED`
- `shutdownNow()`：拒绝新任务 → 中断执行中任务 → 清空队列并返回 → `TERMINATED`

## 扩展知识

### 线程池的五种状态 
线程池内部用一个 `AtomicInteger` 的高 3 位来表示状态：

1. `RUNNING`：正常运行，接受新任务，处理队列任务
2. `SHUTDOWN`：调用 `shutdown()` 后进入，不接受新任务，继续处理已有任务
3. `STOP`：调用 `shutdownNow()` 后进入，不接受新任务，不处理队列任务，中断执行中的任务
4. `TIDYING`：所有任务终止，`workerCount` 为 0，准备调用 `terminated()` 钩子方法
5. `TERMINATED`：`terminated()` 执行完毕，线程池彻底结束

### 重复调用会怎样

多次调用 `shutdown()` 或 `shutdownNow()` 是安全的，不会抛异常。但只有第一次调用有效果，后续调用相当于空操作。

另外要注意，调用 `shutdown()` 之后线程池不会立刻释放资源，必须等所有工作线程都退出、线程池进入 `TERMINATED` 状态后，相关资源才会被回收。如果你有任务一直不结束，线程池就一直不会终止。

# 13、Java 线程池内部任务出异常后，如何知道是哪个线程出了异常？（困难）

默认线程池不会主动告诉你哪个线程异常，异常容易丢失，三种主流方案：

1. **自定义 ThreadFactory，设置 UncaughtExceptionHandler** 创建线程的时候指定未捕获异常处理器，线程抛出未捕获异常时回调 `uncaughtException(Thread t, Throwable e)`，这里可以拿到线程实例、线程名称、异常栈，打印记录。 ⚠️ 注意：**`submit` 提交的任务异常不会走到这个 handler，异常被封装进 Future**，只有 `execute` 提交、且没有在任务内捕获的异常才会触发。
2. **使用 `submit` 提交任务，拿到 Future，调用 `get()`**`submit()` 返回 Future 对象，任务抛出的异常会被保存，调用 `future.get()` 的时候会抛出 `ExecutionException`，通过 `getCause()` 获取原始异常；同时可以记录线程信息。 缺点：不调用 `get()` 异常就静默吃掉。
3. **重写 ThreadPoolExecutor 的 `afterExecute` 方法** 线程池提供的钩子方法，每个任务执行完成后都会回调，参数可以拿到 Runnable 任务和 Throwable 异常。不管是 `execute` 还是 `submit` 方式，都可以在这里统一捕获、打印线程名称、异常堆栈，适合统一监控。

额外配套：

- 给线程起业务名字（自定义 ThreadFactory 命名），日志、jstack 快照里可以快速识别；
- 兜底：任务内部手动 try-catch，自己打印线程名 + 异常，最稳妥；
- 线上排查：`jstack` 打印线程栈，结合线程名称定位。

## 精简背诵版

- 方案一：自定义线程工厂，给线程设置 `UncaughtExceptionHandler`，捕获 execute 方式抛出的未捕获异常；
- 方案二：`submit` 提交，Future.get () 获取封装的异常；
- 方案三：继承线程池，重写 `afterExecute` 钩子统一处理；
- 配合线程命名 + 日志、jstack 定位具体线程。

# 14、Java 中的 DelayQueue 和 ScheduledThreadPool 有什么区别？（困难）

`DelayQueue` 是一个阻塞队列，`ScheduledThreadPool` 是一个线程池，两者定位完全不同，但底层核心原理都是基于优先队列实现延迟功能。

`DelayQueue` 只负责存储和延迟出队，你得自己写线程去消费。队列里的元素必须实现 `Delayed` 接口，`poll` 的时候会检查队头元素有没有到期，没到期就返回 `null` 或者阻塞等待。典型场景是订单 30 分钟未支付自动取消，把订单丢进 `DelayQueue`，后台线程不断 take，拿到的都是已经超时的订单。

`ScheduledThreadPool` 是线程池，内部封装了一个 `DelayedWorkQueue`，功能更强大。它不光能延迟执行，还能周期性执行，而且自带线程管理，不用你操心消费者线程。典型场景是心跳检测，每 30 秒发一次探活请求。

`DelayQueue` 是一个阻塞队列，按照任务等待时间对任务进行排序，等待时间短的排在前面，取元素的时候，没到执行时间，取元素的线程会阻塞； `ScheduledThreadPool` 是线程池，用于执行周期性任务。底层的实现类似。

`DelayQueue` 底层是使用优先级队列 + `ReentrantLock` 实现 + `Condition` 实现 添加元素的时候，lock 进行加锁，添加完之后，会检查一下队头的元素是不是刚刚添加进去的元素 如果是的话，说明这个添加进去的元素延迟时间最小，需要最快被执行，就会通过 `condition` 的 `signal` 方法唤醒等待那元素的线程进行处理。

获取元素的时候，会先取队头的元素，如果取不到，队列是空的，就会调用 `condition` 的 `await` 方法，进入阻塞状态；如果获取到了元素，判断一下有没有到执行时间，到了就直接返回该元素； 如果没有到执行时间，会判断一下有没有线程已经在等待了，如果有的话，当前线程调用 `condition` 的 `await` 直接进入等待状态； 如果没有线程已经在等待，就标记一下已经有了，通过 `leader` 指向当前线程，同时调用 `condition` 的 `awaitNanos` 方法进入等待，并设置等待时间。

`ScheduledThreadPool` 底层是 `DelayedWorkQueue` 实现。 `DelayedWorkQueue` 是由 `RunnableScheduledFuture` + `ReentrantLock` + `Condition` 实现的。 实现和 `DelayQueue` 类似，获取不到元素，当前线程也会阻塞。

# 15、什么是java的Timer

任务调度工具类。用于实现延时执行一个任务或者周期性的执行一个任务。通常和TimerTask搭配使用，TimerTask是需要执行的任务。

timer.schedule()：延迟一定时间执行任务 
timer.scheduleAtFixedRate()：周期性执行任务

```
Timer timer = new Timer();
TimerTask task = new TimerTask() {
    @Override
    public void run() {
        System.out.println("任务执行了！当前时间：" + System.currentTimeMillis());
    }
};
// 延迟 2 秒后执行
timer.schedule(task, 2000);
// 延迟 1 秒后开始，每隔 3 秒执行一次（注意，两个方式只能二选一，这里只是示例）
timer.scheduleAtFixedRate(task, 1000, 3000);

```

原理：小根堆 + 一个执行任务的线程 小根堆存储任务，有一个timerThread一直拿堆顶的任务，拿任务的执行时间和当前时间做对比，看时间到没有，如果时间到了，会检查是不是周期性任务，是的话就把它的下次执行时间计算好，重新调整堆，并执行这个任务；不是周期性任务的话则从堆中移除这个任务，标记任务已经执行，并且执行这个任务。

弊端：单线程执行，任务多的话，效率低。对异常没有做处理，一个任务出错，会导致后面的任务也没法处理。推荐使用ScheduledExecutorService替代timer，提供了线程池，更加灵活方便。

# 16、你了解时间轮（Time Wheel）吗？有哪些应用场景？

时间轮是一种专门为海量定时任务设计的调度算法，本质就是一个环形数组，每个数组元素叫做槽，槽里面挂着一条双向链表存待执行的任务。

和普通堆实现的定时器不同，时间轮的任务插入和删除都是 O(1) 复杂度。你想想，10 万个定时任务用堆来管理，插入一个任务要 O(log100000) 约等于 17 次比较；换成时间轮，算个槽位往链表尾巴一挂就完事，性能差距非常明显。

时间轮像钟表一样运转。指针每秒走一格，走到哪个槽就执行哪个槽里的任务。假设时间轮有 8 个槽，槽的时间单位是 1 秒，现在要加一个延迟 5 秒的任务，直接算 5 % 8 + 1 = 6，放到第 6 个槽里。指针转 5 下到这个槽，任务就被执行了。

应用场景主要集中在这几块： 1）网络超时管理。Netty 里大量用时间轮处理连接超时、心跳检测。一个网关服务同时有 50 万个长连接，每个连接都有超时判断，用堆根本扛不住。 2）缓存过期清理。Caffeine 这个高性能本地缓存就用时间轮管理 key 的过期，比逐个扫描高效太多。 3）消息队列延迟投递。Kafka 内部的延迟消息就是靠多层时间轮实现的，能处理几天甚至更长的延迟。

## 扩展知识

### 时间轮的精度问题

时间轮的精度取决于槽的时间单位。假设一秒扫一个槽，那精度就是 1 秒。延迟 1.2 秒和延迟 1.8 秒的任务会被塞到同一个槽里，在 1 秒的时候一起执行。

这就意味着时间轮天生不适合对时间精度要求特别高的场景。如果业务要求毫秒级精度，就得把槽的单位调成毫秒，但槽数量就得跟着暴涨，内存占用会很夸张。

### 轮次法 vs 多层时间轮

当任务的延迟时间超过时间轮能表示的范围，有两种处理方案： 轮次法是 Netty `HashedWheelTimer` 的做法。比如时间轮有 8 个槽，要加一个 50 秒后执行的任务。先算槽位：50 % 8 + 1 = 3，再算轮次：(50 − 1) / 8 = 6。任务带着轮次信息挂到第 3 个槽，指针每转到这个槽就把轮次减 1，减到 0 才真正执行。

多层时间轮是 Kafka 的做法，和手表的时分秒三个表盘一个道理。第一层每格 1 秒，8 个槽能表示 8 秒；第一层转一圈，第二层走一格，第二层每格就是 8 秒；以此类推。三层每层 8 槽，一共 24 个槽就能表示 512 秒。

多层时间轮还有个降级机制。一个延迟 500 秒的任务刚加进来放在第三层，时间过了 436 秒后还剩 64 秒，任务就会从第三层降到第二层；再过 56 秒还剩 8 秒，又降到第一层等待执行。降级是为了保证任务最终被执行时的时间精度。

# 17、你使用过哪些 Java 并发工具类？

Java 并发工具类主要分布在 `java.util.concurrent` 包下，按功能可以分成这么几类： 
1）线程安全的集合类：`ConcurrentHashMap`、`CopyOnWriteArrayList`、`ConcurrentLinkedQueue` 

2）原子操作类：`AtomicInteger`、`AtomicLong`、`AtomicReference`、`LongAdder` 

3）同步协调工具：`CountDownLatch`、`CyclicBarrier`、`Semaphore`、`Phaser` 

4）阻塞队列：`ArrayBlockingQueue`、`LinkedBlockingQueue`、`PriorityBlockingQueue` 

5）锁相关：`ReentrantLock`、`ReentrantReadWriteLock`、`StampedLock`

面试时不用全说，挑你项目里真正用过的讲就行。面试官大概率会追问其中某一个的实现原理，所以得根据自己的业务场景提前准备。

# 18、什么是 Java 的 Semaphore？

`Semaphore` 是 Java 并发包里的计数信号量，本质上维护了一个许可计数器，用来控制同时访问某个资源的线程数量。比如数据库连接池最多允许 10 个连接，就可以用 `new Semaphore(10)` 来限流。

线程调用 `acquire()` 时，如果许可数大于 0，计数器减 1，线程继续执行；如果许可数等于 0，线程就会阻塞等待。线程完成任务后调用 `release()`，计数器加 1，同时唤醒一个等待的线程。

底层实现依赖 AQS，许可数就是 AQS 的 state 值。`acquire()` 对应 AQS 的共享式获取，通过 CAS 操作扣减 state；`release()` 则是 CAS 增加 state 并唤醒等待队列中的线程。

```
// 限制最多 5 个线程同时访问数据库
Semaphore semaphore = new Semaphore(5);

public void accessDatabase() throws InterruptedException {
    semaphore.acquire(); // 获取许可，许可不足则阻塞
    try {
        // 执行数据库操作
    } finally {
        semaphore.release(); // 释放许可
    }
}
```

# 19、什么是 Java 的 CyclicBarrier？

`CyclicBarrier` 是一个循环屏障，允许一组线程互相等待，直到所有线程都到达屏障点后再一起继续执行。和 `CountDownLatch` 的区别在于它可以重复使用，适合多轮同步的场景。

比如有 3 个线程需要分阶段处理数据，每个阶段结束后必须等其他线程处理完才能进入下一阶段。第一个线程完成后调用 `await()` 阻塞，第二个线程完成后也调用 `await()` 阻塞，第三个线程调用 `await()` 时计数器归零，三个线程同时被唤醒进入下一阶段，屏障自动重置。
```
// 3 个线程分阶段计算，每阶段结束后汇总
CyclicBarrier barrier = new CyclicBarrier(3, () -> {
    System.out.println("所有线程完成当前阶段，开始汇总");
});

for (int i = 0; i < 3; i++) {
    int taskId = i;
    new Thread(() -> {
        try {
            System.out.println("线程 " + taskId + " 完成第一阶段");
            barrier.await();  // 等待其他线程
            System.out.println("线程 " + taskId + " 完成第二阶段");
            barrier.await();  // 屏障可重复使用
        } catch (Exception e) {
            e.printStackTrace();
        }
    }).start();
}
```


与 CountDownLatch 对比

|特性|CyclicBarrier|CountDownLatch|
|---|---|---|
|复用性|可重复使用|一次性，归零后失效|
|等待方|参与者互相等待|一个或多个线程等待其他线程完成|
|回调支持|支持 barrierAction|不支持|
|计数方式|await 递减|countDown 递减|
|典型场景|多线程分阶段任务|主线程等待子任务完成|

简单理解：`CountDownLatch` 是「一群人干活，一个人等结果」，`CyclicBarrier` 是「一群人互相等，到齐了一起走」。

# 20、什么是 Java 的 CountDownLatch？

CountDownLatch 允许一个或多个线程等待，直到在其他线程中执行的一组操作完成。通过一个计数器来实现，计数器的初始值由构造方法传入。每一个线程完成工作后，计数器会递减， countDown () 减 1。当计数器到达0时，所有等待（调用 await () ）的线程会被唤醒继续执行。
```
CountDownLatch latch = new CountDownLatch(3);

// 启动 3 个子任务
for (int i = 0; i < 3; i++) {
    int taskId = i;
    new Thread(() -> {
        System.out.println("任务 " + taskId + " 完成");
        latch.countDown();  // 计数器减 1
    }).start();
}

System.out.println("等待子任务完成...");
latch.await();  // 阻塞直到计数器归零
System.out.println("所有子任务完成，开始汇总");

```

两种典型用法

1. 主线程等待多个子任务完成 这是最常见的用法，比如服务启动时需要等数据库连接池、缓存预热、配置加载都完成后才能对外提供服务。
2. 多线程同时起跑 让多个线程在同一时刻开始执行，模拟并发压测。

与 CyclicBarrier 对比

| 特性   | CountDownLatch | CyclicBarrier             |
| ---- | -------------- | ------------------------- |
| 复用性  | 一次性            | 可重复使用                     |
| 计数方式 | countDown 减 1  | await 减 1                 |
| 等待关系 | 等待者和计数者可以不同    | 所有参与者互相等待                 |
| 底层实现 | AQS 共享模式       | ReentrantLock + Condition |

# 21、什么是 Java 的 StampedLock？

StampedLock 是 Java 8 引入的一种锁机制，相比 ReentrantReadWriteLock 最大的改进是引入了乐观读锁。传统的读写锁在读的时候也要加锁，而 StampedLock 的乐观读压根不加锁，只是拿一个时间戳，读完再校验一下这期间有没有写操作。如果没有，读就成功了；如果有写操作介入，再降级成悲观读锁重试。

这种设计在读多写少的场景下性能提升非常明显，因为大部分读操作都不用真正竞争锁。

StampedLock 提供三种锁模式： 

1）写锁：独占模式，和 ReentrantLock 一样，同一时刻只能有一个线程持有写锁 

2）悲观读锁：共享模式，多个线程可以同时持有该锁，但写锁必须等所有读锁释放 

3）乐观读锁：不是真正的锁，只是获取一个 stamp 时间戳，读完后通过 validate 方法校验期间有没有写操作


# 22、什么是 Java 的 CompletableFuture？（困难）

CompletableFuture 用于简化异步编程和并行任务的处理，能异步执行任务、设置任务完成后的回调、任务组合和异常处理，支持并行处理多个任务

提供 runAsync 和 supplyAsync 用于异步执行不返回结果或返回结果的任务

提供 thenApply、thenAccept、thenRun 方法设置完成后回调处理

可并行处理多个任务，使用 allOf 和 anyOf 方法控制任务的完成和回调

添加了异常处理机制，可使用 exceptionally 和 handle 方法

[什么是 Java 的 CompletableFuture？ - 面试鸭 | 2026最新Java 并发面试题+详细答案解析](https://www.mianshiya.com/bank/1789249312885223425/question/1780933294951526402#heading-10)

# 23、什么是 Java 的 ForkJoinPool？

ForkJoinPool 是 Java 7 引入的一个专门处理分治任务的线程池。核心思想是把一个大任务递归拆成小任务，小任务并行执行完再把结果合并起来。

它和普通线程池最大的区别是**工作窃取算法**：每个工作线程都有自己的双端队列，自己产生的子任务从队列头部取，空闲的时候会从别的线程队列尾部偷任务过来执行。这样能把 CPU 资源榨得比较干净，不会出现有的线程忙死、有的线程闲着的情况。

ForkJoin 的执行流程：

1. Fork 阶段：大任务递归拆分成小任务，每个子任务提交到当前线程的工作队列
2. Compute 阶段：小任务在各个线程并行执行
3. Join 阶段：等待子任务完成，把结果合并起来，逐层向上汇总

# 24、如何在 Java 中控制多个线程的执行顺序？

控制线程执行顺序的核心思路就一个：让后执行的线程等着先执行的线程干完活再动。Java 提供了好几种方式来实现这种“等待-通知”机制。

最常用的几种方式：

1. `Thread.join()`，最直接的方式。在主线程里调 `t1.join()`，主线程就会阻塞住，等 t1 跑完才继续往下走。

```
Thread t1 = new Thread(() -> System.out.println("T1 执行"));
Thread t2 = new Thread(() -> System.out.println("T2 执行"));
Thread t3 = new Thread(() -> System.out.println("T3 执行"));

t1.start();
t1.join(); // 主线程等 t1 跑完
t2.start();
t2.join(); // 主线程等 t2 跑完
t3.start();
t3.join(); // 主线程等 t3 跑完
```

2. `CompletableFuture` 的链式调用，代码最简洁。`thenRun()` 会在前一个任务完成后自动触发下一个任务。

```
CompletableFuture.runAsync(() -> System.out.println("T1"))
    .thenRun(() -> System.out.println("T2"))
    .thenRun(() -> System.out.println("T3"))
    .join(); // 等待整个链执行完
```

3. `CountDownLatch`，适合“多个线程等一个信号”的场景。比如 T2 要等 T1 完成，就让 T1 完成时调用 `countDown()`，T2 在开始前 `await()`。
4. 单线程线程池，把任务按顺序提交进去，天然就是串行执行。

```
ExecutorService executor = Executors.newSingleThreadExecutor();
executor.submit(() -> System.out.println("T1"));
executor.submit(() -> System.out.println("T2"));
executor.submit(() -> System.out.println("T3"));
executor.shutdown();
```

`join()` 方式是主线程依次启动并等待每个线程；`CompletableFuture` 是通过回调链自动串联任务；`CountDownLatch` 是通过计数器让后续线程等待；单线程池是队列排队执行。


 各种方式的适用场景对比：

| 方式                | 适用场景     | 优点          | 缺点            |
| ----------------- | -------- | ----------- | ------------- |
| join()            | 简单的顺序执行  | 代码直观，容易理解   | 不够灵活，只能在主线程控制 |
| CompletableFuture | 复杂的异步编排  | 链式调用优雅，支持组合 | 学习成本稍高        |
| CountDownLatch    | 多等一、一等多  | 灵活，支持超时     | 一次性的，用完不能重置   |
| CyclicBarrier     | 多个线程互相等待 | 可重用，支持回调    | 只能用于"多等多"场景   |
| Semaphore         | 控制并发数量   | 灵活控制资源访问    | 不是专门用于顺序控制    |
| 单线程池              | 任务队列化执行  | 实现最简单       | 任务之间难以传递数据    |

# 25、你使用过 Java 中的哪些阻塞队列？

阻塞队列的核心特点就是：队列满了插入会阻塞，队列空了取数据会阻塞。主要用在生产者-消费者模式，线程池底层也是靠它来存任务的。

Java 里常用的阻塞队列有这几个：

1. ArrayBlockingQueue，基于数组的有界队列。创建时必须指定容量，内部用一把 ReentrantLock 控制并发，可以选公平锁或非公平锁。

```
// 容量 100，默认非公平锁
BlockingQueue<Task> queue = new ArrayBlockingQueue<>(100);
// 容量 100，公平锁
BlockingQueue<Task> queue = new ArrayBlockingQueue<>(100, true);
```

2. LinkedBlockingQueue，基于链表的队列。可以指定容量变成有界队列，不指定就是无界队列（最大 Integer.MAX_VALUE）。内部用了两把锁，put 和 take 分开，并发度比 ArrayBlockingQueue 高。
3. PriorityBlockingQueue，无界的优先级队列。元素按优先级出队，不是先进先出。底层是堆结构，放进去的对象要实现 Comparable 或者传入 Comparator。
4. DelayQueue，延迟队列。元素必须实现 Delayed 接口，只有到期了才能被取出来。缓存过期清理、定时任务调度都能用它。
5. SynchronousQueue，没有容量的队列。每次 put 必须等有线程 take，反之亦然。Executors.newCachedThreadPool() 内部就用的它，任务来了直接交给线程，不存队列里。


## 扩展知识

### ArrayBlockingQueue 和 LinkedBlockingQueue 的区别

这俩是最常用的，面试经常放一起比：

|对比项|ArrayBlockingQueue|LinkedBlockingQueue|
|---|---|---|
|底层结构|数组|链表|
|是否有界|必须指定容量|可有界可无界|
|锁的数量|1 把锁|2 把锁（put/take 分离）|
|内存占用|初始化就分配好|动态分配节点|
|吞吐量|相对较低|并发高时更好|

LinkedBlockingQueue 用两把锁的好处是：生产者往队尾加元素和消费者从队头取元素可以同时进行，不用抢同一把锁。ArrayBlockingQueue 就不行，入队出队都得抢同一把锁。

但 LinkedBlockingQueue 也有缺点：每次入队都要 new 一个 Node 对象，GC 压力比数组实现大。高频入队出队的场景下，可能会有较多的短命对象。

# 26、你使用过 Java 中的哪些原子类？（困难）

原子类是 Java 并发包里用来做无锁线程安全操作的工具，底层靠 CAS 指令实现。比起 synchronized 加锁，原子类在竞争不激烈的场景下性能更好，没有锁的开销。

常用的原子类可以按操作的数据类型分： 
1）基本类型：`AtomicInteger`、`AtomicLong`、`AtomicBoolean`，分别对应 int、long、boolean 的原子操作。

```
AtomicInteger counter = new AtomicInteger(0);
counter.incrementAndGet(); // 原子自增，返回新值
counter.compareAndSet(1, 2); // CAS 操作，期望值是1就改成2
```

2）数组类型：`AtomicIntegerArray`、`AtomicLongArray`、`AtomicReferenceArray`，对数组里的每个元素做原子操作。 
3）引用类型：`AtomicReference` 对对象引用做原子更新；`AtomicStampedReference` 带版本号，解决 ABA 问题；`AtomicMarkableReference` 带布尔标记。 
4）字段（属性）更新器：`AtomicIntegerFieldUpdater`、`AtomicLongFieldUpdater`，通过反射原子更新对象的某个 volatile 字段，不用把整个对象换成原子类。 
5）累加器：`LongAdder`、`DoubleAdder`，专门为高并发累加优化的，比 AtomicLong 性能好很多。

CAS 操作流程：线程读取内存值 V，准备期望值 E 和新值 N，执行 compareAndSwap 指令，如果 V == E 则将内存值改为 N 并返回成功，否则返回失败重试。

## 扩展知识

### ABA 问题和解决方案

CAS 有个经典问题叫 ABA：假设内存值是 1，线程 A 读到期望值 1 准备改成 2，这时候线程 B 把值从 1 改成 3 又改回 1，线程 A 再 CAS 发现还是 1，就成功了。但实际上中间值被改过两次。

大部分场景 ABA 不影响业务逻辑，但有些场景会出问题，比如链表节点操作。解决办法是用 `AtomicStampedReference`，每次修改不光改值还改版本号，CAS 同时比较值和版本号。

# 27、你使用过 Java 的累加器吗？

Java 里的累加器主要就是 LongAdder 和 DoubleAdder，它们是 JDK 8 引入的，专门用来解决高并发场景下 AtomicLong 性能不够的问题。

AtomicLong 底层靠 CAS 实现原子性，但所有线程都在抢同一个变量，并发量一上来就疯狂自旋重试，CPU 白白空转。LongAdder 的思路是把热点分散掉，内部维护一个 base 值加上一个 Cell 数组，不同线程尽量更新不同的 Cell，最后求和的时候把 base 和所有 Cell 加起来就行。

AtomicLong 所有线程竞争同一个 value 变量，CAS 失败就重试。LongAdder 内部有一个 base 和多个 Cell，线程先尝试 CAS 更新 base，失败了就根据线程 hash 找到对应的 Cell 去更新，Cell 之间互不干扰。求和时把 base 和所有 Cell 的值加起来。

## 扩展知识

### Cell 数组的扩容机制

LongAdder 并不是一开始就创建一堆 Cell，而是按需扩容。刚开始只有 base，第一次 CAS 失败才会初始化 Cell 数组，初始长度是 2。如果某个 Cell 上竞争还是很激烈，就会触发扩容，每次翻倍，但最大不会超过 CPU 核心数。

为什么限制在 CPU 核心数？因为同一时刻真正并行执行的线程数就那么多，Cell 再多也没意义，反而浪费内存。

### LongAdder 和 AtomicLong 怎么选

|      | AtomicLong  | LongAdder    |
| ---- | ----------- | ------------ |
| 写性能  | 高并发下急剧下降    | 高并发下依然稳定     |
| 读性能  | O (1)，直接读   | O (n)，要遍历求和  |
| 内存占用 | 8 字节        | 8 + Cell 数组  |
| 适用场景 | 低并发或需要精确实时值 | 高并发统计，允许最终一致 |


关键区别在于 sum 方法不是原子的。调用 sum 的时候，其他线程可能还在更新 Cell，所以拿到的值是“近似值”。如果你的场景是统计 QPS、请求量这种，差个几十几百无所谓，那就用 LongAdder。如果是要做精确的序列号生成，还是老老实实使用 AtomicLong。

## 总结：
Java 8 引入，是 AtomicLong 的改进版本，特别是为了解决 AtomicLong 在高并发情况下的性能瓶颈。
LongAdder 在进行加操作的时候，内部使用了数组，每一个线程通过 CAS 修改数组的某一个下标对应的值（比如线程 1 修改下标为 1 的位置，线程 2 修改下标为 2 的位置），在进行自增操作的。

# 28、什么是 Java 的 CAS（Compare-And-Swap）操作？

CAS 是一种硬件级别的原子操作，它比较内存中的某个值是否为预期值，如果是就更新为新值，不是就不动。整个比较和交换的过程是一条 CPU 指令完成的，不可能被打断。

CAS 需要三个操作数：变量的内存地址、旧的预期值、新值。CPU 根据内存地址拿到当前值，和预期值比较，相等就替换成新值，不相等就返回失败。失败了一般会自旋重试，直到成功为止。

## 扩展知识：
### CAS 的优缺点

优点很明显，无锁并发，线程不会阻塞，不会有死锁问题，吞吐量高。Java 里的原子类、ConcurrentHashMap、AQS 底层都大量使用 CAS。

缺点也有几个： 1）ABA 问题，值从 A 变成 B 又变回 A，CAS 检测不出来，以为没变过 2）自旋开销，高并发时大量线程反复重试，CPU 空转浪费资源 3）只能保证单个变量的原子性，多个变量的复合操作搞不定

### ABA 问题

ABA 问题是指变量值从 A 变为 B 再变回 A，CAS 操作无法检测到这种变化。解决思路是引入版本号，每次更新变量时同时更新版本号，这样即使值相同，版本号不同也能发现变化。

Java 中的 `AtomicStampedReference` 就提供了版本号解决方案，它内部有一个 Pair 封装了引用和版本号，利用 volatile 保证可见性。

# 29、说说 AQS 吧？

AQS 全称 AbstractQueuedSynchronizer，是 JUC 包里锁和同步器的基础框架。ReentrantLock、Semaphore、CountDownLatch、ReentrantReadWriteLock 这些都是基于它实现的。

AQS 的核心就两样东西：一个 volatile int 类型的 state 变量，一个双向链表实现的 FIFO 同步队列。

state 表示资源状态，具体含义由子类定义。ReentrantLock 里 state 表示锁被重入了多少次，Semaphore 里 state 表示剩余多少许可，CountDownLatch 里 state 表示还剩多少计数。

线程想获取资源，先 CAS 改 state，成功了就拿到资源，失败了就包装成 Node 节点加入队列尾部，然后 park 挂起等着。前面的线程释放资源后会 unpark 唤醒队列里的后继节点。

## 扩展知识

### AQS 的两种模式

1. 独占模式：同一时刻只有一个线程能持有资源。ReentrantLock 就是独占模式，state 为 0 表示没被占用，大于 0 表示被某个线程占着。
2. 共享模式：多个线程可以同时持有资源。Semaphore 允许最多 N 个线程同时访问，state 初始值设为 N，每个线程获取时 state 减 1，释放时加 1，减到 0 就没许可了。

### 子类需要实现的方法

AQS 定义了模板方法，子类只需要重写下面几个：

|方法|作用|返回值含义|
|---|---|---|
|tryAcquire|独占模式获取|true 成功，false 失败|
|tryRelease|独占模式释放|true 完全释放，false 还有重入|
|tryAcquireShared|共享模式获取|负数失败，非负数成功|
|tryReleaseShared|共享模式释放|true 允许唤醒后继|
|isHeldExclusively|是否独占持有|用于 Condition|

# 30、Java 中 ReentrantLock 的实现原理是什么？

ReentrantLock 底层就是 AQS + CAS 那套东西。核心是一个 int 类型的 state 变量和一个等待队列。

加锁的时候，线程用 CAS 尝试把 state 从 0 改成 1，改成功了就拿到锁，把 exclusiveOwnerThread 设成自己。改失败了说明锁被别人占着，乖乖去同步队列尾部排队，然后 park 挂起。

解锁的时候，state 减 1，如果减到 0 就唤醒队列里的第一个等待线程。

可重入的实现很简单：同一个线程再次加锁，发现 exclusiveOwnerThread 就是自己，直接把 state 加 1，不用排队。释放的时候每次减 1，减到 0 才真正释放锁。

公平锁和非公平锁的区别就在于：非公平锁上来就 CAS 抢一把，抢到了直接用，抢不到再排队；公平锁老老实实先检查队列里有没有人在等，有人等就去排队，没人才 CAS。

# 31、Java 的 synchronized 是怎么实现的？

synchronized 的实现原理依赖于 JVM 的 Monitor 监视器锁和对象头 Mark Word。 修饰方法和代码块的实现方式略有不同：

1. synchronized 修饰方法时，会在方法的访问标志中加上 ACC_SYNCHRONIZED 标志。线程进入方法前，JVM 检查这个标志，有的话就得先拿到对象的监视器锁才能执行。
2. synchronized 修饰代码块时，编译器会在代码块前后插入 monitorenter 和 monitorexit 字节码指令。monitorenter 就是加锁，monitorexit 就是解锁，而且编译器会自动生成异常处理的 monitorexit，保证抛异常也能正常解锁。

synchronized 代码块编译后会在代码块入口插入 monitorenter 指令，在正常出口和异常出口各插入一条 monitorexit 指令。线程执行 monitorenter 时尝试获取对象的 monitor 锁，成功则进入临界区，失败则阻塞等待。执行 monitorexit 时释放锁并唤醒等待队列中的线程。

## 扩展知识 

对象头 Mark Word 

每个 Java 对象在内存中都有一个对象头，里面最重要的就是 Mark Word。它会根据锁的状态保存不同的信息。

# 32、Synchronized 修饰静态方法和修饰普通方法有什么区别？

核心区别就一句话：锁的对象不一样。

`synchronized` 修饰静态方法时，锁的是这个类的 Class 对象。不管你 new 了多少个实例，它们共用同一把锁，因为一个类的 Class 对象在 JVM 里只有一份。

`synchronized` 修饰普通实例方法时，锁的是 this，也就是当前调用这个方法的对象实例。每个对象实例都有自己独立的锁，A 对象和 B 对象互不影响。
```
public class Demo {
    // 锁的是 Demo.class
    public static synchronized void staticMethod() {
        // ...
    }
    
    // 锁的是 this
    public synchronized void instanceMethod() {
        // ...
    }
}

// 等价写法
public class Demo {
    public static void staticMethod() {
        synchronized (Demo.class) {  // 静态方法锁 Class 对象
            // ...
        }
    }
    
    public void instanceMethod() {
        synchronized (this) {  // 实例方法锁 this
            // ...
        }
    }
}
```

这就导致了一个关键差异：两个线程分别调用同一个对象的静态同步方法和实例同步方法，是不会互斥的，因为锁的压根不是同一个东西。

## 扩展知识

### 实际场景下的坑

很多人在写单例模式或者全局计数器的时候会踩坑。来看个例子：

```
public class Counter {
    private static int count = 0;

    // 错误写法：用实例锁保护静态变量
    public synchronized void increment() {
        count++;
    }
}
```

这段代码有问题。count 是静态变量，被所有实例共享，但 increment() 是实例方法，锁的是 this。如果有两个 Counter 对象 c1 和 c2，两个线程分别调用 c1.increment() 和 c2.increment()，它们锁的是不同对象，根本不互斥，count 就会出现并发问题。

正确写法是用静态同步方法，或者显式锁 Counter.class。
```
public class Counter {
    private static int count = 0;
    
    // 正确写法
    public static synchronized void increment() {
        count++;
    }
}
```

# 33、Java 中的 synchronized 轻量级锁是否会进行自旋？

轻量级锁 CAS 失败之后不会自旋，而是直接膨胀成重量级锁。网上很多文章包括《Java并发编程的艺术》都说轻量级锁会自旋，但翻看 HotSpot 源码会发现并非如此。

轻量级锁加锁流程是这样的：线程在栈帧中创建 Lock Record（锁记录），然后尝试用 CAS 把对象头的 Mark Word 替换为指向 Lock Record 的指针。CAS 成功就拿到锁直接返回；CAS 失败说明有竞争，直接走锁膨胀逻辑升级成重量级锁，中间没有任何自旋操作。

真正有自旋的地方是在重量级锁阶段。当线程竞争重量级锁失败时，会先自旋一段时间等待锁释放，而不是立刻阻塞。毕竟线程阻塞入队再唤醒的开销还是挺大的，如果持锁线程很快就释放了，自旋一下就能拿到锁，省去了上下文切换的成本。

## 总结：
无锁阶段：最初，多个线程可能并不需要同步访问共享资源，因此可能不存在显式的锁。这是性能最高的阶段，因为不存在锁的开销。

偏向锁阶段：当某个线程多次访问共享资源时，JVM 会认为这个线程将来还会继续访问这个资源，因此会使用偏向锁。偏向锁意味着被锁定的对象会标记上一个线程的ID，这样其他线程就无法获取这个锁，只有这个线程可以无竞争地访问资源。

轻量级锁阶段：如果某个线程尝试获取一个已经被偏向锁锁定的对象，那么就会进入轻量级锁阶段。此时，JVM 会使用 CAS 操作来尝试获取锁。如果 CAS 成功，那么这个线程就获得了锁；如果 CAS 失败，那么就会进入重量级锁阶段。

重量级锁阶段：当轻量级锁阶段的 CAS 操作失败时，就会升级为重量级锁。重量级锁意味着线程会进入阻塞状态，等待锁的释放。其他线程在获取重量级锁时，需要阻塞等待或进行上下文切换，这会导致性能下降。

# 34、Synchronized 能不能禁止指令重排序？

Synchronized 关键字并不能完全禁止指令的重排序，它能保证的是 synchronized 中对变量的读写操作不会重排序到 monitorenter 之前，也不会排序到 monitorexit 之后，但是 synchronized 修饰的代码块内部还是有可能发生重排序，不过由于 synchronized 能保证有序性，即多线程进入代码块是串行的，所以即使内部发生了重排序也不会影响程序的执行结果。如果要严格禁止指令的重排序需要用 volatile 关键字。

# 35、当 Java 的 synchronized 升级到重量级锁后，所有线程都释放锁了，此时它还是重量级锁吗？

要分两步来看。

当重量级锁释放之后（所有线程退出同步块），对象头并不会立即变成无锁状态，此时 mark word 仍然指向 ObjectMonitor，锁依旧处于膨胀（inflated）状态。

但是当 JVM 后台的 monitor deflation（锁收缩）机制运行后，空闲的 ObjectMonitor 会被回收，对象头会恢复为无锁状态。当 deflation 完成后，如果有新线程来加锁，会从轻量级锁重新开始，而不是直接走重量级锁流程。

很多人以为“锁释放 = 恢复无锁”，或者以为“一旦膨胀就永远是重量级锁”，这两种理解都不准确。

实际上：

- 释放锁 ≠ deflation。释放锁只是把 ObjectMonitor 的 owner 字段清空，对象头不变。
- deflation 是 JVM 后台独立执行的操作，会将闲置的 ObjectMonitor 回收，恢复对象头为无锁状态。
- deflation 之后，JVM 不会记住“这个对象曾经膨胀过”，新线程来加锁时会根据当前竞争情况重新判断。

# 36、什么是 Java 中的锁自适应自旋？

自适应自旋是 synchronized 重量级锁的一个优化手段：线程竞争锁失败时不会立刻阻塞，而是先自旋一会儿等锁释放。自旋的时间不是写死的，JVM 会根据上次自旋的结果动态调整。

具体逻辑是这样的：线程抢锁失败后，不是立刻挂起，而是原地空转几圈看看锁能不能释放。如果上次自旋很快就拿到锁了，JVM 认为这次自旋也很可能成功，就允许多转几圈；如果上次白转了半天最后还是阻塞了，JVM 就认为这锁可能竞争比较激烈，这次少转甚至不转，直接阻塞。

为什么要搞自旋？因为线程阻塞和唤醒的成本很高，要涉及用户态和内核态的切换。如果持锁线程很快就释放了，自旋一下就能拿到锁，省去了上下文切换的开销。但自旋也不是没代价，CPU 在空转，所以需要自适应机制来平衡。

# 37、Synchronized 和 ReentrantLock 有什么区别？

Synchronized 和 ReentrantLock 的区别：

1. **实现机制** 
Synchronized：是 Java 语言的关键字，是基于 JVM 层面实现的同步机制； 
ReentrantLock：是 `java.util.concurrent` 包下的一个类，基于 AQS 框架实现，通过自定义同步器来实现锁的获取和释放等操作；

2. **锁的获取和释放** 
Synchronized：隐式获取锁，当线程进入同步代码块或方法时，如果锁已被其他线程占用，那么该线程会进入阻塞状态，直到获取到锁为止，期间无法中断；当线程执行完同步代码块或方法后，会自动释放锁，不需要手动释放； 
ReentrantLock：需要程序显式的获取锁，提供了更灵活的获取锁的方式；需要手动调用 `unlock()` 方法来释放锁，如果忘记调用，可能会导致其他线程无法获取锁，造成死锁等问题；

3. **锁的公平性** 
Synchronized：是非公平锁，也就是说线程获取锁的顺序并不是按照请求锁的先后顺序，有可能后请求的线程先获取到锁； 
ReentrantLock：默认也是非公平锁，但可以通过构造函数传入 true 来创建公平锁，保证线程按照请求锁的先后顺序获取锁；

4. **锁的重入性** 
Synchronized：是可重入锁，同一个线程可以多次获取同一个锁，不会出现自己把自己锁死的情况；比如一个线程在执行一个同步方法时，该方法中又调用了另一个同步方法，此时线程可以直接获取锁继续执行； 
ReentrantLock：同样是可重入锁，并且在重入时会记录重入的次数，每次释放锁时会减少重入次数，只有当重入次数为 0 时才真正释放锁；

5. **性能** 
Synchronized：功能相对比较单一，主要用于实现基本的同步功能；早期版本性能相对较差，在 JDK1.6 及以后进行了很多优化，性能有了很大的提升； 
ReentrantLock：功能更加强大，提供了更多的方法和特性，比如可以实现读写锁、条件变量等功能，适用于更复杂的并发场景；


# 38、Volatile 与 Synchronized 的区别是什么？

volatile 和 synchronized 都能保证可见性，但 volatile 不保证原子性，synchronized 两者都保证。

volatile 只能修饰变量，作用是告诉 JVM 这个变量可能被多个线程同时访问，每次读都要从主内存拿最新值，每次写都要立刻刷回主内存。它不加锁，开销很小，但 `i++` 这种“读-改-写”的复合操作它保护不了，两个线程可能同时读到同一个值，各自加 1 后写回去，结果只加了 1。

synchronized 可以修饰方法或代码块，进入时加锁、退出时解锁。同一时刻只有一个线程能持有锁，其他线程只能排队等着。它能保证原子性，也能保证可见性，因为加锁时会清空工作内存从主内存重读，解锁时会把修改刷回主内存。代价是锁竞争会导致线程阻塞，性能开销比 volatile 大得多。

对比 volatile 和 synchronized 的核心区别： volatile 工作流程：

1. 线程 A 写 volatile 变量 → 立刻刷到主内存
2. 线程 B 读 volatile 变量 → 从主内存读最新值 特点：无锁，只保证可见性

synchronized 工作流程：

1. 线程 A 获取锁 → 清空工作内存，从主内存读
2. 线程 A 执行临界区代码
3. 线程 A 释放锁 → 把修改刷回主内存
4. 线程 B 等待获取… 特点：有锁，保证原子性 + 可见性

# 39、如何优化 Java 中的锁的使用？

锁优化的核心思路就两条：能不锁就不锁，非要锁就锁得越短越好。

1）缩小锁的粒度和持有时间 
把锁的范围收到最小，只在真正需要同步的那几行代码上加锁。比如一个方法里只有 3 行涉及共享变量，就别把整个方法都 `synchronized` 了，只锁那 3 行就够。

```
// 反例：锁整个方法
public synchronized void process() {
    doSomethingLocal();    // 这里压根不涉及共享变量
    updateSharedData();    // 只有这行需要同步
    doAnotherLocalThing(); // 这也不需要锁
}

// 正例：只锁必要的代码块
public void process() {
    doSomethingLocal();
    synchronized (this) {
        updateSharedData();
    }
    doAnotherLocalThing();
}
```

还有一招是把一把大锁拆成多把小锁。ConcurrentHashMap 就是典型，JDK 7 用了 16 个 Segment，每个 Segment 一把锁，16 个线程可以同时写不同的 Segment；JDK 8 更激进，直接锁到单个桶的粒度，并发度拉满。

2）读写分离 
读多写少的场景用 `ReentrantReadWriteLock`，读锁可以共享，10 个线程同时读没问题，只有写的时候才独占。像配置缓存这种场景，99% 是读操作，用读写锁性能比 `synchronized` 高一个量级。

3）干脆别用锁 
CAS 和原子类能搞定就不用锁。`AtomicInteger` 的 `incrementAndGet` 底层就是一条 CPU 的 cmpxchg 指令，没有线程挂起和唤醒的开销，QPS 能从几万飙到几十万。

```
// 用锁
private int count = 0;
public synchronized void increment() { count++; }

// 用原子类，性能高 10 倍不止
private AtomicInteger count = new AtomicInteger(0);
public void increment() { count.incrementAndGet(); }
```

还有就是用 ThreadLocal，让每个线程持有自己的副本，压根就没竞争了。SimpleDateFormat 线程不安全，每次 new 又太浪费，用 ThreadLocal 缓存一份就完美解决。

## 总结：
- 减少锁的持有时间
- 减少锁的粒度
- 选择合适的锁：比如对于读多写少的场景，可以选择读写锁
- 减少锁的使用：使用 CAS 和原子类代替加锁操作
- 避免访问共享资源，可以使用局部资源代替

# 40、你了解 Java 中的读写锁吗？

读写锁允许多个线程同时读取共享资源，但写操作时只能有一个线程独占。读读不互斥，读写互斥，写写也互斥。这种机制非常适合读多写少的场景，比如配置中心、缓存系统这类读操作占 90% 以上的业务。

Java 中的 `ReadWriteLock` 接口由 `ReentrantReadWriteLock` 实现，提供两种锁模式：

1. 读锁是共享锁，多个线程可以同时持有，前提是没有线程正在持有写锁
2. 写锁是独占锁，持有写锁时别的线程既拿不到写锁也拿不到读锁，保证写操作的原子性

读写锁的核心机制：

- 读锁获取：检查是否有写锁被持有，没有则可以获取，读锁计数 +1
- 写锁获取：检查是否有任何锁被持有，没有则可以获取，独占资源
- 读读并行：多个线程同时持有读锁，并发读取
- 读写互斥：有读锁时写锁要等待，有写锁时读锁也要等待


## 扩展知识 

为什么需要读写锁

用 `synchronized` 或者 `ReentrantLock` 这种独占锁来保护共享资源，所有操作都串行化了，读操作之间也得排队。但实际上读操作不会修改数据，多个线程同时读不会有线程安全问题。在读多写少的场景下，独占锁会严重拖累性能。

举个例子，一个配置中心每秒可能有 10 万次读请求，但配置更新可能一天才几次。如果用独占锁，每次读都要排队等锁，吞吐量直接崩掉。读写锁就是为了解决这个痛点，让读操作可以并行执行。

# 41、什么是 Java 内存模型（JMM）？

JMM 内存模型是 java 虚拟机定义的一种规范，用来描述多线程程序中变量在内存中存储和传递的规则。规范了什么时候从主内存中读取数据，什么时候把数据写入主内存。JMM 的核心目标是确保多线程环境下的可见性、原子性、有序性。主要有以下 6 部分：

- 主内存和工作内存
- 内存间的交互操作(8 种操作必须原子性)
- 对于 volatile 型变量的特殊规则
- 针对 long 和 double 型变量的特殊规则(long 和 double 的非原子协定)
- 原子性、可见性、有序性
- Happens-Before 原则(8 个)

### 主内存和工作内存

- 主内存：主内存是 Java 堆内存的一部分，所有的实例变量、静态变量和数组元素都存储在主内存中。
- 工作内存：每个线程都有自己的工作内存。工作内存存储了主内存中变量的副本，线程对变量的所有操作都在工作内存中进行，而不是直接在主内存中。

线程之间不能直接访问对方的工作内存中的变量，线程间变量的传递必须通过主内存来完成。

### 内存间的交互操作（8 种操作必须原子性）

Java 内存模型定义了八种操作，用于控制主内存和工作内存之间的交互，这些操作都是原子的：

1. lock（锁定）：把一个变量标识为一条线程独占的状态。
2. unlock（解锁）：把一个变量从独占状态中释放出来，释放后的变量才能被其他线程锁定。
3. read（读取）：从主内存中读取一个变量到工作内存中。
4. load（载入）：把 read 操作从主内存中得到的变量值放入工作内存的变量副本中。
5. use（使用）：把工作内存中的一个变量值传递给执行引擎。
6. assign（赋值）：把一个从执行引擎收到的值赋给工作内存中的变量。
7. store（存储）：把工作内存中的一个变量的值传送到主内存中。
8. write（写入）：把 store 操作从工作内存中得到的变量值放入主内存的变量中。

### 对于 volatile 型变量的特殊规则

- 可见性：对一个 volatile 变量的写操作会立即刷新到主内存中，任何线程对这个 volatile 变量的读操作都能立即看到最新的值。
- 禁止指令重排序：在对 volatile 变量进行读/写操作时，会插入内存屏障，禁止指令重排序。具体来说：
    - 对 volatile 变量的写操作不能与之前的读/写操作重排序。
    - 对 volatile 变量的读操作不能与之后的读/写操作重排序。

### 针对 long 和 double 型变量的特殊规则（long 和 double 的非原子协定）

- 非原子性：在一些平台上，对 64 位的 long 和 double 类型的变量的读/写操作是非原子的。这意味着读取一个 64 位变量时，可能只读取了其中的 32 位数据，从而导致读取到的值是不完整的。
- 解决方案：可以通过使用 volatile 关键字或者使用锁来保证对 long 和 double 类型变量的操作是原子的。

### 原子性、可见性、有序性

- 原子性：指一个操作是不可分割的，即使在多线程环境下，一个操作一旦开始，就不会被其他线程中断。
- 可见性：指一个线程对共享变量的修改，能够及时地被其他线程看到。volatile 关键字、锁和内存屏障可以保证可见性。
- 有序性：指程序按照代码顺序执行。Java 内存模型允许编译器和处理器对指令进行重排序，但通过 volatile 和锁可以保证必要的有序性。

### Happens-Before 原则（8 个）

Happens-Before 原则是 JMM 中定义的操作间的顺序规则，确保操作的有序性和可见性。具体包括以下八个规则：

1. 程序次序规则：一个线程中的每个操作，按照程序代码的顺序发生。
2. 监视器锁规则：一个解锁操作发生在同一个锁的随后的加锁操作之前。
3. volatile 变量规则：对一个 volatile 变量的写操作发生在对该变量的随后的读操作之前。
4. 线程启动规则：在一个线程中对另一个线程的 `Thread.start()` 调用发生在这个新线程的每一个操作之前。
5. 线程终止规则：一个线程中的所有操作都发生在另一个线程检测到这个线程已经终止（通过 `Thread.join()` 返回）之前。
6. 线程中断规则：对线程的中断操作（`Thread.interrupt()`）发生在被中断线程检测到中断事件（通过 `Thread.interrupted()` 或 `Thread.isInterrupted()`）之前。
7. 对象终结规则：一个对象的构造函数执行结束发生在这个对象的 `finalize()` 方法之前。
8. 传递性：如果操作 A Happens-Before 操作 B，操作 B Happens-Before 操作 C，那么操作 A Happens-Before 操作 C。

# 42、什么是 Java 中的原子性、可见性和有序性？

原子性、可见性、有序性是 Java 并发编程的三大核心特性，任何并发 bug 基本都能归到这三类里面。

原子性指一个操作要么全部执行完，要么压根没执行，中间不会被其他线程打断。比如 `i++` 这个操作看着像一行代码，实际上是读取、加 1、写回三个步骤，多线程环境下就可能出问题。

可见性指一个线程修改了共享变量，其他线程能立刻看到最新值。CPU 有自己的高速缓存，线程修改的值可能还躺在缓存里没刷回主内存，别的线程就读到了旧值。

有序性指程序执行顺序和代码写的顺序一致。编译器和 CPU 为了性能会对指令做重排序，单线程下没问题，多线程就可能出现诡异的 bug。

下面用一个经典的例子演示这三个问题是怎么搞出 bug 的：

```
public class Singleton {
    private static Singleton instance;

    public static Singleton getInstance() {
        if (instance == null) {        // 第一次检查
            synchronized (Singleton.class) {
                if (instance == null) { // 第二次检查
                    instance = new Singleton(); // 问题就出在这
                }
            }
        }
        return instance;
    }
}
```

这段双重检查锁定看起来没毛病，但 `instance = new Singleton()` 这行代码实际上分三步：分配内存空间、初始化对象、把引用指向内存地址。CPU 可能把第 2 步和第 3 步重排序，导致另一个线程拿到一个还没初始化完的对象，直接空指针。解决办法就是给 instance 加上 volatile。

| 特性  | 定义          | 破坏原因        | 解决方案                       |
| --- | ----------- | ----------- | -------------------------- |
| 原子性 | 操作不可分割      | 多线程切换导致中间状态 | synchronized、原子类           |
| 可见性 | 修改对其他线程立即可见 | CPU 缓存不同步   | volatile、synchronized      |
| 有序性 | 代码执行顺序符合预期  | 指令重排序优化     | volatile、synchronized、内存屏障 |

# 43、什么是 Java 的 happens-before 规则？

happens-before 是 JMM 定义的一套规则，用来约束多线程环境下操作的可见性和顺序性。如果操作 A happens-before 操作 B，那么 A 的执行结果对 B 一定可见，且 A 的执行顺序在 B 之前。

JMM 允许编译器和 CPU 做指令重排序来优化性能，但重排序不能破坏 happens-before 关系。开发者只要遵守 happens-before 规则，就不用关心底层到底怎么重排，JVM 会保证正确性。

核心规则一共 8 条： 

1）程序顺序规则：同一个线程内，前面的操作 happens-before 后面的操作。单线程里代码按写的顺序执行，这是最基础的规则。 

2）监视器锁规则：对一个锁的 unlock 操作 happens-before 后续对同一个锁的 lock 操作。释放锁之前的所有修改，加锁后的线程都能看到。 

3）volatile 规则：对 volatile 变量的写操作 happens-before 后续对这个变量的读操作。写入 volatile 的值，其他线程读的时候一定能看到最新的。 

4）线程启动规则：`Thread.start()` 调用 happens-before 被启动线程里的所有操作。主线程在 `start()` 之前做的事情，新线程都能看到。 

5）线程终止规则：线程里的所有操作 happens-before 其他线程调用该线程的 `join()` 返回。`join()` 返回后，能看到被等待线程的所有执行结果。 

6）线程中断规则：`interrupt()` 调用 happens-before 被中断线程检测到中断事件。调用 `interrupt()` 之前的操作，被中断线程通过 `isInterrupted()` 检测到中断后都能看到。 

7）对象终结规则：对象构造函数执行完毕 happens-before `finalize()` 方法的开始。构造器里设置的字段值，`finalize()` 里一定能看到。 

8）传递性规则：如果 A happens-before B，B happens-before C，那么 A happens-before C。这条规则让 happens-before 关系可以传递推导。

下面这个例子展示了 volatile 规则和传递性的配合使用：

```
public class HappensBeforeDemo {
    private int x = 0;
    private volatile boolean flag = false;

    // 线程 A 执行
    public void writer() {
        x = 42;        // 1
        flag = true;    // 2 对 volatile 变量的写
    }

    // 线程 B 执行
    public void reader() {
        if (flag) {     // 3 对 volatile 变量的读
            int r = x;  // 4 这里 r 一定是 42
        }
    }
}
```

这里的推导链是：操作 1 happens-before 操作 2（程序顺序规则），操作 2 happens-before 操作 3（volatile 规则），操作 3 happens-before 操作 4（程序顺序规则），所以操作 1 happens-before 操作 4（传递性），线程 B 读 x 一定能看到 42。

# 44、什么是 Java 中的指令重排？

指令重排是编译器和处理器，为了优化性能，对指令执行顺序进行调整的过程。

多线程环境下，指令重排序可能会导致一些不一致问题，Java 提供了内存模型和一些机制（volatile、Synchronized）来限制这种行为。

double check lock 单例模式，使用 volatile 禁止指令重排序，保证了一个线程不会读取到没有初始化完成的对象。 new 一个对象一般是分为三条指令：申请内存赋默认值、初始化、将实例变量指向对象； 如果发生指令重排序，变成申请内存赋默认值、将实例变量指向对象、初始化。那么另一个线程可能拿到还没有初始化完成的对象。

如何避免： volatile + Synchronized + 遵循 happens-before 原则

指令重排发生在三个层面： 
1）编译器重排：Java 编译器在生成字节码时，会根据优化策略调整代码顺序。比如把两条不相关的赋值语句调换位置，让寄存器分配更高效。
2）CPU 重排：现代 CPU 都是乱序执行的，内部有多条流水线并行处理指令。没有数据依赖的指令会被并行执行，完成后再按原始顺序提交结果。 
3）内存系统重排：CPU 有 store buffer 和 invalidate queue，写操作可能先进 buffer 再刷到缓存，读操作可能从 queue 里拿到旧数据。从其他 CPU 视角，内存操作的顺序和实际执行的顺序不一样。
## 扩展知识：

内存屏障 JVM 用内存屏障来阻止特定类型的重排序。内存屏障是 CPU 指令，强制刷新缓存或者阻止指令越过屏障。 一共四种屏障：

|屏障类型|作用|插入时机|
|---|---|---|
|LoadLoad|禁止读操作重排到屏障后面的读之前|volatile 读之后|
|LoadStore|禁止读操作重排到屏障后面的写之前|volatile 读之后|
|StoreStore|禁止写操作重排到屏障后面的写之前|volatile 写之前|
|StoreLoad|禁止写操作重排到屏障后面的读之前|volatile 写之后|

StoreLoad 是最重的屏障，大部分 CPU 上执行这条指令要刷新 store buffer，开销最大。x86 架构只需要 StoreLoad 屏障，因为 x86 本身是强一致性模型；ARM 和 POWER 需要插入更多屏障。

volatile 写操作的屏障插入：

1. 写 volatile 变量之前，插入 StoreStore 屏障，保证前面的普通写操作先完成。
2. 写 volatile 变量之后，插入 StoreLoad 屏障，保证 volatile 写对后续的 volatile 读可见。

volatile 读操作的屏障插入：

1. 读 volatile 变量之后，插入 LoadLoad 屏障，保证 volatile 读在后续普通读之前。
2. 读 volatile 变量之后，插入 LoadStore 屏障，保证 volatile 读在后续普通写之前。

# 45、Java 中的 final 关键字是否能保证变量的可见性？

不可以。

你可能看到一些答案说可以保证可见性，那跟我们平时说的可见性不是一回事。

我们常说的可见性是指一个线程改了共享变量，另一个线程能立马看到最新值，`volatile` 才能干这事，`final` 干不了。

那 final 能保证啥呢？它保证的是：final 字段在构造方法里初始化完成后，只要构造期间没把 this 引用泄露出去，其他线程拿到对象引用时就一定能看到 final 字段的正确值。

普通字段就没这待遇了，构造函数里的操作可能被重排序到构造函数外面，别的线程拿到对象时，字段值可能还没写进去。

看段代码就清楚了：

```
public class YesFinalTest {
    final int a;
    int b;
    static YesFinalTest testObj;

    public YesFinalTest () {
        a = 1;
        b = 2;
    }

    public static void newTestObj () { // 线程 A 调用
        testObj = new YesFinalTest();
    }

    public static void getTestObj () { // 线程 B 调用
        YesFinalTest object = testObj;
        int a = object.a; // 这里读到的肯定是 1
        int b = object.b; // 这里读到的可能是 0
    }
}
```

线程 B 读 a 肯定是 1，但读 b 有可能是 0。因为 b 的赋值操作可能被重排序到 `testObj = new YesFinalTest()` 之后，线程 B 拿到 `testObj` 引用时 b 还没来得及写入。

JVM 通过内存屏障来保证 final 的语义。

# 46、为什么在 Java 中需要使用 ThreadLocal？

ThreadLocal 解决的核心问题是线程隔离：让每个线程都有自己独立的变量副本，各玩各的，不需要加锁也不会有竞争。

跟传统的 synchronized、Lock 相比，ThreadLocal 走的是完全不同的思路。加锁是让多个线程排队访问同一份数据，ThreadLocal 是让每个线程都有自己的一份数据，压根不存在共享。没有共享就没有竞争，没有竞争就不用加锁，性能自然就上去了。

另一个很实用的场景是上下文传递。代码层级很深的时候，比如 Controller → Service → DAO 这种调用链，如果需要在每一层都用到用户 ID、事务对象这些东西，一层层传参写起来很烦。用 ThreadLocal 存一下，哪层需要就直接 get，代码干净很多。

ThreadLocal可以给一个初始值，而每个线程都会获得这个初始化值的一个副本，这样才能保证不同的线程都有一份拷贝。ThreadLocal不是用于解决共享变量的问题的，不是为了协调线程同步而存在，而是为了方便每个线程处理自己的状态而引入的一个机制。

# 47、Java 中的 ThreadLocal 是如何实现线程资源隔离的？

ThreadLocal 实现线程隔离的关键在于：数据不是存在 ThreadLocal 对象里，而是存在每个 Thread 对象自己的 Map 里。 每个 Thread 对象内部有一个 threadLocals 字段，类型是 ThreadLocalMap。当你调用 threadLocal.get() 的时候，它先拿到当前线程的 ThreadLocalMap，再用 ThreadLocal 对象自身作为 key 去查。所以同一个 ThreadLocal 对象，线程 A 调用 get 查的是 A 的 Map，线程 B 调用 get 查的是 B 的 Map，各找各的，自然就隔离了。

每一个线程都有自己的ThreadLocalMap，设置值是设置到自己的map里面， 取的话也是从自己的map里面取，从而实现了线程隔离。

ThreadLocal原理： ThreadLocalMap里面有个Entry数组，Entry的key是ThreadLocal对象，key是通过弱引用指向ThreadLocal对象的，value是设置的值。

get方法： get方法会先获取当前线程，然后得到当前线程的ThreadLocalMap，然后将当前的ThreadLocal对象作为key从map里面拿到Entry，如果找到的话，直接返回这个entry中的value； 没有找到的话，就会调用初始化方法，返回初始值。

getEntry方法: key是传进来的ThreadLocal对象 通过key计算一个hash值，然后和hashmap一样，模上数组的长度-1，得到一个下标，如果这个下标对应的entry的key正好是要找的ThreadLocal对象的话，就表示命中了直接返回； 没有命中的话，就从当前下标位置，顺序的遍历entry数组去找，找到就返回，找不到就返回null，也就是所谓开放式寻址法。

set方法： 根据key算一个hash值，模上数组的长度-1，得到一个下标， 然后从这个下标对应的entry元素开始，顺序遍历整个entry数组，检查这个下标是不是已经有元素了，如果有的话，对比一下是不是要寻找的entry，如果是的话，直接更新entry对应的value；如果不是的话，就继续往下找， 如果找到一个null值了，说明entry还不存在，就创建一个新的entry。

# 48、为什么 Java 中的 ThreadLocal 对 key 的引用为弱引用？（困难）

Entry 的 key（ThreadLocal）设计成弱引用，是为了避免 ThreadLocal 对象本身无法被 GC 回收，降低内存泄漏风险，尤其在线程池长存活线程场景。

详细解释：

1. 如果是**强引用**：业务代码不再持有 `ThreadLocal` 引用了，但线程里的 `ThreadLocalMap.Entry` 还强引用这个 `ThreadLocal`，只要线程不销毁，`ThreadLocal` 对象就永远不能被回收。线程池里线程长期存活，很容易堆积大量无法回收的 `ThreadLocal`。
2. 使用**弱引用**：当外部没有其他强引用指向 `ThreadLocal` 对象时，GC 发现它只有 Entry 里这一条弱引用，就可以把 `ThreadLocal`（key）回收掉。
3. 注意边界：
    - 弱引用只保护 **key（ThreadLocal）**，**value 仍然是强引用**；
    - key 被回收之后，Entry 变成 `key == null` 的 “脏 Entry”，JVM 在后续 `set` / `get` 时会尝试清理这类脏 entry；
    - 依然存在内存泄漏风险：如果线程一直存活，value 不会自动清除，规范做法是用完调用 `threadLocal.remove()`。

# 49、Java 中使用 ThreadLocal 的最佳实践是什么？

ThreadLocal 的最佳实践可以总结为四个字：用完就清。

1. 声明成 static final，避免每次 new 一个 ThreadLocal 对象。一个 ThreadLocal 实例对应一个线程变量就够了，没必要搞多个实例
2. 用 withInitial 设置默认值，防止 get 的时候拿到 null
3. 业务逻辑执行完必须调 remove，尤其是在 Web 项目里。Tomcat 的工作线程是复用的，不 remove 的话下一个请求可能拿到上一个请求的数据
4. 能用方法参数传递的上下文信息，就别用 ThreadLocal。ThreadLocal 本质是隐式传参，滥用会让代码难以追踪和调试

```
// 推荐写法
private static final ThreadLocal<UserContext> USER_CONTEXT = 
    ThreadLocal.withInitial(UserContext::new);

public void handleRequest() {
    try {
        USER_CONTEXT.set(getCurrentUser());
        // 业务逻辑
        doSomething();
    } finally {
        USER_CONTEXT.remove();  // 必须清理
    }
}

```

# 50、Java 中的 InheritableThreadLocal 是什么？

InheritableThreadLocal 是 ThreadLocal 的子类，解决的是父子线程之间值传递的问题。普通 ThreadLocal 每个线程的数据是完全隔离的，父线程设置的值子线程拿不到。InheritableThreadLocal 在创建子线程时会把父线程的值拷贝一份给子线程。

```
private static final InheritableThreadLocal<String> TRACE_ID = new InheritableThreadLocal<>();

public static void main(String[] args) {
    TRACE_ID.set("trace-123");

    new Thread(() -> {
        // 子线程能拿到父线程设置的值
        System.out.println(TRACE_ID.get()); // 输出：trace-123
    }).start();
}
```

工作机制是这样的：Thread 类里除了 threadLocals 还有个 inheritableThreadLocals 字段。创建子线程时，构造函数会检查父线程的 inheritableThreadLocals 是否有值，有的话就遍历复制到子线程的 inheritableThreadLocals 里。这个拷贝只发生在 new Thread 的时候，之后父线程再怎么改，子线程都不受影响。

# 51、ThreadLocal 的缺点？

1、内存泄漏是最常见的坑。ThreadLocalMap 的 key 是 WeakReference 包装的 ThreadLocal 对象，value 是强引用。当外部的 ThreadLocal 引用被置为 null 后，key 会被 GC 回收变成 null，但 value 还在，这块内存就泄漏了。线程池里线程会被复用，生命周期很长，泄漏的 value 一直堆积，最终可能 OOM。

正确的做法是用完后手动调用 `remove()` 方法：

```
private static final ThreadLocal<User> userHolder = new ThreadLocal<>();

public void process() {
    try {
        userHolder.set(getCurrentUser());
        // 业务逻辑
        doSomething();
    } finally {
        userHolder.remove(); // 必须清理
    }
}
```

2、使用线性探测法解决 hash 冲突，效率低：ThreadLocalMap 解决哈希冲突用的是开放寻址法中的线性探测，就是发现槽位被占了就往后一个一个找空位。假设连续冲突 10 次，就得遍历 10 个槽位才能插入。

3、get 和 set 方法，会删除无用的 entry，如果无用的 entry 很多的话，影响效率：ThreadLocal 在 get、set、remove 操作时会顺带清理 key 为 null 的过期 Entry，这叫探测式清理和启发式清理。问题是清理的时机和数量不可控，万一某次 get 碰上了大量过期 Entry，这次调用就会比平时慢很多，对于延迟敏感的业务可能产生毛刺。
## 面试官追问

提问：ThreadLocalMap 的 key 为什么要用弱引用？用强引用会怎样？ 
回答：用强引用的话，即使外部把 ThreadLocal 变量置为 null，ThreadLocalMap 里还持有强引用，ThreadLocal 对象永远不会被回收。用弱引用至少能保证 ThreadLocal 对象本身可以被回收，只是 value 还在，泄漏的范围小一些。弱引用是一种折中方案，不是完美解决方案，最终还是得靠 `remove()` 来彻底清理。

提问：为什么 InheritableThreadLocal 在线程池场景下会失效？ 
回答：InheritableThreadLocal 的值传递发生在 Thread 构造函数里，子线程创建时从父线程拷贝数据。线程池的线程是提前创建好的，执行任务时线程已经存在了，不会再触发构造函数的拷贝逻辑。所以任务提交时的上下文传不进去，拿到的还是线程创建时那个早就过时的值。

# 52、为什么 Netty 不使用 ThreadLocal 而是自定义了一个 FastThreadLocal？（VIP）




# 53、什么是 Java 的 TransmittableThreadLocal？



# 54、Java 中 Thread.sleep 和 Thread.yield 的区别？

sleep 和 yield 都能让当前线程暂停执行，但机制完全不同。

`Thread.sleep()` 会让线程进入 `TIMED_WAITING` 状态，老实实睡指定的毫秒数。在睡眠期间线程不会占用 CPU 时间片，就像设了个闹钟，时间一到再醒来重新竞争 CPU。睡眠时间受操作系统定时器精度影响，可能有几毫秒的误差。

`Thread.yield()` 则只是“客气一下”，告诉调度器我愿意让出当前的 CPU 时间片。调用后线程依然是 `RUNNABLE` 状态，压根没阻塞。调度器会尝试把时间片给同优先级的其他线程，但如果没有合适的线程，当前线程可能立马又继续跑。yield 只是个提示，操作系统完全可以选择忽略。

两者最直观的区别在于线程状态变化：

1. sleep 调用后，线程从 RUNNABLE 变成 TIMED_WAITING，时间到了再回到 RUNNABLE 等待调度
2. yield 调用后，线程始终保持 RUNNABLE 状态，只是主动放弃当前时间片

## 扩展知识：
### 与 wait 和 park 的对比

|方法|所属类|释放锁|状态|唤醒方式|
|---|---|---|---|---|
|sleep|Thread|不释放|TIMED_WAITING|时间到或 interrupt|
|yield|Thread|不释放|RUNNABLE|自动继续|
|wait|Object|释放|WAITING/TIMED_WAITING|notify 或时间到|
|park|LockSupport|不释放|WAITING/TIMED_WAITING|unpark 或 interrupt|

一个常见的坑是以为 sleep 会释放锁，其实不会。线程拿着锁睡着了，别的线程就得干等着。想睡觉又想释放锁，得用 wait。

# 55、Java 中 Thread.sleep (0) 的作用是什么？

Thread.sleep(0) 不是让线程真的“睡”一下，它的作用是触发操作系统的线程调度。调用之后，当前线程会从运行态变成就绪态，主动把 CPU 让出来，给同优先级或更高优先级的线程一个执行机会。

这个机制在 JVM 层面会触发一次 safepoint，操作系统层面则会重新评估哪些线程应该获得 CPU 时间片。

典型使用场景是大循环中避免 CPU 被长期霸占：

```
for (int i = 0; i < 10000000; i++) {
    // 处理业务逻辑
    processItem(i);

    // 每处理 1000 条，主动让出 CPU，给其他线程执行机会
    if (i % 1000 == 0) {
        Thread.sleep(0);
    }
}
```

调用 `Thread.sleep(0)` 时，线程从 RUNNING 状态变为 READY 状态，让出 CPU 时间片，操作系统调度器重新调度，可能当前线程继续获得 CPU，也可能其他线程获得 CPU。

# 56、Java 中的 wait、notify 和 notifyAll 方法有什么作用？

这三个方法定义在 Object 类中，用于线程间的等待-通知协作，必须在 synchronized 同步块中使用。 `wait()` 让当前线程进入等待状态，同时释放持有的锁，直到被其他线程唤醒或等待超时。 `notify()` 唤醒一个正在等待该对象锁的线程，在 HotSpot 实现中是按 FIFO 顺序唤醒。 `notifyAll()` 唤醒所有等待该对象锁的线程，让它们竞争锁。

线程 A 调用 `wait()` 后释放锁并进入 WaitSet 等待队列，线程 B 获取锁执行业务逻辑，线程 B 调用 `notify()` 将线程 A 从 WaitSet 移到 EntryList，线程 B 释放锁，线程 A 重新竞争锁后继续执行。

## 扩展知识

ObjectMonitor 底层机制 

每个 Java 对象都关联一个 ObjectMonitor，里面有两个重要的队列： 
1）EntryList：存放等待获取锁的线程 
2）WaitSet：存放调用 wait() 后等待被唤醒的线程 调用 wait() 时线程会被放入 WaitSet，调用 notify() 时会从 WaitSet 取出一个线程放到 EntryList 去竞争锁。

# 57、Java 中什么情况会导致死锁？如何避免？

死锁就是两个或多个线程互相持有对方需要的锁，谁都不肯放手，结果全卡住了。
发生死锁必须同时满足四个条件： 
1）互斥：资源同一时刻只能被一个线程占用 
2）持有并等待：线程拿着一个锁的同时，还想要另一个锁 
3）不可剥夺：线程拿到的锁不能被强行抢走 
4）循环等待：线程之间形成环形的锁依赖链

避免/降低死锁的常用方法 
1）固定加锁顺序：所有线程都按照 A→B→C 的顺序获取锁，就不会形成环路。上面的例子如果线程 2 也改成先拿 A 再拿 B，死锁就消失了。 
2）使用 tryLock 超时机制：ReentrantLock 的 tryLock(timeout) 尝试获取锁，超时就放弃，避免无限等待。 
3）缩小锁的粒度：锁的范围越小，持有时间越短，发生死锁的概率越低。 
4）避免嵌套锁：能用一把锁搞定就别用两把，嵌套越深越容易出问题。

Java 程序产生了死锁怎么排查？

1. jstack 是 Java 的一个命令行工具，用于生成 Java 虚拟机当前时刻的线程快照（Thread Dump）。

操作步骤：

1. 使用 jps 或 ps -ef | grep java 命令找到 Java 进程的 ID（PID）。
2. 执行 jstack [pid] 命令，其中 [pid] 是 Java 进程的 ID。
3. 分析 jstack 的输出。如果存在死锁，jstack 会在输出的末尾部分显示死锁相关的信息，包括哪些线程涉及以及它们正在等待哪些锁。

# 58、Java 中 volatile 关键字的作用是什么？

volatile 的核心作用就两个：可见性和禁止指令重排。 

1）可见性：一个线程改了 volatile 变量，其他线程立马能看到最新值。没有 volatile 的话，线程各自在自己的 CPU 缓存里操作，改了也不一定同步到主内存，别的线程可能永远读到的都是旧值。

2）禁止指令重排：编译器和 CPU 为了性能会重排指令，单线程没问题，多线程就可能出问题。volatile 通过内存屏障把重排限制住，写操作前插 StoreStore 屏障，读操作后插 LoadLoad 屏障，保证代码执行顺序符合预期。

来看个可见性的经典坑：

```
private static boolean flag = false;

public static void main(String[] args) {
    new Thread(() -> {
        while (!flag) {
            // 空转
        }
        System.out.println("Thread terminated.");
    }).start();

    Thread.sleep(1000);
    flag = true; // 没有 volatile，这个改变对其他线程不可见
}
```

上面代码，子线程可能永远不会退出循环。因为子线程把 flag 缓存到自己的工作内存里了，主线程改了 flag，子线程压根不知道。加上 volatile 后，每次读 flag 都从主内存拿，改了立马能看到。

volatile 的底层实现 volatile 在 JVM 层面是通过内存屏障来实现的。编译器和处理器为了优化性能，可能会对指令重排序，内存屏障就是一道“栅栏”，阻止屏障两侧的指令跨越屏障重排。

对 volatile 变量的操作会插入以下屏障： 
1）写 volatile 变量之前，插入 StoreStore 屏障，保证前面的普通写操作先完成。 
2）写 volatile 变量之后，插入 StoreLoad 屏障，保证 volatile 写对后续的 volatile 读可见。 
3）读 volatile 变量之后，插入 LoadLoad 屏障，保证 volatile 读在后续普通读之前。
4）读 volatile 变量之后，插入 LoadStore 屏障，保证 volatile 读在后续普通写之前。

在 x86 架构上，StoreStore、LoadLoad、LoadStore 这三个屏障是空操作，因为 x86 的内存模型本身就保证了这些顺序。只有 StoreLoad 屏障需要一条 lock 前缀指令来实现，它会锁住内存总线或使用缓存锁。

# 59、什么是 Java 中的 ABA 问题？

ABA 问题是 CAS 操作的一个经典坑：线程读到变量值是 A，准备用 CAS 更新的时候，发现值还是 A，就以为没人动过。但实际上可能被别的线程改成 B 又改回 A 了，中间状态完全丢失。

因为 CAS 的本质是"比较并交换"，它只看当前值和预期值是否相等，相等就更新，不相等就失败重试。它只比较"值"相不相等，不关心中间发生了什么。

版本号方案：AtomicStampedReference Java 提供了 AtomicStampedReference 来解决 ABA 问题，思路很简单：给值加个版本号，每次修改版本号加 1。CAS 不光比较值，还比较版本号，两个都对上才更新。

# 60、在 Java 中主线程如何知晓创建的子线程是否执行成功？

主线程想知道子线程是否执行成功，核心是拿到子线程的执行结果或者异常信息，常见 4 种方案：

1. **Thread.join()** 主线程调用 `join()` 阻塞等待子线程结束。子线程正常跑完代表执行成功；如果子线程内部抛出异常，需要子线程自己捕获，再通过共享变量把结果传给主线程。
2. **Callable + Future** 使用 `Callable` 创建带返回值的任务，通过 `Future.get()` 获取结果。任务正常完成返回结果，任务失败则抛出 `ExecutionException`，异常信息会被封装进去。`get()` 会阻塞直到任务执行完成。
3. **回调机制** 主线程把回调函数传给子线程，子线程执行完成后主动调用回调，回传执行结果。不会阻塞主线程，适合异步场景。
4. **CountDownLatch（JUC 工具类）** 子线程执行完毕调用 `countDown()`，主线程调用 `await()` 等待。该方式只能感知“任务完成”，无法直接拿到结果，想要区分成功/失败，需要配合共享变量一起使用。

# 61、Java 创建线程池有哪些方式？

Java 创建线程池主要有 3 种方式：

1. ThreadPoolExecutor 手动创建：直接 new ThreadPoolExecutor，7 个参数全部自己指定。这是阿里巴巴开发规范推荐的方式，因为你清楚地知道线程池的每个配置，出了问题好排查。
2. Executors 工厂类：一行代码搞定，比如 newFixedThreadPool、newCachedThreadPool。看着方便，但生产环境不推荐用，因为默认配置容易踩坑，后面细说。
3. ForkJoinPool：专门用来跑可以拆分的并行任务，内部用工作窃取算法，适合 CPU 密集型的递归计算场景。

ThreadPoolExecutor 7 个参数详解 手动创建线程池时，这 7 个参数必须搞清楚：

```
public ThreadPoolExecutor(
    int corePoolSize,          // 核心线程数，即使空闲也不会被回收
    int maximumPoolSize,       // 最大线程数，队列满了才会创建到这个数
    long keepAliveTime,       // 非核心线程的空闲存活时间
    TimeUnit unit,             // 时间单位
    BlockingQueue<Runnable> workQueue,  // 任务队列
    ThreadFactory threadFactory,        // 线程工厂，可以自定义线程名
    RejectedExecutionHandler handler    // 拒绝策略
)
```

任务提交后的执行流程是这样的：先看核心线程有没有空的，有就直接执行；核心线程都在忙，就往队列里放；队列放满了，创建新线程直到达到最大线程数；最大线程数也满了，触发拒绝策略。

# 62、Java 线程安全的集合有哪些？ 

Java 线程安全的集合主要分为两大类：早期同步集合和 JUC 并发集合。

早期同步集合代表是 Vector 和 Hashtable，它们几乎所有方法都加上了 synchronized 同步锁，实现简单，但锁粒度大、并发性能差，现在一般不推荐使用；另外还有`Collections.synchronizedList`、`synchronizedMap`这类工具包装得到的同步集合，同样是方法级加锁，性能一般。

JUC 并发集合是 Java 5 之后`java.util.concurrent`包下的，专门针对并发场景优化：

- `ConcurrentHashMap`：高频使用，JDK7 采用分段锁，JDK8 改为 CAS + 锁链表头节点，并发能力更好；
- `CopyOnWriteArrayList`、`CopyOnWriteArraySet`：写时复制机制，读取不加锁，适合读多写少场景；
- 并发有序集合：`ConcurrentSkipListMap`、`ConcurrentSkipListSet`；
- 阻塞队列：`ArrayBlockingQueue`、`LinkedBlockingQueue`、`PriorityBlockingQueue`、`SynchronousQueue`等，常用于生产者消费者模型、线程池任务队列。

# 63、多线程并发同步数据时（数据库的数据同步到数仓中）需要注意什么问题？

多线程并发同步数据到数仓，核心目标是数据一致性和正确性，同时还要把性能拉满。 三个关键问题必须解决：

1）**数据顺序错乱** 
Binlog 本身有严格的顺序，但多线程一并发就乱了。比如同一行数据先 UPDATE A 再 UPDATE B，线程调度一乱，B 先执行 A 后执行，最终数据就是错的。 解决思路是同一行数据的变更必须由同一个线程按顺序处理；一般按主键哈希分到固定的 Kafka 分区，每个分区只有一个消费线程，分片内天然有序。

2）**重复数据（重复消费）** 
链路里网络抖动、消费成功之后提交位点失败、重试机制，都会造成同一条 binlog 事件被多次处理，数仓里产生重复记录。 解决思路：做幂等写入。每条变更带唯一标识（GTID、binlog 位点、业务主键 + 版本号），下游用主键 upsert、去重表或者状态表记录已经处理成功的事件，保证重复执行结果不变。

3）**数据丢失** 
处理过程程序崩溃、位点提前提交、异常没有捕获，事件还没写入数仓就标记消费完成，造成数据丢了。 解决思路：保证 “先落地，再提交位点”；采用 checkpoint、事务两阶段提交，等数据成功写入数仓之后，再更新消费位点；同时增加监控、失败重试、死信队列兜底。