# 1、Java 中的序列化和反序列化是什么？

序列化就是把内存中的 Java 对象转成二进制字节流，这样才能存到硬盘或者通过网络发给别的机器。反序列化就是反过来，把字节流还原成 Java 对象。硬盘和网络只认 0 和 1，不认 Java 对象，所以必须有这么一层转换。

面试官最爱问的 3 个细节：

1. 怎么做：类必须实现 Serializable 接口，这玩意儿就是个许可证，没它 JDK 序列化机制压根不让你序列化
2. 怎么防：敏感字段比如密码，加个 transient 关键字，序列化的时候自动跳过
3. 怎么稳：显式定义 serialVersionUID，相当于给类打个版本戳，防止改了类结构后反序列化旧数据时报错

## 扩展知识 
### 为什么对象不能直接传输 
对象在 JVM 里是 "立体" 的，到处都是引用关系。比如某个字段指向内存地址 0x1234 处的另一个对象，这地址只在当前 JVM 有效，传到网络另一端，人家的 0x1234 地址上根本不是同一个东西。 序列化要干的活就是把这些引用关系 "压扁"，把整个对象图递归地转成一段自包含的字节序列。接收端拿到后，反序列化时在自己的堆上重建整个对象图，引用关系照样能还原回来。

### Serializable 接口的真相 
这接口是个空接口，一行代码都没有，纯粹就是个标记。JDK 序列化源码里有这么一段逻辑：除了 String、数组和枚举这几个特殊类型，其他对象要序列化必须实现 Serializable，否则直接抛 NotSerializableException。

### serialVersionUID 的作用

这行代码几乎每个实现 Serializable 的类都有。它的作用是在反序列化时校验类版本：序列化时把这个 ID 写进字节流，反序列化时比对当前类的 ID，不一致就抛 InvalidClassException。 ID 的具体数值不重要，1L 还是 IDEA 自动生成的一长串数字都行，关键是保持一致。如果你没显式定义，编译器会根据类的结构自动生成一个，但这带来一个坑：你只是加了个字段，自动生成的 ID 就变了，之前序列化的数据就废了。 所以最佳实践是：显式定义 serialVersionUID，改类结构时想清楚要不要兼容旧数据，要兼容就别改这个值。

### 静态变量不参与序列化 
序列化存的是对象的状态，静态变量属于类，不属于对象，所以不会被序列化。反序列化后静态变量的值取决于当前 JVM 里这个类的静态变量是什么值，跟序列化时的值没关系。

### JDK 序列化的问题 
JDK 自带的序列化虽然用起来简单，但生产环境很少直接用，主要有这几个硬伤：

1. 性能差：序列化后的字节流体积大，序列化 / 反序列化速度慢
2. 跨语言不友好：只有 Java 能读懂，和 Go、Python 这些语言没法直接互通 所以实际项目里，RPC 框架一般用 Protobuf、Hessian、Kryo 这类专门的序列化框架，性能更好、体积更小。JSON 序列化虽然性能一般，但可读性好，HTTP API 场景用得多。

| 序列化方式    | 优点        | 缺点           | 典型场景          |
| -------- | --------- | ------------ | ------------- |
| JDK 原生   | 使用简单      | 性能差、体积大      | 小项目、临时方案      |
| JSON     | 可读性好、跨语言  | 性能一般         | HTTP API、配置文件 |
| Protobuf | 性能好、体积小   | 需要写 proto 文件 | gRPC、高性能 RPC  |
| Hessian  | 性能较好、使用简单 | 跨语言支持有限      | Dubbo 默认序列化   |

## 面试官追问

提问：transient 和 static 修饰的字段都不会被序列化，它们有什么区别？
回答：本质不同。static 字段属于类，压根就不是对象状态的一部分，所以不存在“序列化不序列化”的问题，它就不在序列化的范畴内。transient 是专门告诉序列化机制“这个实例字段我不想存”，比如密码、缓存这类不适合持久化的数据。一个是“不归你管”，一个是“归你管但我不让你存”。

提问：如果父类没有实现 Serializable，子类实现了，序列化子类对象时父类的字段会怎样？
回答：父类字段不会被序列化。反序列化时，子类字段正常恢复，但父类字段会调用父类的无参构造器重新初始化。如果父类没有无参构造器，反序列化直接报错。所以如果需要父类字段也参与序列化，父类也得实现 Serializable。

提问：Externalizable 接口和 Serializable 有什么区别？
回答：Serializable 是自动序列化，JDK 帮你搞定所有字段。Externalizable 是手动挡，必须自己实现 writeExternal 和 readExternal 方法，一个字段一个字段地写出去、读进来。好处是完全可控，可以做定制优化；坏处是麻烦，漏写一个字段就丢数据。性能要求高的场景可以考虑，一般业务代码用 Serializable 就够了。

提问：为什么说反序列化是 Java 安全漏洞的重灾区？
回答：反序列化会触发对象的构造过程，如果恶意构造的字节流能让某些类的特定方法被执行，就可能造成远程代码执行。典型的就是利用 Commons-Collections、Fastjson 这些库里的 gadget chain，攻击者只要找到一条能从反序列化入口通往危险方法的调用链，就能在服务器上执行任意代码。防御手段包括：升级有漏洞的依赖库、配置反序列化白名单、用 JSON 替代 Java 原生序列化。



# 2、Java 中 Exception 和 Error 有什么区别？
Exception 和 Error 都是 Throwable 类的直接子类，只有继承了 Throwable 的对象才能被 throw 和 catch。

核心区别在于：

1. Exception 代表程序运行过程中可以预料、可以恢复的异常情况，属于业务逻辑范畴，应该也能够被合理处理，比如 NullPointerException、IOException 等
2. Error 代表 JVM 本身或者系统环境的严重错误，程序通常无法恢复，出现后往往意味着进程需要终止或重启，比如 OutOfMemoryError（内存耗尽）、StackOverflowError（栈溢出） 等

简单说，Exception 是可以被处理的程序异常，Error 是系统级的不可恢复错误。

Exception 又分为 Checked Exception 和 Unchecked Exception：

1. Checked Exception：继承自 Exception 但不继承 RuntimeException，编译时必须显式处理，要么 try-catch 要么 throws 声明抛出，比如 IOException、SQLException
2. Unchecked Exception：继承自 RuntimeException，不需要显式捕获，运行时才抛出，比如 NullPointerException、IndexOutOfBoundsException
![[Pasted image 20261204091434.png]]

## 面试官追问

提问：为什么说 Error 不应该被捕获？你在什么场景下会考虑捕获 Error？ 
回答：Error 代表的是 JVM 或系统层面的严重问题，比如 OutOfMemoryError、StackOverflowError，这时候 JVM 的状态已经不可靠了，即使捕获了也做不了什么有意义的恢复操作。不过在一些特殊场景下会考虑捕获，比如在做框架开发时，为了保证主线程不挂掉，可能会 catch Throwable 然后记录日志；又比如在做内存敏感的批处理任务时，捕获 OutOfMemoryError 后可以清理部分缓存、释放资源，尝试让后续任务能继续跑。

提问：Checked Exception 和 Unchecked Exception 的设计初衷是什么？你更倾向用哪种？ 
回答：Checked Exception 的设计初衷是强制调用方处理可能出现的异常，比如 IO 操作、数据库操作，编译器会逼着你要么 try-catch 要么 throws。Unchecked Exception 通常是编程错误导致的，比如空指针、数组越界，这种让程序员自己保证代码正确性，不需要编译器强制检查。 实际项目中更倾向用 Unchecked Exception，因为 Checked Exception 会导致异常声明满天飞，代码可读性变差。Spring、Hibernate 这些框架也都把 Checked Exception 包装成 Unchecked Exception 抛出。

提问：try-catch 对性能的影响有多大？什么情况下需要关注这个问题？ 
回答：try-catch 本身的性能开销几乎可以忽略，JIT 编译器会优化掉没有异常抛出时的开销。真正影响性能的是异常的抛出和捕获过程，因为每次 new 一个异常对象都要对当前调用栈做一次快照，这个操作比较重。如果在热点代码里频繁抛异常，比如在循环里用异常来控制流程，QPS 高的时候性能影响就很明显了。正常业务逻辑里偶尔抛个异常完全不用担心。


# 3、什么是 Java 的多态特性？

简单说就一句话：父类引用指向子类对象，调用同一个方法时，会执行子类自己的实现。

底层原理一句话记住：编译看左边 Animal，运行看右边实际对象类型，底层是通过虚方法表 vtable 动态绑定找到真正要执行的方法。

多态的三个必要条件： 
1）要有继承或实现关系，子类继承父类或类实现接口 
2）子类要重写 override 父类的方法 
3）父类引用指向子类对象，也叫向上转型

多态的作用： 
1）解耦：调用方只依赖抽象父类或接口，不依赖具体实现 
2）可扩展：新增一个子类，完全不需要改原有代码

```
class Person {
   void work() {
       System.out.println("工作");
   }
}

class Student extends Person {
   @Override
   void work() {
       System.out.println("上学");
   }
}

public class Test {
   public static void main(String[] args) {
       Person person = new Student();
       person.work(); // 输出 "上学"
   }
}
```


编译时多态和运行时多态
编译时多态和运行时多态是面向对象编程中多态性的两种实现方式，它们分别在不同的阶段决定方法的绑定。

|类型|别名|实现方式|绑定时机|
|---|---|---|---|
|编译时多态|静态多态|方法重载 Overloading|编译期|
|运行时多态|动态多态|方法重写 Overriding|运行期|

编译时多态

编译时多态也叫静态多态，是在编译阶段确定方法的调用，主要通过方法重载实现。 方法重载是指在同一个类中定义多个方法，这些方法的名称相同但参数列表不同，包括参数的类型或数量不同。Java 编译器在编译时会根据方法调用时传入的参数类型和数量，决定调用哪一个重载方法。

运行时多态

运行时多态也叫动态多态，是在运行时确定方法的调用，通过方法重写实现。 方法重写是子类重写父类的一个或多个方法。通过父类引用调用方法时，实际执行的是子类重写后的方法。这种多态性是在运行时根据对象的实际类型决定的。

## 面试官追问

提问：重载和重写的核心区别是什么？
回答：重载发生在同一个类里，方法名相同但参数不同，编译期就定死了调用哪个方法；重写发生在父子类之间，方法签名完全一样，运行期才根据对象的实际类型决定调用哪个版本。一个是编译期绑定，一个是运行期绑定，这是本质区别。

提问：为什么 Java 不支持返回值类型不同的方法重载？
回答：因为编译器没法仅凭返回值类型来判断该调用哪个方法。比如你写 `obj.display()`，不接收返回值，编译器完全不知道你想调用返回 int 的还是返回 String 的。参数列表是调用时必须提供的，所以能用来区分；返回值是调用后才产生的，没法作为区分依据。

提问：多态场景下，子类的成员变量会被父类引用访问到吗？
回答：访问不到。多态只对方法有效，对成员变量不起作用。通过父类引用访问成员变量，拿到的永远是父类定义的那个变量，跟实际对象类型没关系。这叫变量的静态绑定，编译期就确定了。

提问：静态方法能被重写吗？
回答：不能。静态方法属于类本身，不属于对象实例，所以不参与多态。如果子类定义了一个和父类签名一样的静态方法，这叫方法隐藏 method hiding，不是重写。通过父类引用调用静态方法，永远执行的是父类的版本，跟实际对象是什么类型没关系。



# 4、你认为 Java 的优势是什么？

Java 的优势可以用四个词概括：跨平台、自动内存管理、生态强大、工程化友好。 
1）跨平台是 Java 最经典的卖点，「Write once, Run anywhere」。代码编译成字节码后，JVM 负责翻译成不同操作系统的机器指令。同一套代码在 Windows 上开发，直接扔到 Linux 服务器跑，不用改一行。 
2）Java 自带垃圾回收机制（GC）。不像 C++ 那样需要程序员手动申请和释放内存（容易忘记释放导致内存泄漏，或者误释放导致崩了）。Java 会自动在后台帮你扫内存垃圾，程序员只需要专注于业务逻辑，开发效率高多了。 
3）Java 的生态圈太庞大了。不管你想做什么功能，基本上都能找到现成的、成熟的开源库（比如 Spring 全家桶）。这就像搭积木，别人把积木块都造好了，我拿来拼就行，不用重复造轮子。 
4）工程化友好指的是 Java 的强类型、面向对象封装、继承、多态这些特性，代码结构清晰，适合几百人协作的大型项目。

Java 的劣势

当然 Java 也有短板：

1. 启动慢。JVM 加载类、JIT 编译都要时间，一个 Spring Boot 应用启动要十几秒。Serverless 场景下这是硬伤，AWS Lambda 冷启动慢得让人难受。
2. 内存占用高。JVM 本身就要几百 MB，再加上堆内存，一个简单应用就要 500MB 起步。容器化时代，内存就是成本。
3. 语法啰嗦。写个 POJO 要写一堆 getter/setter，虽然有 Lombok 缓解，但和 Kotlin 的 data class 比还是太繁琐。

针对启动慢的问题，GraalVM 的 Native Image 可以把 Java 编译成原生可执行文件，启动时间降到毫秒级。Spring Boot 3 已经正式支持 Native Image 了。

传统 Java 启动流程：加载 JVM → 加载类 → 解释执行 → JIT 编译 → 运行 GraalVM Native Image：直接运行原生二进制，跳过 JVM 启动

## 扩展知识 
JVM 才是跨平台的关键 
很多人以为 Java 跨平台是语言层面的设计，其实真正跨平台的是 JVM。Java 代码编译成 .class 字节码，字节码是平台无关的中间表示。JVM 针对不同操作系统有不同实现，负责把字节码翻译成当前平台的机器码。 这个设计还带来一个意外收获：其他语言也能跑在 JVM 上。Kotlin、Scala、Groovy 都是编译成字节码，共享 Java 的生态和性能优化。Kotlin 现在是 Android 官方推荐语言，底层还是靠 JVM 执行。

GC 不是万能的 
自动垃圾回收确实省心，但也有代价。GC 需要暂停应用线程来标记和清理对象，这就是 Stop-The-World 停顿。在低延迟场景，比如交易系统、游戏服务器，GC 停顿几百毫秒可能就出事了。 所以 JVM 发展出了很多 GC 算法。


# 5、Java 中的参数传递是按值还是按引用？
在 Java 中，参数传递只有按值传递，不论是基本类型还是引用类型。

1. 基本数据类型如 `int`、`char`、`boolean` 等：传递的是值的副本，也就是基本类型的数值本身。对方法参数的任何修改都不会影响原始变量。
2. 引用数据类型如对象引用：传递的是引用的副本，也就是对象引用的内存地址。方法内可以通过引用修改对象的属性，但不能改变引用本身，使其指向另一个对象。
（对于基本数据类型，传递的是值的副本，因此，在方法内部对参数所做的任何修改都不会影响到原始变量。
对于引用类型，传递的是引用的副本，但指向的是同一个对象，因此，当方法内部通过该引用修改对象的属性时，原始对象也会受到影响。）
## 扩展知识

基本类型与引用类型的区别

基本类型包括 `int`、`float`、`double`、`char`、`boolean` 等，存储在栈内存中。方法中对基本类型参数的操作只会影响传递的副本，原始变量的值不受影响。

引用类型包括所有的对象和数组，引用类型的变量存储的是对象在堆内存中的地址。当引用类型作为参数传递时，传递的是这个地址的副本。所以方法内的修改可以影响到传入的对象的内容，但不会影响对象引用本身的地址。
```
public class ParameterPassing {
    public static void main(String[] args) {
        int a = 5;
        modifyPrimitive(a);
        System.out.println("After modifyPrimitive: " + a); // 输出: 5

        MyObject obj = new MyObject();
        obj.value = 10;
        modifyObject(obj);
        System.out.println("After modifyObject: " + obj.value); // 输出: 20

        resetReference(obj);
        System.out.println("After resetReference: " + obj.value); // 输出: 20
    }

    public static void modifyPrimitive(int num) {
        num = 10; // 仅仅修改了副本，不影响原始变量
    }

    public static void modifyObject(MyObject obj) {
        obj.value = 20; // 修改了对象的属性，会影响原始对象
    }

    public static void resetReference(MyObject obj) {
        obj = new MyObject(); // 修改的是引用的副本，不影响原始对象
        obj.value = 30;
    }
}

class MyObject {
    int value;
}
```

## 面试官追问

提问：String 作为参数传递后在方法里修改了，为什么原来的变量没变？ 
回答：String 是不可变类，方法里对 String 做任何拼接或替换操作，实际上是创建了一个新的 String 对象，然后让方法内的局部引用指向这个新对象。原来的引用还是指向老对象，压根没动过。这不是传引用还是传值的问题，而是 String 本身的不可变性决定的。

提问：如果我想让方法修改后的值影响到外面的变量，有什么办法？ 
回答：几种常见做法： 1）用返回值把修改后的结果返回去，调用方接收一下 2）把要修改的值包在一个对象里，传对象进去改属性 3）用数组包一层，比如 `int[] holder = {5}`，方法里改 `holder[0]` 核心思路就是绕开直接改引用这条路走不通的问题。

提问：为什么 Java 设计成只有值传递，不像 C++ 那样支持引用传递？ 
回答：Java 从设计之初就追求简洁和安全。引用传递会让代码行为变得不可预测，调用一个方法可能悄悄把你的变量指向了别的地方，排查 bug 很头疼。Java 选择值传递可以让程序员明确知道：传进去的引用本身不会被改掉，最多改对象的内容。这样代码更好理解，也更好维护。

提问：那 swap 函数在 Java 里能实现吗？交换两个变量的值。 
回答：直接交换两个基本类型变量或者两个引用变量，做不到。因为传进去的都是副本，方法里怎么换都影响不了外面。但如果是交换对象里面的属性，比如 `obj1.value` 和 `obj2.value` 互换，这个可以做到。或者把两个值装进数组，传数组进去在方法里交换数组元素，也能达到效果。


# 6、为什么 Java 不支持多重继承？

Java 不支持多继承，核心原因是菱形继承问题。
什么是菱形继承？假设有这样一个继承结构：类 A 有一个方法 doSomething()，B 和 C 都继承了 A 并各自重写了这个方法，然后 D 同时继承 B 和 C。问题来了：当你调用 D.doSomething() 时，到底该执行 B 的版本还是 C 的版本？编译器没法替你做决定，这就产生了歧义。

## 扩展知识 
为什么接口可以多实现 
接口多实现能行，关键在于 Java 8 之前接口压根没有方法体，只有方法签名。不管你实现多少个接口，最终都得在子类里自己写实现逻辑，自然不存在“该调谁”的歧义。
```
interface Flyable {
    void fly();
}

interface Swimmable {
    void swim();
}

// 多实现没问题，因为必须自己提供实现
class Duck implements Flyable, Swimmable {
    @Override
    public void fly() { System.out.println("扑腾扑腾飞"); }
    
    @Override
    public void swim() { System.out.println("划水划水"); }
}
```
Java 8 引入了 default 方法，接口终于能有方法体了。这一下，菱形继承的幽灵又出现了：
```
interface A {
    default void doSomething() { System.out.println("A"); }
}

interface B extends A {
    default void doSomething() { System.out.println("B"); }
}

interface C extends A {
    default void doSomething() { System.out.println("C"); }
}

// 编译报错！
class D implements B, C {
    // 不重写 doSomething() 编译器直接拒绝
}
```
Java 的解决方案很直接：碰到这种冲突，强制要求子类重写，编译期就报错，逼你做出选择。如果你想复用某个接口的实现，可以用 接口名.super.方法名() 显式指定：
```
class D implements B, C {
    @Override
    public void doSomething() {
        B.super.doSomething(); // 明确用 B 的版本
    }
}
```


不支持多继承：防止菱形继承问题，比如 BC 继承了 A，D 继承了 BC，D 要调用 A 的方法就会出现歧义，因为 BC 都对方法有不同的实现了。 
多实现：Java8 之前，无论实现多少接口，方法必须由子类自己实现，所以不会发生歧义。Java8 之后，出现默认方法，Java 强制规定如果接口内有相同的默认方法，子类必须重写这个方法。


# 7、Java 面向对象编程与面向过程编程的区别是什么？

- 面向对象编程（Object Oriented Programming）将数据和方法封装成对象，作为程序的基本单元来组织代码，并且运用提炼出的封装、继承和多态来作为代码设计指导，注重代码复用和灵活性。
- 面向过程编程是以过程作为基本单元来组织代码的，过程对应到代码中来就是函数，将函数和数据分离，更关注步骤和流程，其实就是一条道的思路，关心如何设计一系列顺序执行的过程实现。

相对来说，OOP 更加适合需要扩展性的复杂系统，而面向过程更适合简单任务的实现。

## 扩展知识

面向对象的三大特性 
1）封装：把数据和行为封装在对象内部，提供接口进行访问，隐藏实现细节，提高安全性 
2）继承：子类可以继承父类的属性和方法，实现代码复用和扩展 
3）多态：对象可以通过父类或接口进行多态性调用，不同对象在运行时执行不同的行为

## 面试官追问

提问：面向对象一定比面向过程好吗？什么场景下你会选择面向过程的写法？ 回答：不一定。写个简单的数据处理脚本、算法题、或者一个只跑一次的批处理任务，面向过程反而更直接高效。比如 LeetCode 刷题，没必要抽象出一堆类，直接写函数就完事了。还有一些底层系统代码，比如 Linux 内核，虽然用 C 语言，但也有很多面向过程的设计，因为需要极致的性能和简单直接的控制流。工程实践中要根据场景选择，别为了面向对象而面向对象。

提问：你说面向对象有封装、继承、多态，能不能举个实际项目中用多态解决问题的例子？ 回答：比如做支付系统，支持微信支付、支付宝、银行卡等多种方式。定义一个 PaymentService 接口，里面有 pay() 方法，然后 WechatPayService、AlipayService、BankCardService 分别实现这个接口。业务代码里只依赖 PaymentService 接口，运行时根据配置或用户选择注入不同的实现类。新增一种支付方式只需要加一个实现类，完全不用改已有代码，符合开闭原则。

提问：Java 是纯面向对象语言吗？ 回答：不是。Java 有 8 种基本数据类型，int、long、double 这些不是对象，没有继承 Object。不过 Java 提供了包装类来弥补，Integer、Long、Double 这些是对象。另外 Java 8 引入了 Lambda 表达式和函数式接口，支持了函数式编程的特性，所以 Java 是以面向对象为主，但不是纯面向对象。

# 8、Java 方法重载和方法重写之间的区别是什么？

方法重载发生在同一个类中，允许有多个同名方法，只要参数列表不同就行，参数个数、类型或顺序不一样都算。主要用于在同一类中定义不同场景下的行为。

方法重写发生在继承关系中，子类重写父类的某个方法，参数列表和方法名必须完全相同，从而为该方法提供新的实现。主要用于实现运行时多态。

核心区别：

| 维度    | 重载 Overloading | 重写 Overriding   |
| ----- | -------------- | --------------- |
| 发生位置  | 同一个类中          | 子类和父类之间         |
| 参数列表  | 必须不同           | 必须相同            |
| 返回类型  | 可以不同           | 必须相同或是父类返回类型的子类 |
| 访问修饰符 | 不受限制           | 不能比父类更严格        |
| 静态方法  | 可以重载           | 不能重写，只能隐藏       |
| 异常处理  | 不受限制           | 不能抛出比父类更多的异常    |

## 扩展知识

### 重载的几个关键点

方法签名只包括方法名和参数列表，不包括返回值。所以两个方法如果只有返回值不同，参数列表完全一样，编译器会报错，这不算重载。

重载典型的使用场景是构造函数重载、不同类型输入的处理。比如 String 类的 valueOf 方法就重载了十几个版本，可以传 int、long、double、char[]、Object 等各种类型。

### 重写的几个关键点

1）访问权限不能更严格。父类方法是 protected，子类不能改成 private，但可以放宽成 public 2）异常不能比父类多。子类抛出的异常必须和父类一致，或者是父类异常的子类 3）返回类型支持协变。JDK 5 开始支持协变返回类型，子类方法可以返回父类方法返回类型的子类 4）静态方法不能被重写。静态方法属于类，不属于实例，子类定义同名静态方法只是隐藏了父类的方法，不是重写

### @Override 注解的作用

重写方法时加上 @Override 注解，编译器会帮你检查是否正确实现了重写。比如你不小心把方法名拼错了，或者参数类型写错了，编译器会直接报错，而不是默认当成一个新方法。这是个好习惯，强烈建议每次重写都加上。

### 编译时多态 vs 运行时多态

重载是编译时多态，也叫静态绑定。编译器在编译阶段就根据参数列表确定调用哪个方法。

重写是运行时多态，也叫动态绑定。编译时只知道是父类类型，运行时根据实际对象类型去调用对应的方法。这也是面向对象多态特性的核心实现机制。

## 面试官追问

提问：重写的时候，子类方法可以抛出和父类不同的异常吗？具体有什么限制？ 回答：可以，但有限制。如果父类方法声明了 throws 某个异常，子类可以不抛出任何异常，也可以抛出父类异常的子类，但不能抛出比父类更宽泛的异常或者新的受检异常。比如父类抛 IOException，子类可以抛 FileNotFoundException，因为它是 IOException 的子类；但不能抛 Exception，因为它比 IOException 更宽泛。RuntimeException 不受这个限制，随便抛。

提问：为什么静态方法不能被重写？ 回答：因为重写是运行时多态的体现，依赖于对象实例。静态方法属于类，不属于实例，调用的时候是根据引用类型来决定调用哪个方法，不是根据实际对象类型。子类定义同名静态方法只是把父类的方法隐藏了，不是重写。你用父类引用调用，还是调父类的静态方法；用子类引用调用，才调子类的。

提问：能举个实际开发中重载和重写配合使用的例子吗？ 回答：比如日志框架 SLF4J 的 Logger 接口。info、debug、error 这些方法都重载了多个版本，可以传一个参数、两个参数、带异常参数等，这是重载。同时不同的日志实现比如 Logback、Log4j2 都实现了这个接口，提供自己的具体实现，这是重写。业务代码只依赖 Logger 接口，运行时根据配置注入不同的实现，这就是重载和重写配合使用的典型场景。

提问：方法重载时，如果传入 null 会调用哪个方法？ 回答：编译器会选择最具体的那个方法。比如有 print(Object obj) 和 print(String str) 两个重载方法，传 null 会调用 print(String str)，因为 String 比 Object 更具体。但如果有 print(String str) 和 print(Integer num) 两个，传 null 就会编译报错，因为两个类型是平级的，编译器无法决定调用哪个，必须强转明确类型。

# 9、什么是 Java 内部类？它有什么作用？
Java 内部类就是定义在另一个类里面的类，分为成员内部类、静态内部类、局部内部类和匿名内部类四种。内部类最大的特点是能直接访问外部类的成员，包括私有成员。

内部类的作用主要有这几点：

1. 把逻辑相关的类放在一起，提高内聚性，外面用不到的类就不用暴露出去
2. 内部类可以直接拿到外部类的成员变量和方法，操作起来很方便
3. 对于只在一个地方用的小类，用内部类能减少冗余代码
4. 匿名内部类在事件监听、回调这些场景用得非常多，比如 Android 的点击事件、Swing 的按钮监听，写起来很简洁
![[Pasted image 20261204111304.png]]


1）成员内部类，定义在类里面但不带 static 修饰，可以访问外部类的所有成员，包括 private 的。每个成员内部类实例都隐式持有一个外部类实例的引用。‘
```
public class OuterClass {
    private String outerField = "Outer Field";

    class InnerClass {
        void display() {
            System.out.println("Outer Field: " + outerField);
        }
    }

    public void createInner() {
        InnerClass inner = new InnerClass();
        inner.display();
    }
}
```


2）静态内部类，用 static 修饰，只能访问外部类的静态成员。它本质上就是个顶级类，可以独立于外部类使用，主要用来表明类结构和命名空间。像 HashMap 里的 Node、Entry 就是典型的静态内部类。
```
public class OuterClass {
    private static String staticOuterField = "Static Outer Field";

    static class StaticInnerClass {
        void display() {
            System.out.println("Static Outer Field: " + staticOuterField);
        }
    }

    public static void createStaticInner() {
        StaticInnerClass staticInner = new StaticInnerClass();
        staticInner.display();
    }
}
```

3）局部内部类，定义在方法里面，只在这个方法内可见。它可以访问外部类的成员，也能访问方法中的局部变量，但这个局部变量必须是 final 或者 effectively final 的。实际开发中用得比较少。
```
public class OuterClass {
    void outerMethod() {
        final String localVar = "Local Variable";

        class LocalInnerClass {
            void display() {
                System.out.println("Local Variable: " + localVar);
            }
        }

        LocalInnerClass localInner = new LocalInnerClass();
        localInner.display();
    }
}
```

4）匿名内部类，没有类名，在创建对象的时候直接定义。用得最多的场景就是实现接口或继承抽象类，比如各种回调、监听器。
```
public class OuterClass {
    interface Greeting {
        void greet();
    }

    public void sayHello() {
        Greeting greeting = new Greeting() {
            @Override
            public void greet() {
                System.out.println("Hello, World!");
            }
        };
        greeting.greet();
    }
}
```
### 内部类的底层实现

内部类其实是编译层面的概念，有点像语法糖。经过编译器处理之后，内部类会被提升为独立的顶级类，和外部类没什么两样，所以在 JVM 层面是没有内部类这个概念的。

编译后会生成类似 `OuterClass$InnerClass.class` 这样的文件名，成员内部类的构造方法会被编译器自动加一个外部类实例的参数，用来维护对外部类的引用。

### 成员内部类 vs 静态内部类怎么选

如果内部类需要访问外部类的实例成员，就用成员内部类；如果不需要，优先用静态内部类。原因很简单，成员内部类会隐式持有外部类的引用，可能导致外部类无法被 GC 回收，造成内存泄漏。Android 开发里的 Handler 内存泄漏就是典型案例。

### Lambda 表达式对匿名内部类的影响

Java 8 引入 Lambda 之后，很多原本要用匿名内部类的场景都可以用 Lambda 替代了，代码更简洁。不过 Lambda 只能用于函数式接口，也就是只有一个抽象方法的接口。

```
// 匿名内部类写法
Runnable r1 = new Runnable() {
    @Override
    public void run() {
        System.out.println("Hello");
    }
};

// Lambda 写法
Runnable r2 = () -> System.out.println("Hello");

```
### 面试官追问

**提问：成员内部类为什么能访问外部类的私有成员？编译器是怎么处理的？** 回答：编译器会在外部类里自动生成一个包级私有的静态方法，比如 `access$000`，用来返回私有字段的值。内部类访问外部类私有成员的时候，实际上是调用这个生成的方法，绕过了 Java 的访问控制。这也是为什么说内部类是编译器层面的语法糖。

**提问：匿名内部类访问局部变量为什么必须是 final 的？** 回答：局部变量存在栈上，方法执行完就没了，但匿名内部类的实例可能还活着。为了保证一致性，编译器会把这个局部变量的值拷贝一份给内部类。如果允许修改，内部类和外部方法看到的值就可能不一样，所以干脆强制 final，不让改。Java 8 之后放宽了，只要是 effectively final 就行，也就是虽然没写 final 但实际上没改过。

**提问：静态内部类能不能访问外部类的实例变量？如果想访问怎么办？** 回答：直接访问不行，因为静态内部类不持有外部类的引用。如果非要访问，可以通过构造方法或者 setter 把外部类实例传进去，然后通过这个实例去访问。

**提问：内部类在实际项目中有哪些典型应用场景？** 回答：最常见的就是集合框架里的迭代器，比如 ArrayList 的 Itr 就是成员内部类，能直接访问外部类的 elementData 数组。还有 Builder 模式，通常把 Builder 定义成静态内部类，像 Guava 的 ImmutableList.Builder、OkHttp 的 Request.Builder、Lombok 的 @Builder 生成的代码都是这种套路。另外就是各种回调和事件监听，用匿名内部类或者 Lambda 来实现。


# 10、Java8 有哪些新特性？（困难）

1. Lambda表达式：以简洁的方式来表示函数式接口的实例
2. StreamAPI：更方便处理集合操作，过滤、排序、分组、映射操作等。
3. 接口的默认方法：在接口中使用 default 定义的方法
4. 新日期时间API：LocalDateTime、LocalDate、LocalTime等。不可变类、线程安全。
5. 元空间代替永久代：元空间是分配在直接内存中，解决永久代存在的内存不足、GC效率低的问题

11、Java25 有哪些新特性？
12、Java11 有哪些新特性？
13、Java17 有哪些新特性？
14、Java21 有哪些新特性？

# 15、Java 中 String、StringBuffer 和 StringBuilder 的区别是什么？
三者都用来处理字符串，核心区别在于可变性和线程安全。

String 是不可变的，底层的 char 数组被 final 修饰，一旦创建就定死在那了。每次拼接、替换都会生成新对象，原来那个不会变。 StringBuffer 和 StringBuilder 都是可变的，底层用一个可扩容的数组存字符。区别在于 StringBuffer 的方法都加了 synchronized，是线程安全的；StringBuilder 没加锁，单线程下性能更好。

实际选型很简单：

1. 字符串基本不变，或者只是少量拼接，直接用 String
2. 多线程环境下要频繁修改字符串，用 StringBuffer
3. 单线程下大量拼接操作，用 StringBuilder

## 扩展知识 
为什么 String 要设计成不可变 String 不可变不是拍脑袋决定的，背后有几个重要考量：

1. 字符串常量池能生效。JVM 在堆里专门开辟了一块区域存字符串常量，相同内容的字符串只存一份。如果 String 可变，你改了一个引用指向的内容，其他引用也跟着变了，这就乱套了。
2. 哈希值可以缓存。String 的 hashCode 算一次就存起来了，后面再调直接返回。HashMap 拿 String 做 key 的时候效率很高，不用每次都重新算。
3. 天然线程安全。不可变对象压根不需要同步，多个线程随便读，不会有并发问题。

## 面试官追问 

提问：StringBuffer 的 synchronized 加在哪了？整个方法都加还是只锁关键代码？ 回答：直接加在方法上，整个方法都是同步的。append、insert、delete 这些修改方法全都是 synchronized 修饰的。这种粗粒度的锁确实简单，但也意味着同一时刻只有一个线程能操作这个 StringBuffer，并发高的时候性能会比较差。

提问：String 的 intern 方法是干什么的？什么场景下会用？ 回答：intern 会把字符串放进常量池，如果池里已经有相同内容的字符串，就返回池里那个的引用。用在需要大量比较字符串的场景，比如 JSON 解析时字段名会反复出现，intern 之后可以直接用 == 比较，比 equals 快。不过要小心，滥用 intern 会把常量池撑爆，JDK 7 之前常量池在永久代，空间有限，容易 OOM。

提问：多线程环境下一定要用 StringBuffer 吗？有没有其他方案？ 回答：不一定。如果每个线程都有自己的 StringBuilder 实例，压根不存在共享，用 StringBuilder 就行。只有多个线程要操作同一个可变字符串对象时才需要同步。另一个方案是用 ThreadLocal 包一层 StringBuilder，每个线程用自己的实例，既避免了同步开销，又不用担心线程安全问题。

# 16、Java 的 StringBuilder 是怎么实现的？

StringBuilder 底层就是一个可扩容的字符数组加一个 count 变量。 核心数据结构很简单，继承自 AbstractStringBuilder：

```
abstract class AbstractStringBuilder {
    char[] value; // 存字符的数组，JDK 9 之后改成了 byte[]
    int count;    // 实际存了多少个字符
}
```

append 操作的流程：

1. 先算一下要追加的内容转成字符需要占几位
2. 检查当前数组容量够不够，不够就扩容
3. 把内容拷贝到数组末尾
4. 更新 count 值

扩容策略是原容量乘 2 再加 2，比如当前容量 16，扩容后就是 34。扩容本质就是 `Arrays.copyOf`，创建新数组把旧数据拷过去，开销不小。所以创建 StringBuilder 时最好预估最终长度，用带参构造函数指定初始容量。

insert 和 delete 也是数组操作。insert 要先把插入位置后面的元素往后挪，腾出空间再插入；delete 就是把后面的元素往前挪，覆盖掉要删除的部分。

## JDK 9 的底层改造

JDK 9 把 char 数组换成了 byte 数组，同时加了个 coder 字段标记编码：

```
abstract class AbstractStringBuilder {
    byte[] value;
    byte coder; // LATIN1=0, UTF16=1
}
```

为什么改？char 固定占 2 字节，但大部分英文、数字只需要 1 字节。改成 byte 数组后，纯 Latin-1 字符串内存直接砍半。 append 的时候会根据 coder 走不同分支；

## 面试官追问

提问：String 底层也是 char 数组，为什么 String 不可变而 StringBuilder 可变？ 回答：关键在于 String 的 char 数组被 `private final` 修饰，而且 String 类本身是 final 的，没有任何方法能修改这个数组的内容。StringBuilder 的数组虽然也是 private 的，但它提供了 append、insert 这些公开方法来修改数组内容，而且数组引用不是 final 的，扩容时可以换成新数组。

提问：StringBuilder 的初始容量是多少？不传参数的话默认多大？ 回答：默认 16 个字符。无参构造函数里写死了 `super(16)`。如果第一次 append 的字符串长度超过 16，会立刻触发扩容。所以如果知道大概要拼多长的字符串，最好指定初始容量。

提问：StringBuilder 是线程安全的吗？多线程下会出什么问题？ 回答：不安全。多线程同时 append 会出问题。比如两个线程同时判断容量够用，都不扩容，然后同时往数组写数据，其中一个线程的数据就被另一个覆盖了。更严重的是 count 变量的并发更新，可能导致最终 count 值不对，toString 的时候内容就乱了。

# 17、Java 中包装类型和基本类型的区别是什么？

基本类型直接存数值，包装类型是对象。这是最本质的区别，其他差异都是由此衍生的。

Java 有 8 种基本类型：int、long、float、double、char、byte、boolean、short。

每种基本类型都有对应的包装类：Integer、Long、Float、Double、Character、Byte、Boolean、Short。

性能差距很明显。int 就占 4 字节，Integer 对象在 64 位 JVM 上光对象头就要 16 字节（开启指针压缩 12 字节），加上 4 字节的 int 值，还要 4 字节对齐，一共 24 字节。
搞个 100 万个元素的数组，int[] 占 4MB，Integer[] 光对象就要 24MB，还没算数组本身存的引用。

比较的坑要特别注意：
```
Integer a = 100;
Integer b = 100;
System.out.println(a == b);  // true，因为缓存池

Integer c = 200;
Integer d = 200;
System.out.println(c == d);  // false，超出缓存范围

Integer e = new Integer(100);
Integer f = new Integer(100);
System.out.println(e == f);  // false，new 出来的不走缓存

```

包装类型比较值一律用 equals，用 == 迟早踩坑。

## 扩展知识

### 为什么要有包装类型

Java 是面向对象的语言，但基本类型不是对象，这就带来几个问题：

1. 泛型不支持基本类型。`List<int>` 编译直接报错，必须写 `List<Integer>`。底层原因是泛型擦除后是 Object，基本类型没法当 Object 用。
2. 很多 API 只接受对象。反射、集合框架、很多工具类的参数都是 Object 类型。
3. 需要表示"没有值"的状态。数据库字段可能是 NULL，基本类型表示不了，用 Integer 就能返回 null 表示查不到。

## 基本类型的内存布局

|类型|长度|范围|
|---|---|---|
|byte|1 字节|-128 ~ 127|
|short|2 字节|-32768 ~ 32767|
|int|4 字节|约 ±21 亿|
|long|8 字节|约 ±922 亿亿|
|float|4 字节|约 ±3.4E38|
|double|8 字节|约 ±1.7E308|
|char|2 字节|Unicode 字符|
|boolean|JVM 实现决定|true/false|

## 面试官追问

提问：Integer 和 int 在方法参数上有什么区别？传参的时候会发生什么？

回答：int 参数传的是值的拷贝，方法里怎么改都不影响原来的变量。Integer 参数传的是引用的拷贝，但因为 Integer 是不可变类，方法里没法改它的值，所以效果和 int 一样。如果在方法里给 Integer 参数赋新值，只是让这个引用指向新对象，原来的对象和调用方的引用都不受影响。

# 18、接口和抽象类有什么区别？

接口是协议，调用方无需关心实现细节，实现方维护底层实现，在实现发生变更时，调用方无需感知；抽象类是模板，即一些类共有的部分可以抽象出来，提高代码复用，便于子类扩展。

其他区别：
1）方法实现：接口中的方法默认是 `public` 和 `abstract`，但在 Java8 之后可以设置 `default` 方法或者静态方法。抽象类可以包含 `abstract` 方法和具体方法，允许子类继承并重用抽象类中的方法实现。 
2）构造函数和成员变量：接口不能包含构造函数，接口中的成员变量默认为 `public static final`，也就是常量。抽象类可以包含构造函数，成员变量可以有不同的访问修饰符如 `private`、`protected`、`public`，并且可以不是常量。 
3）多继承：抽象类只能单继承，接口可以有多个实现。扩展可看：为什么 Java 不支持多继承？

## 如何选择接口还是抽象类

选择的核心原则：

1. 如果只是定义一组行为规范，不涉及状态和实现细节，优先用接口。比如 Comparable、Serializable、Runnable 这些都是典型的接口使用场景。
2. 如果有公共代码需要复用，比如模板方法模式里的骨架逻辑，用抽象类更合适。像 AbstractList、AbstractMap 这些就是抽象类的经典应用。
3. 如果一个类需要具备多种能力，只能用接口，因为 Java 不支持多继承。比如一个类既要能排序又要能序列化，只能同时实现 Comparable 和 Serializable 两个接口。
## 面试官追问 

提问：Java 8 的 default 方法会不会导致多继承的问题？ 
回答：会有类似的问题。如果一个类实现了两个接口，这两个接口有同名的 default 方法，编译器会报错，必须在实现类里显式重写这个方法来解决冲突。可以用 `InterfaceA.super.method()` 这种语法指定调用哪个接口的默认实现。

提问：一个类可以同时继承抽象类和实现接口吗？ 回答：可以。Java 允许一个类继承一个抽象类的同时实现多个接口。这也是 Java 解决单继承限制的常用手段，核心代码复用放抽象类里，额外的能力通过接口来补充。比如 `class Dog extends Animal implements Runnable, Comparable<Dog>`，Animal 提供动物的通用属性和方法，Runnable 和 Comparable 提供额外能力。


# 19、JDK 和 JRE 有什么区别？

JDK (Java Development Kit) 和 JRE (Java Runtime Environment) 是 Java 编程语言中两个重要的组件，它们分别用于不同的目的。以下是它们之间的主要区别：

1. 功能上的区别
- JDK（Java 开发工具包）：
    - 用于开发 Java 应用程序。JDK 包含了 JRE 以及开发 Java 应用程序所需的工具和库，如编译器（`javac`）、调试器（`jdb`）、文档生成器（`javadoc`）、打包工具等。
    - 主要功能：将源代码（`.java` 文件）编译为字节码（`.class` 文件），并提供调试、编译和其他开发工具。
    - 适用于开发人员。
- JRE（Java 运行时环境）：
    - 用于运行 Java 应用程序。JRE 包含 Java 虚拟机（JVM）和 Java 核心库（标准类库），可以帮助执行编译后的字节码（`.class` 文件）。
    - 主要功能：提供运行 Java 应用程序的环境，但不包含编译器等开发工具。
    - 适用于最终用户，即那些只需要运行 Java 应用程序，而不需要开发 Java 程序的人。

2. 组成部分的区别
- JDK 包含：
    - JRE（Java Runtime Environment）
    - 开发工具（如 `javac`、`jdb` 等）
- JRE 包含：
    - JVM（Java Virtual Machine，Java 虚拟机）：负责运行字节码
    - Java 核心类库：提供 Java 应用程序运行所需的类（如 `java.lang`、`java.util` 等）
    - 其他运行时组件（如类加载器、JIT 编译器等）

 3. 适用场景
- JDK：如果你是 Java 开发人员，需要编写、编译和调试 Java 代码，那么你需要安装 JDK。
- JRE：如果你只是要运行已经编译好的 Java 应用程序，那么只需要安装 JRE 就足够了。

 4. 举例说明
- 当你编写 Java 代码时，JDK 中的 `javac` 编译器会将 `.java` 文件转换为字节码（`.class` 文件），然后你可以使用 JRE 来运行生成的字节码。如果你没有 JDK，只是有 JRE，你将无法编写或编译 Java 代码。

 总结

- JDK 是用于开发 Java 应用程序的工具包，它包含了 JRE。
- JRE 是运行 Java 应用程序的环境，它包含 JVM 和必要的类库，但不包括开发工具。

因此，JDK 是开发者使用的，而 JRE 是用于运行 Java 应用程序的执行环境。


# 20、你使用过哪些 JDK 提供的工具？

JDK 自带的工具可以分成三类：开发编译类、监控诊断类、性能分析类。

开发编译类
1. javac，编译器，把 .java 源码编译成 .class 字节码
2. java，启动 JVM 跑字节码
3. jar，打包工具，把多个 class 文件压成一个 JAR 包
4. javadoc，从源码注释生成 API 文档
5. jdb，命令行调试器，可以设断点、单步执行

 监控诊断类
1. jps，列出当前机器上所有 Java 进程的 pid 和主类名
2. jinfo，查看和动态修改 JVM 参数
3. jstat，实时看 GC 情况、堆内存占用、类加载数量
4. jstack，导出线程栈，排查死锁、线程阻塞问题
5. jmap，导出堆快照或查看堆内存分布

 性能分析类
1. jconsole，图形化监控工具，能看内存、线程、CPU 曲线
2. jvisualvm，功能更强的图形化工具，支持 CPU 采样、内存采样、线程分析

我常用核心开发工具 javac (编译) 和 java (运行)，打包部署工具 jar，诊断工具如 jps (查进程)、jstack (查线程栈)、jmap (查内存)，以及性能监控工具 jconsole/jvisualvm。此外，javadoc (文档生成)、javap (反编译) 和 keytool/jarsigner (安全) 在特定场景下也会使用。


# 21、Java 中 hashCode 和 equals 方法是什么？它们与 == 操作符有什么区别？

hashCode、equals 和 == 是 Java 中三种不同层面的比较方式： 
1）`==` 比较的是内存地址，看两个引用是不是指向堆里同一块内存。对于基本类型，直接比值。 2）`equals` 比较的是对象内容，Object 类默认实现就是 `==`，但我们通常会重写它来定义“内容相等”的逻辑。比如两个 User 对象，id 一样就算相等。 
3）`hashCode` 返回一个整数哈希值，主要给 HashMap、HashSet 这类哈希结构用，快速定位对象在数组中的槽位。哈希码不同，对象肯定不相等；哈希码相同，对象不一定相等。
```
String s1 = new String("hello");
String s2 = new String("hello");
String s3 = s1;

System.out.println(s1 == s2);      // false，两个不同对象
System.out.println(s1 == s3);      // true，指向同一对象
System.out.println(s1.equals(s2)); // true，内容相同
System.out.println(s1.hashCode() == s2.hashCode()); // true，内容相同哈希码也相同
```

hashcode在object类中是基于内存地址计算出的一个哈希码，后续用于hashmap等计算存储地址，很多常见的类都自己实现了hashcode方法 
equals方法用于比较两个对象属性内容是否相同，通常自定义类需要重写该方法 
== 用于比较两个对象的内存地址是否相等
## 扩展知识

### hashCode 和 equals 的契约关系

Java 规范里对这两个方法有个硬性约定： 1）如果 `equals` 返回 true，那 `hashCode` 必须相同 2）如果 `hashCode` 不同，那 `equals` 必定返回 false 3）如果 `hashCode` 相同，`equals` 不一定返回 true

为什么有这个约定？因为 HashMap 在查找 key 的时候，先用 `hashCode` 定位到数组槽位，再用 `equals` 在链表或红黑树里精确匹配。如果只重写 `equals` 不重写 `hashCode`，同样内容的两个对象可能被分到不同槽位，导致 HashMap 里存了“重复”的 key。

## 重写 equals 的五大原则

1）自反性：`x.equals(x)` 必须返回 true 2）对称性：`x.equals(y)` 返回 true，那 `y.equals(x)` 也必须返回 true 3）传递性：`x.equals(y)` 返回 true，`y.equals(z)` 返回 true，那 `x.equals(z)` 必须返回 true 4）一致性：对象没变的情况下，多次调用 `equals` 结果要一致 5）非空性：`x.equals(null)` 必须返回 false

违反对称性的经典坑是继承关系，子类重写 `equals` 如果没处理好，可能出现 `parent.equals(child)` 和 `child.equals(parent)` 结果不一致的情况。

## 面试官追问

提问：如果我只重写了 equals 没重写 hashCode，会出什么问题？ 回答：HashMap 和 HashSet 会出问题。比如你 new 两个内容一样的 User 对象当 key，equals 返回 true，但 hashCode 不同，HashMap 会认为是两个不同的 key，都能存进去。取的时候用一个新 new 的 User 去 get，哈希码又不一样，根本定位不到原来的槽位，返回 null。


# 22、Java 中的 hashCode 和 equals 方法之间有什么关系？

在Java中，`equals()` 和 `hashCode()` 方法是紧密相关的。它们之间的关联性是为了保证在使用集合类（例如 `HashMap`、`HashSet`、`Hashtable` 等）时，能够正确处理对象的相等性和散列值。重写 `equals()` 时需要同时重写 `hashCode()`，是因为它们遵循以下契约：

 1. `equals()` 和 `hashCode()` 的基本约定

- 如果两个对象根据 `equals()` 方法相等，那么它们的 `hashCode()` 也必须相等。
    - 这意味着，如果你重写了 `equals()`，改变了相等性的判断标准，那么为了遵循这个契约，`hashCode()` 也必须相应修改。
- 如果两个对象的 `hashCode()` 相等，它们并不一定根据 `equals()` 方法相等。
    - 这表示两个对象可以拥有相同的散列码，但它们可能并不真正相等。

 2. 为什么要重写 `hashCode()`？

当你重写 `equals()` 时，通常是为了定义对象相等的新逻辑。如果不相应地重写 `hashCode()`，那么在基于散列的集合中（例如 `HashMap` 或 `HashSet`），你的对象可能无法正确存储和检索。这是因为这些集合依赖于 `hashCode()` 来确定对象在散列表中的位置。
 
 举例说明：
假设你在 `Person` 类中只重写了 `equals()`，而没有重写 `hashCode()`，代码如下：

```
public class Person {
    private String name;
    private int age;

    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (obj == null || getClass() != obj.getClass()) return false;
        Person person = (Person) obj;
        return age == person.age && Objects.equals(name, person.name);
    }
}
```

现在我们创建两个相等的 `Person` 对象：

```
Person p1 = new Person("Alice", 25);
Person p2 = new Person("Alice", 25);
```

根据 `equals()` 的定义，`p1` 和 `p2` 是相等的。然而，如果你将它们添加到一个 `HashSet` 中：

```
Set<Person> set = new HashSet<>();
set.add(p1);
set.add(p2);
```

由于 `hashCode()` 没有被重写，这两个对象可能会有不同的散列码，即使它们根据 `equals()` 相等。因此，`HashSet` 会认为它们是两个不同的对象，导致集合中包含了两个元素，而不是一个。

 3. 如何重写 `hashCode()`？
重写 `hashCode()` 时，应该确保相等的对象返回相同的散列码。通常可以使用 `Objects.hash()` 方法来生成合理的散列值，确保一致性：

```
@Override
public int hashCode() {
    return Objects.hash(name, age);
}
```

现在，`p1` 和 `p2` 会有相同的散列码，`HashSet` 能够正确地识别它们是相等的，只会存储一个元素。

 总结
重写 `equals()` 时必须重写 `hashCode()`，否则会违反它们的契约，导致基于散列的集合无法正常工作。两者的关系确保了对象在集合中能够正确处理和操作。

# 23、什么是 Java 中的动态代理？（困难）
Java 中的动态代理是一种设计模式，允许程序在运行时创建代理类，并将其方法调用委托给实际的目标对象。与静态代理不同，动态代理不需要在编译时创建具体的代理类，而是在运行时通过反射机制动态生成代理对象。动态代理通常用于实现面向切面编程（AOP），如日志记录、事务管理、权限控制等。

Java 中的动态代理主要有两种实现方式：

1. **基于 JDK 的动态代理**：JDK 提供了 `java.lang.reflect.Proxy` 类和 `java.lang.reflect.InvocationHandler` 接口来实现动态代理。这种方式只能代理接口，也就是说，代理的目标类必须实现一个或多个接口。
    - `Proxy` 类：用于生成代理对象。
    - `InvocationHandler` 接口：定义了代理对象的方法调用的处理逻辑，当代理对象的某个方法被调用时，`InvocationHandler` 的 `invoke` 方法会被触发。

示例代码：
```
import java.lang.reflect.InvocationHandler;
import java.lang.reflect.Method;
import java.lang.reflect.Proxy;

// 接口
interface Subject {
    void request();
}

// 目标类
class RealSubject implements Subject {
    public void request() {
        System.out.println("Executing request in RealSubject.");
    }
}

// 动态代理处理器
class DynamicProxyHandler implements InvocationHandler {
    private Object target;

    public DynamicProxyHandler(Object target) {
        this.target = target;
    }

    @Override
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        System.out.println("Before method execution");
        Object result = method.invoke(target, args);
        System.out.println("After method execution");
        return result;
    }
}

public class DynamicProxyDemo {
    public static void main(String[] args) {
        // 创建目标对象
        RealSubject realSubject = new RealSubject();

        // 创建动态代理
        Subject proxyInstance = (Subject) Proxy.newProxyInstance(
            realSubject.getClass().getClassLoader(),
            realSubject.getClass().getInterfaces(),
            new DynamicProxyHandler(realSubject));

        // 调用代理对象的方法
        proxyInstance.request();
    }
}
```
输出：
```
Before method execution
Executing request in RealSubject.
After method execution
```
在这个示例中，`Proxy.newProxyInstance` 用来创建代理对象，`InvocationHandler` 的 `invoke` 方法定义了代理逻辑（在方法调用前后分别执行一些操作）。

2. **基于 CGLIB 的动态代理**：CGLIB（Code Generation Library）是一种第三方库，它通过生成子类的方式来实现动态代理。这种方式不需要目标类实现接口，可以对普通类进行代理。CGLIB 通过字节码操作生成目标类的子类来实现代理功能。

使用 CGLIB 的时候，代理类是目标类的子类，因此不能对 `final` 类或 `final` 方法进行代理。

简单的 CGLIB 代理示例：
```
import net.sf.cglib.proxy.Enhancer;
import net.sf.cglib.proxy.MethodInterceptor;
import net.sf.cglib.proxy.MethodProxy;
import java.lang.reflect.Method;

// 目标类
class RealSubject {
    public void request() {
        System.out.println("Executing request in RealSubject.");
    }
}

// CGLIB 代理拦截器
class CglibProxyHandler implements MethodInterceptor {
    @Override
    public Object intercept(Object obj, Method method, Object[] args, MethodProxy proxy) throws Throwable {
        System.out.println("Before method execution");
        Object result = proxy.invokeSuper(obj, args);
        System.out.println("After method execution");
        return result;
    }
}

public class CglibProxyDemo {
    public static void main(String[] args) {
        // 使用 CGLIB 动态创建代理对象
        Enhancer enhancer = new Enhancer();
        enhancer.setSuperclass(RealSubject.class);
        enhancer.setCallback(new CglibProxyHandler());

        // 创建代理对象
        RealSubject proxy = (RealSubject) enhancer.create();
        proxy.request();
    }
}
```
输出：
```
Before method execution
Executing request in RealSubject.
After method execution
```

动态代理的常见用途：

1. 日志记录：在调用目标方法之前和之后记录日志。
2. 事务管理：在方法调用前启动事务，在方法结束后提交或回滚事务。
3. 权限控制：在调用方法前检查用户权限。
4. 远程方法调用（RPC）：代理远程服务调用的请求和响应。

总结：

- JDK 动态代理 适用于代理接口，使用 `Proxy` 和 `InvocationHandler`。
- CGLIB 动态代理 适用于代理没有接口的类，通过生成子类实现代理，使用 `Enhancer` 和 `MethodInterceptor`。

这两种动态代理机制都广泛应用于 Java 开发中，特别是在 Spring 框架中，动态代理是实现 AOP 的重要技术手段。

# 24、JDK 动态代理和 CGLIB 动态代理有什么区别？

JDK 动态代理基于接口，代理类必须实现至少一个接口，通过 `Proxy.newProxyInstance()` 生成代理对象，底层靠反射调用目标方法。

CGLIB 基于 ASM 字节码生成工具，通过继承目标类生成子类来实现代理，所以不需要接口，但 final 类和 final 方法没法代理。

JDK 动态代理：代理类实现目标接口，持有目标对象引用，方法调用时通过 `InvocationHandler` 转发，最终用反射调用目标方法。

CGLIB 代理：代理类继承目标类，重写非 final 方法，方法调用时通过 `MethodInterceptor` 拦截，可以用 `invokeSuper` 直接调用父类方法，不走反射。
详见[JDK 动态代理和 CGLIB 动态代理有什么区别？ - 面试鸭 | 2026最新Java 基础面试题+详细答案解析](https://www.mianshiya.com/bank/1787463103423897602/question/1780933294599204866#heading-11)


# 25、Java 中的注解原理是什么？

Java 中的注解（Annotation）是用来为代码元素（如类、方法、字段、参数等）提供元数据的。注解的使用可以通过编译时、类加载时或者运行时的反射机制来实现特殊的处理逻辑。

## 1. 注解的定义

注解是在 Java 5 引入的，通过使用 `@interface` 关键字定义。例如：

```
public @interface MyAnnotation {
    String value();
}
```

- `@interface`：定义一个注解。
- 元素：注解中的方法被称为元素（如 `value()`），可以有默认值。

## 2. 注解的应用

注解可以应用于类、方法、字段、参数等地方，例如：

```
@MyAnnotation(value = "example")
public class MyClass {
    @MyAnnotation(value = "field")
    private String myField;

    @MyAnnotation(value = "method")
    public void myMethod() {

    }
}
```

## 3. 注解的原理

注解本质上是一种特殊的接口，Java 编译器会为其生成字节码，并将其作为类文件的一部分。注解的主要原理包括以下几个方面：

### a. 注解的编译

当你在代码中使用注解时，编译器会将注解保存在 `.class` 文件中。注解可以有三种不同的保留策略：

- `SOURCE`：注解只在源代码中存在，编译后就丢弃。
- `CLASS`：注解在编译后保留在 `.class` 文件中，但 JVM 加载类时不加载这些注解（默认策略）。
- `RUNTIME`：注解在运行时也会保留，并且可以通过反射机制获取。

例如：

```
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;

@Retention(RetentionPolicy.RUNTIME)
public @interface MyAnnotation {
    String value();
}
```

### b. 反射机制

通过反射，运行时可以获取注解信息，并进行相应的处理。例如：

```
import java.lang.reflect.Method;

public class Main {
    public static void main(String[] args) throws Exception {
        Method method = MyClass.class.getMethod("myMethod");
        MyAnnotation annotation = method.getAnnotation(MyAnnotation.class);

        if (annotation != null) {
            System.out.println("Annotation value: " + annotation.value());
        }
    }
}
```

在这个例子中，通过反射获取 `myMethod` 方法上的注解，并输出注解的值。

### c. 注解处理器

对于编译期的注解处理，Java 提供了注解处理工具（APT），开发者可以通过实现 `javax.annotation.processing.Processor` 接口，编写自定义的注解处理器。注解处理器可以在编译期扫描注解，并生成代码、文档等。

```
@SupportedAnnotationTypes("MyAnnotation")
@SupportedSourceVersion(SourceVersion.RELEASE_8)
public class MyAnnotationProcessor extends AbstractProcessor {
    @Override
    public boolean process(Set<? extends TypeElement> annotations, RoundEnvironment roundEnv) {
        for (Element element : roundEnv.getElementsAnnotatedWith(MyAnnotation.class)) {
            // 处理注解逻辑
        }
        return true;
    }
}
```

## 4. 注解的保留策略

注解的保留策略由 `@Retention` 注解指定：

- `SOURCE`：注解只存在于源码中，编译时被丢弃。
- `CLASS`：注解在 `.class` 文件中存在，但不会加载到 JVM 中。默认策略。
- `RUNTIME`：注解会加载到 JVM 中，允许在运行时通过反射机制访问。

## 5. 注解的作用

注解在 Java 中的作用非常广泛，常见的用法包括：

- **代码生成**：如 Lombok 注解用于自动生成代码。
- **运行时处理**：如 Spring 的依赖注入，JPA 的实体映射等。
- **编译时检查**：如 `@Override`，`@Deprecated` 等用于编译时检查和提示。

## 6. 元注解

Java 提供了一些元注解，用于注解其他注解：

- `@Retention`：指定注解的保留策略。
- `@Target`：指定注解的应用目标（如类、方法、字段等）。
- `@Inherited`：允许子类继承父类的注解。
- `@Documented`：指定注解是否包含在 Javadoc 中。

## 7. 注解的使用例子

注解的常见使用场景包括：

- **标记**：标记类或方法，如 `@Deprecated` 表示方法已过时。
- **描述元数据**：如 `@Entity` 描述一个类为数据库实体。
- **代码生成**：如 `@Getter`，`@Setter` 用于自动生成 getter/setter 方法。
- **运行时处理**：如 `@Transactional` 处理事务。

## 总结

Java 注解是用来为代码元素添加元数据的，通过编译时、类加载时或运行时的机制，可以实现对注解的处理，从而在编译时生成代码或在运行时动态地改变程序的行为。通过 `RetentionPolicy` 可以控制注解的生命周期，而反射和注解处理器则是实现注解功能的关键。

# 26、你使用过 Java 的反射机制吗？如何应用反射？

Java反射机制是指在运行状态中，对于任意一个类，都能够知道这个类的所有属性和方法；对于任意一个对象，都能够调用它的任意方法和属性。这种动态获取信息以及动态调用对象方法的功能称为 Java 语言的反射机制。

用大白话来说就是反射在运行状态时可以操作任意一个类的全部功能，比如调用方法、修改成员变量的值和调用构造方法等，就算是私有也可以暴力反射。

反射的核心流程：

1. 获取 Class 对象：通过类名字符串、.class 语法或对象实例获取
2. 获取成员信息：从 Class 对象中获取 Field、Method、Constructor
3. 操作目标对象：创建实例、读写字段、调用方法

反射的三种获取 Class 对象的方式：

```
// 1. 通过全限定类名，框架常用这种
Class<?> clazz = Class.forName("com.mianshiya.MyClass");

// 2. 通过类字面量，编译期就确定
Class<?> clazz = MyClass.class;

// 3. 通过对象实例获取
Class<?> clazz = obj.getClass();
```

拿到 Class 对象后就可以搞事情了：

```
// 创建实例，newInstance() 在 JDK9 已标记过时
Constructor<?> constructor = clazz.getConstructor();
Object obj = constructor.newInstance();

// 访问私有字段
Field field = clazz.getDeclaredField("secretField");
field.setAccessible(true); // 暴力破解访问权限
Object value = field.get(obj);

// 调用方法
Method method = clazz.getMethod("doSomething", String.class);
Object result = method.invoke(obj, "参数");
```

# 27、什么是 Java 中的不可变类？

不可变类就是对象一旦创建完成，状态就定死在那了，后面没法再改。Java 里最典型的就是 String，还有 Integer、Long、Boolean 这些基本类型的包装类。

要实现一个真正的不可变类，必须同时满足 5 个条件：

1. 类声明为 final，防止子类继承后搞出可变行为
2. 所有字段都是 private final，只能在构造阶段赋值一次
3. 通过构造函数初始化所有字段
4. 不提供任何 setter 或修改状态的方法
5. 如果字段引用了可变对象，getter 必须返回副本，不能把原对象暴露出去

```
public final class ImmutablePerson {
    private final String name;
    private final List<String> hobbies;
    
    public ImmutablePerson(String name, List<String> hobbies) {
        this.name = name;
        // 防御性拷贝，不直接引用外部传入的可变对象
        this.hobbies = new ArrayList<>(hobbies);
    }
    
    public String getName() {
        return name; // String 本身不可变，直接返回
    }
    
    public List<String> getHobbies() {
        // 返回副本，保护内部状态
        return new ArrayList<>(hobbies);
    }
}
```
防御性拷贝的坑 很多人实现不可变类时会漏掉防御性拷贝，导致不可变性被破坏：
// 错误示范
```
public final class BrokenImmutable {
    private final List<String> items;
    
    public BrokenImmutable(List<String> items) {
        this.items = items; // 危险！外部持有同一个引用
    }
    
    public List<String> getItems() {
        return items; // 危险！外部能直接修改
    }
}

// 外部可以这样破坏
List<String> list = new ArrayList<>();
list.add("a");
BrokenImmutable obj = new BrokenImmutable(list);
list.add("b"); // 对象内部状态被改了！
obj.getItems().add("c"); // 又被改了！

```

不可变类有两个核心价值：

1. 天生线程安全：状态不能改，多线程随便访问，根本不用加锁
2. 适合做缓存 key：比如 HashMap 的 key 要求 hashCode 稳定，不可变对象天然满足

当然也有代价：每次"修改"都得创建新对象，String 拼接频繁的场景内存压力不小，所以才有 StringBuilder。
## 面试追问：

提问：为什么 String 要设计成不可变的？
回答：主要三个原因。第一是安全，String 大量用于类加载、网络连接这些敏感场景，不可变能防止被恶意篡改。第二是字符串常量池能存在的前提就是不可变，多个变量指向同一个字符串对象才安全。第三是 hashCode 可以缓存，String 作为 HashMap 的 key 非常频繁，第一次算完 hashCode 后面就不用再算了。


# 28、什么是 Java 的 SPI（Service Provider Interface）机制？

SPI 是 JDK 内置的一套服务发现机制，核心思想是接口定义在调用方，实现类放在服务提供方，运行时通过配置文件动态加载。调用方完全不用知道具体实现类是什么，只要实现方按规矩在 META-INF/services 目录下放个配置文件，ServiceLoader 就能自动发现并加载。

SPI 的工作流程：

1. 调用方定义服务接口，比如 java.sql.Driver
2. 服务提供方实现接口，比如 MySQL 驱动的 com.mysql.cj.jdbc.Driver
3. 服务提供方在 jar 包的 META-INF/services/ 目录下创建以接口全限定名命名的文件
4. 文件内容写实现类的全限定名，一行一个
5. 调用方通过 ServiceLoader.load() 加载所有实现类

相当于我调用了一个我提供的一个接口，别人去实现这个接口并在模块中写好实现类的配置文件打成 jar 包，然后由我引入之后就可以使用这个实现类了。和 api 差不多只是 api 是接口和实现类都是由第三方提供，spi 则是由我提供接口第三方提供实现类。

接口和实现方已写好就是API 
接口和调用方已写好就是SPI

# 29、Java 泛型的作用是什么？
泛型的作用是把类型检查从运行时提前到编译时。编译器能在你写代码的时候就发现类型不匹配，不用等到程序跑起来才抛 ClassCastException。

泛型带来的改变： 
1）类型安全：编译期检查类型匹配，String 集合里塞不进去 Integer 
2）消除强转：取出元素时编译器自动插入类型转换代码，不用手动 cast 
3）代码复用：一个泛型类可以处理各种类型，不用为每种类型写一份代码

最直观的例子是集合类：
```
// 没泛型的时代
List list = new ArrayList();
list.add("hello");
String s = (String) list.get(0);  // 必须强转，转错了运行时才知道

// 有泛型之后
List<String> list = new ArrayList<>();
list.add("hello");
String s = list.get(0);  // 不用强转，编译器帮你搞定
list.add(123);  // 编译直接报错，塞不进去

```
泛型就是把类型参数化，统一集合中的数据类型

# 30、Java 泛型擦除是什么？

Java 编译器会在编译时擦除（移除）泛型信息，并用合适的类型替换泛型类型参数。通常情况下，编译器会用对象的上限替代这些类型参数。如果没有指定上限，则默认使用 `Object` 作为类型替代。这样，在运行时，所有的泛型信息都不再保留，称为泛型擦除。

泛型擦除的主要步骤

1. 替换类型参数：泛型中的类型参数会被它的上界（如果未定义上界，则为 `Object`）替换。例如，`List<T>` 会在编译后变成 `List<Object>`，如果 T 没有上界的话。
2. 插入类型检查和类型转换：为了确保类型安全，编译器会在需要的地方插入类型检查和类型转换。比如，如果你使用了 `List<String>`，虽然泛型信息在编译后消失了，但编译器会确保在插入、获取元素时进行相应的检查和转换。
3. 桥接方法（Bridge Methods）：在某些情况下，泛型擦除会导致子类和父类的方法签名不一致。为了保证子类和父类之间的多态性，编译器可能会自动生成一些桥接方法，用于在运行时正确地处理方法调用。

举个例子，你写了这样一段代码：
```
public <T> void printList(List<T> list) {
    for (T element : list) {
        System.out.println(element);
    }
}
```

编译后，泛型 T 被擦掉了，字节码里其实是这样的：
```
public void printList(List list) {
    for (Object element : list) {
        System.out.println(element);
    }
}
```


这就导致了几个问题：运行时拿不到泛型的实际类型、不能 `new T()`、不能 `new T[]`、不能对泛型用 `instanceof`。这些限制都是类型擦除带来的副作用。
## 扩展知识 
为什么 Java 选择类型擦除

Java 5 引入泛型的时候，线上已经跑着无数 Java 1.4 及更早版本的应用了。如果泛型在运行时也保留类型信息，意味着 JVM 要大改，老代码全部要重新编译，这推广成本太高了，八成还要被骂得很惨。
所以 Java 团队选了个折中方案：编译期做类型检查和约束，检查完就把泛型信息擦掉。这样生成的字节码和以前的格式一样，老 JVM 能跑，老代码也不用改。代价就是 Java 的泛型是伪泛型，运行时类型信息丢了。


# 31、什么是 Java 泛型的上下界限定符？

Java 泛型的上下界限定符用来限制泛型参数的类型范围，让你在保证类型安全的同时获得更大的灵活性。

`? extends T` 叫上界限定符，表示类型必须是 T 或 T 的子类，主要用于读取场景。因为你知道拿出来的东西至少是个 T，所以读取安全；但你不知道具体是哪个子类，所以没法往里塞东西。

`? super T` 叫下界限定符，表示类型必须是 T 或 T 的父类，主要用于写入场景。因为容器里装的是 T 的父类，你往里塞 T 肯定没问题；但读出来的时候只能当 Object 用，因为不确定具体类型。

看个例子就明白了：
```
// 上界：只读不写
public void process(List<? extends Number> list) {
    Number num = list.get(0);  // 读取安全，返回 Number 或其子类
    // list.add(1);            // 编译错误，不能往里加东西
}

// 下界：只写不读
public void addToList(List<? super Integer> list) {
    list.add(1);               // 写入安全，Integer 肯定能放进去
    // Integer v = list.get(0); // 编译错误，读出来只能当 Object
}
```

## 扩展知识 

### PECS 原则 
记住 PECS 原则就不会用错：Producer Extends, Consumer Super。

1. 如果你要从集合里拿东西出来用，集合就是生产者，用 extends
2. 如果你要往集合里塞东西进去，集合就是消费者，用 super

Collections.copy 方法就是个典型例子：

```
public static <T> void copy(List<? super T> dest, List<? extends T> src) {
    // src 是生产者，往外掏数据，用 extends
    // dest 是消费者，往里塞数据，用 super
}
```

### 协变和逆变 
上界限定符实现的是协变，下界限定符实现的是逆变。

协变就是子类型可以替换父类型。`List<Dog>` 可以赋值给 `List<? extends Animal>`，因为 Dog 是 Animal 的子类，类型方向是一致的。

```
List<? extends Animal> animals = new ArrayList<Dog>(); // 协变
```

逆变正好反过来，父类型可以替换子类型。`List<Animal>` 可以赋值给 `List<? super Dog>`，因为 Animal 是 Dog 的父类，类型方向是相反的。

```
List<? super Dog> dogs = new ArrayList<Animal>(); // 逆变
```

为啥要搞这么复杂？因为 Java 的泛型不像数组那样天然支持协变。`Dog[]` 可以直接赋值给 `Animal[]`，但 `List<Dog>` 赋值给 `List<Animal>` 会编译报错。有了通配符和边界限定，才能在保证类型安全的前提下实现灵活的类型转换。

### 类型擦除的影响
Java 泛型是伪泛型，编译完就把类型信息擦掉了。`List<Integer>` 和 `List<String>` 在运行时都是 `List`，靠边界限定符在编译期做检查。

上界限定符 `<T extends Number>` 擦除后会变成 Number，下界限定符擦除后变成 Object。编译器会在必要的地方插入强制类型转换，所以运行时的类型安全全靠编译期的检查来保证。

```
// 编译前
public <T extends Number> void print(T value) {
    System.out.println(value.intValue());
}

// 擦除后相当于
public void print(Number value) {
    System.out.println(value.intValue());
}
```

# 32、Java 中的深拷贝和浅拷贝有什么区别？

在 Java 中，深拷贝（Deep Copy）和浅拷贝（Shallow Copy）是两种复制对象的方式，它们的区别在于如何复制对象的引用类型成员（即对象中包含的对象）。

## 浅拷贝（Shallow Copy）

浅拷贝 只复制对象的基本数据类型字段（例如 `int`，`float`，`char` 等）以及引用类型字段的引用。也就是说，浅拷贝不会复制引用类型字段所指向的对象，而是直接复制引用本身。因此，拷贝后的对象和原对象的引用类型字段指向同一个内存地址。

特点：

1. 基本类型的字段会被复制为相同的值。
2. 引用类型的字段复制的是引用，因此原对象和复制对象共享同一个引用的对象。
3. 修改拷贝对象中引用类型字段所指向的对象，会影响原对象中的相应字段，反之亦然。

## 深拷贝（Deep Copy）

深拷贝 不仅复制对象的基本数据类型字段，还会递归地复制引用类型字段所指向的对象。即深拷贝创建的是一个全新的独立副本，原对象和拷贝对象完全不共享引用类型字段所指向的对象。

特点：

1. 基本类型的字段会被复制为相同的值。
2. 引用类型字段会被递归地复制，因此原对象和拷贝对象的引用类型字段指向不同的对象。
3. 修改拷贝对象的引用类型字段所指向的对象，不会影响原对象中的相应字段，反之亦然。

## 总结：

- **浅拷贝**：只复制原对象的基本类型字段，对于引用类型字段，只复制它们的引用（指针），因此原对象和复制对象共享同一个引用对象。
- **深拷贝**：不仅复制基本类型字段，还递归地复制引用类型字段所指向的对象，因此原对象和复制对象是完全独立的对象。

在实际应用中，如果对象包含引用类型字段，尤其是多层嵌套的对象结构，使用深拷贝可以避免共享同一个引用带来的副作用。

# 33、什么是 Java 的 Integer 缓存池？

Integer 缓存池是 JVM 为了减少小整数对象的重复创建而设计的优化机制。-128 到 127 范围内的 Integer 对象会被预先创建并缓存起来，自动装箱时直接返回缓存对象，不用每次都 new 一个新的。

这么做的原因是实际业务中大部分整数操作集中在比较小的范围，比如循环计数、状态码、数组下标这些，缓存起来能省不少内存分配和 GC 的开销。

这会导致一个经典的面试坑：

```
Integer a = 127;
Integer b = 127;
System.out.println(a == b); // true，同一个缓存对象

Integer c = 128;
Integer d = 128;
System.out.println(c == d); // false，两个不同的对象
```

所以比较 Integer 的值一定要用 `equals()`，别用 `==`。

## 扩展知识

### 缓存池实现原理

int 自动装箱时会调用 `Integer.valueOf()`，这个方法会判断值是否在缓存范围内：

```
@HotSpotIntrinsicCandidate
public static Integer valueOf(int i) {
    if (i >= IntegerCache.low && i <= IntegerCache.high)
        return IntegerCache.cache[i + (-IntegerCache.low)];
    return new Integer(i);
}
```

在范围内就直接从 IntegerCache 数组里取，不在范围就 new 一个新对象。 IntegerCache 是 Integer 的静态内部类，在类加载时就把 -128 到 high 范围内的 Integer 对象全部创建好放到数组里：

### 缓存范围可以调

下界 -128 是定死的，但上界可以通过 JVM 参数调大：

```
java -XX:AutoBoxCacheMax=1000 YourApp
```

这样 -128 到 1000 的 Integer 都会被缓存。什么时候需要调？如果你的业务里有大量的状态码、错误码集中在某个范围，调大缓存能提升性能。比如 HTTP 状态码基本在 100-599，订单状态码可能在 0-50，这些场景下扩大缓存范围是有意义的。

### 直接用 new 会绕过缓存

```
Integer a = new Integer(127);
Integer b = new Integer(127);
System.out.println(a == b); // false，new 强制创建新对象
```

`new Integer()` 在 JDK 9 被标记为 `@Deprecated`，推荐用 `Integer.valueOf()`，就是为了让开发者能享受到缓存池的优化。

## 面试官追问

提问：`Integer.valueOf(127)` 和 `new Integer(127)` 有什么区别？ 回答：valueOf 会走缓存池，127 在缓存范围内，返回的是缓存里预先创建好的对象；new Integer 不管值是多少都会在堆上创建新对象。所以 valueOf 性能更好，也是 JDK 9 之后推荐的用法，new Integer 已经被标记为过时了。

提问：String 的常量池和 Integer 的缓存池是一回事吗？ 回答：机制不一样。String 常量池在堆中，存的是字面量和 intern 进去的字符串，用的是 HashTable 结构，可以动态添加；Integer 缓存池是个静态数组，在类加载时就固定好了，只能查不能加。String 池是 JVM 层面的优化，Integer 缓存是 Java 标准库层面的优化。


# 34、Java 的类加载过程是怎样的？

类加载就是把 .class 文件的二进制数据读进内存，经过校验、转换，最终变成 JVM 能用的 Class 对象。 

二进制流不一定非得来自 .class 文件，也可以是字节码工具动态生成的、或者从网络传过来的，只要格式对，JVM 都认。 

整个类加载流程分为三大阶段：加载、连接、初始化。连接又能拆成验证、准备、解析三步，所以细分下来是 5 个阶段： 
1）加载 把二进制流读进内存，在方法区生成类的运行时数据结构，同时在堆里创建一个 Class 对象作为访问入口。 
2）验证 校验二进制流是否符合 Class 文件规范，包括魔数检查、版本号校验、元数据验证、字节码验证、符号引用验证。这一步是为了防止恶意代码搞崩 JVM。 
3）准备 给类变量（static 修饰的变量）分配内存并设置初始零值。注意这里只是零值，比如 `static int a = 123` 在准备阶段 a 的值是 0，不是 123。但如果是 `static final int a = 123`，编译期就确定了，准备阶段直接赋值 123。 
4）解析 把常量池里的符号引用替换成直接引用。符号引用就是一个字符串形式的标识，比如 `java/lang/Object`；直接引用是真正的内存地址或偏移量，能直接定位到目标。 
5）初始化 执行类构造器 `<clinit>()` 方法，这时候才真正执行 `static int a = 123` 这种赋值操作，静态代码块也是在这个阶段跑的。

Java 的类加载过程包括加载、链接和初始化三个主要步骤。

1. 在加载阶段，通过类加载器将类文件加载到内存中，生成一个 Class 对象。
2. 在链接阶段，包括验证、准备和解析三个子阶段，确保类的字节码安全并为静态变量分配内存和进行符号引用解析。
3. 最后在初始化阶段，执行类的初始化逻辑，将静态变量和静态代码块的初始化操作整合并执行。


# 35、什么是 Java 的 BigDecimal？

BigDecimal 是 Java 提供的高精度数值计算类，专门解决 float 和 double 的精度丢失问题。涉及到钱的计算，必须用 BigDecimal。

为什么 float 和 double 会丢精度？因为它们是用 IEEE 754 标准的二进制浮点数表示的，像 0.1 这种十进制小数在二进制里是无限循环小数，存储时只能截断，精度就丢了。看个经典例子：

```
System.out.println(0.1 + 0.2);  // 输出 0.30000000000000004，不是 0.3
System.out.println(1.0 - 0.9);  // 输出 0.09999999999999998，不是 0.1
```

BigDecimal 用整数加小数点位置的方式存储，能精确表示任意精度的十进制数。

```
BigDecimal a = new BigDecimal("1.0");
BigDecimal b = new BigDecimal("0.9");
System.out.println(a.subtract(b));  // 输出 0.1，精确无误
```

## 扩展知识

### 创建 BigDecimal 的正确姿势

这里有个大坑，很多人踩过：

```
// 错误写法，会引入精度问题
BigDecimal bad = new BigDecimal(0.1);
System.out.println(bad);  // 输出 0.1000000000000000055511151231257827021181583404541015625

// 正确写法一：用字符串构造
BigDecimal good1 = new BigDecimal("0.1");
System.out.println(good1);  // 输出 0.1

// 正确写法二：用 valueOf
BigDecimal good2 = BigDecimal.valueOf(0.1);
System.out.println(good2);  // 输出 0.1
```

`new BigDecimal(double)` 会把 double 的精度问题原封不动带进来，因为传进去的 0.1 在 double 阶段就已经不精确了。 `BigDecimal.valueOf` 内部会先把 double 转成 String 再构造，所以没问题。

## compareTo 比较而不是 equals

BigDecimal 的 equals 方法会同时比较值和精度（scale），所以：

```
BigDecimal a = new BigDecimal("1.0");
BigDecimal b = new BigDecimal("1.00");
System.out.println(a.equals(b));     // false，精度不同
System.out.println(a.compareTo(b));  // 0，值相等
```

比较 BigDecimal 的大小，永远用 compareTo，返回 -1、0、1 分别表示小于、等于、大于。

## 面试官追问

提问：BigDecimal 内部是怎么存储数据的？ 回答：BigDecimal 内部有两个关键字段：一个 BigInteger 类型的 intVal 存储去掉小数点后的整数值，一个 int 类型的 scale 表示小数位数。比如 123.45，intVal 存 12345，scale 存 2。运算时先对齐 scale，再用 BigInteger 做整数运算，最后调整 scale。

提问：BigDecimal.valueOf 和 new BigDecimal(String) 有什么区别？ 回答：BigDecimal.valueOf(double) 内部会先调用 Double.toString 把 double 转成字符串，再用字符串构造 BigDecimal，所以结果是精确的。new BigDecimal(String) 直接用字符串构造。两者结果一样，但 valueOf 有个小优化：对于 0 到 10 的整数有缓存，会直接返回缓存对象。

# 36、BigDecimal 为什么能保证精度不丢失？

BigDecimal 能保证精度不丢失，核心在于它压根不用浮点数那套二进制表示法，而是用整数 + 小数点位置的方式来存储数值。 内部就两个关键字段：`intVal` 是一个 BigInteger，存的是把小数点去掉后的整数；`scale` 记录小数点往左移了几位。 比如 `new BigDecimal("123.456")`：

- `intVal` 存的是 123456
- `scale` 存的是 3，表示小数点在倒数第 3 位前面

计算的时候也是纯整数运算。两个 BigDecimal 相乘，就是两个 BigInteger 相乘，然后 scale 直接相加。整数运算没有精度问题，scale 又精确记录了小数点位置，所以结果自然是精确的。


## 扩展知识

### 为什么 double 会丢精度

先看个经典的翻车现场：

```
double a = 0.1;
double b = 0.2;
System.out.println(a * b); // 输出 0.020000000000000004
```

明明是 0.1 × 0.2，结果却带了一串尾巴。问题出在 double 用的是 IEEE 754 浮点数标准，底层是二进制存储。0.1 转成二进制是个无限循环小数 `0.0001100110011...`，64 位存不下，只能截断，截断就有误差。两个有误差的数相乘，误差就被放大了。

### 使用 BigDecimal 的常见坑

1）构造时别用 double
```
// 错误写法，double 传进去时就已经丢精度了
BigDecimal bad = new BigDecimal(0.1);
System.out.println(bad);  // 0.1000000000000000055511151231257827021181583404541015625

// 正确写法，用字符串构造
BigDecimal good = new BigDecimal("0.1");
System.out.println(good);  // 0.1

```
2）比较相等用 `compareTo` 
`equals` 会同时比较值和 scale，scale 不一样就返回 false。业务上判断数值是否相等得用 `compareTo`。 
3）除法必须指定精度

# 37、使用 new String ("abc") 语句在 Java 中会创建多少个对象？

```
String s = new String("abc");
```

1. 首先，`new` 会先在堆内存中创建一个 `String` 对象（第一个对象，称它为 new String 对象吧），并让 s 引用指向该对象。
2. JVM 用字面量 `"abc"` 去字符串常量池中尝试获取 `"abc"` 对应的 String 对象的引用。 2.1 如果获取成功，则让 new String 对象引用常量池中的 `"abc"`。 2.2 如果获取失败，则在堆内存中创建一个 `"abc"` 的 String 对象（第二个对象），并把它的引用保存在字符串常量池。然后让 new String 对象引用常量池中的 `"abc"`。

所以，使用 new String 方法时，会创建 1 个或者 2 个对象。
## 扩展知识：
### intern() 方法

如果你想手动把一个字符串放进常量池，可以调用 `intern()` 方法。它的逻辑是：常量池里有就返回池中引用，没有就把当前对象的引用放进去再返回。

```
String s1 = new String("hello"); // 堆上创建对象
String s2 = s1.intern();         // 返回常量池中的引用
String s3 = "hello";             // 也是常量池中的引用
System.out.println(s2 == s3);    // true
```

但要注意，JDK 6 的 `intern()` 是把堆上的字符串复制一份到永久代，返回永久代那份的引用；JDK 7+ 则是直接把堆上对象的引用存进常量池，不复制。这个差异在某些场景下会影响 `==` 比较的结果。

### 面试官追问

提问：如果我写 `String s = "a" + "b"`，会创建几个对象？ 
回答：只创建 1 个。编译器会在编译期把 `"a" + "b"` 直接优化成 `"ab"`，字节码里看到的就是 `ldc "ab"`，运行时只会在常量池中创建一个 `"ab"` 对象。

提问：那如果是 `String s = new String("a") + new String("b")` 呢？ 
回答：最多 6 个。常量池中的 `"a"` 和 `"b"` 各 1 个，`new String("a")` 和 `new String("b")` 各 1 个，`+` 号拼接时 StringBuilder 内部还会 new 一个 char 数组，最后 `toString()` 又 new 一个 String 对象。当然如果常量池里已有 `"a"`、`"b"`，就会少几个。

# 38、Java 中 final、finally 和 finalize 各有什么区别？

这三个词长得像，但完全是不同层面的东西： 
1）`final` 是个修饰符，用来"锁死"类、方法或变量。类被 `final` 修饰就不能被继承，方法被 `final` 修饰就不能被重写，变量被 `final` 修饰就不能重新赋值。

补充：`final` 修饰的变量时分两种情况：基本类型的值不能改，引用类型的引用不能改，但对象内容可以改。

2）`finally` 是异常处理的一部分，和 `try-catch` 配合使用。不管 `try` 块里有没有抛异常，`finally` 块都会执行，通常用来释放资源、关闭连接这类收尾工作。

3）`finalize()` 是 `Object` 类里的一个方法，JVM 在回收对象之前会调用它，让对象有机会做最后的清理。但这玩意儿已经被废弃了，JDK 9 开始标记为 `@Deprecated`，JDK 18 直接标记为 `forRemoval`，别用它。

## 扩展知识：
### finally 的执行时机

正常情况下 `finally` 一定会执行，但有几种例外：

1. `try` 块里调用了 `System.exit()`，JVM 直接退出了，`finally` 没机会跑。
2. `try` 块所在的线程被 kill 掉了，比如守护线程随着主线程结束而终止。
3. JVM 崩溃了，比如 Native 代码段错误。

另外有个常见坑：不要在 `finally` 里写 `return`，它会覆盖 `try` 或 `catch` 里的返回值。

## 面试官追问

提问：`final` 修饰的变量一定是线程安全的吗？ 
回答：不一定。`final` 只保证引用不变，不保证对象内容不变。如果 `final` 修饰的是个 `ArrayList`，多个线程同时往里加元素照样会出问题。想要线程安全得用 `ConcurrentHashMap` 这类并发容器，或者用不可变对象。

提问：`finally` 块里的代码一定比 `return` 语句后执行吗？ 
回答：`finally` 是在 `return` 语句执行之后、方法真正返回之前执行的。如果 `try` 里有 `return`，JVM 会先把返回值存起来，然后跑 `finally`，最后再把存好的值返回。所以 `finally` 里修改局部变量不会影响返回值，但 `finally` 里写 `return` 会直接覆盖。

提问：为什么 `String` 类要设计成 `final` 的？ 
回答：主要是安全性和性能。`String` 不可变才能安全地作为 `HashMap` 的 `key`，`hashCode` 可以缓存起来不用每次都算。类加载器用 `String` 来定位类，如果 `String` 能被子类篡改，整个安全模型就崩了。还有字符串常量池的复用也依赖不可变性，要是能改内容，池里的字符串被改了其他引用全乱套。

# 39、为什么在 Java 中编写代码时会遇到乱码问题？

乱码的根本原因就一个：编码和解码用的字符集不一致。你用 UTF-8 把字符编成字节，别人拿 GBK 来解，解出来的当然是乱七八糟的东西。

Java 里最常见的乱码场景有这几个：

1. 读写文件时没指定编码，JVM 用了操作系统默认编码。Windows 中文版默认 GBK，Linux 默认 UTF-8，同一份代码在不同机器上跑就可能乱。
2. HTTP 请求响应没设置 Content-Type 的 charset，浏览器和服务器各猜各的编码。
3. 数据库连接串没指定 characterEncoding，JDBC 驱动和数据库字符集对不上。
4. 源代码文件本身的编码和编译器设置的编码不一致，编译出来的 class 文件里的字符串字面量就是乱的。


Unicode 标准通过分离字符集（character set）和编码（encoding）的概念，提供了一种灵活的方式来表示全球范围内的文字和符号。让我们逐步解释这一点：

## 1. 字符集 vs. 编码

- **字符集（Character Set）**：是一组抽象字符的集合。每个字符都有一个唯一的代码点（code point），例如字母 “A” 对应的代码点是 U+0041。字符集只定义了符号本身，而不涉及它们在计算机内存中的存储方式。
- **编码（Encoding）**：是将字符集中的代码点转换为字节序列的规则。编码决定了如何将抽象的字符具体存储或传输。例如，UTF-8、UTF-16 都是 Unicode 字符集的不同编码方式。

## 2. 传统编码的耦合

在 Unicode 出现之前，字符集和编码通常是紧密耦合的。例如：

- **ASCII**：是一种字符集，也是一种编码。ASCII 字符集只包含 128 个字符，每个字符都直接对应一个 7 位的二进制数。
- **ISO 8859-1（Latin-1）**：是另一个字符集和编码的例子，扩展了 ASCII，包含了 256 个字符，每个字符对应一个 8 位的字节。

在这些传统系统中，字符集和编码是不可分的：一个特定的字符集只能通过一种特定的编码方式来表示。

## 3. Unicode 的解耦

Unicode 将字符集和编码分离：

- **Unicode 字符集**：定义了全球所有文字和符号的代码点。每个字符都有一个唯一的代码点，例如汉字 “你” 的代码点是 U+4F60。
- **Unicode 编码**：定义了如何将这些代码点转换为字节。常见的编码有：
    - **UTF-8**：可变长度编码，使用 1 到 4 个字节来表示一个代码点。
    - **UTF-16**：也可变长度，使用 2 或 4 个字节表示一个代码点。
    - **UTF-32**：固定长度编码，使用 4 个字节表示一个代码点。

这种设计的好处是，字符集和编码是独立的。Unicode 字符可以通过多种不同的编码来表示，这样就能根据应用场景选择最合适的编码方式。例如，UTF-8 在大多数情况下更节省空间，因为它对常见的字符使用较少的字节，而 UTF-32 对于处理固定宽度的字符数据更方便。

## 4. 总结

解耦意味着字符集的设计和字符的存储方式是独立的，这给了我们更多的灵活性。我们可以统一使用 Unicode 字符集来表示所有文字，同时根据不同的需求选择不同的编码方式来存储和传输这些字符。这种解耦极大地促进了全球化软件的发展，使得同一个字符集可以适应不同的编码需求。


# 40、为什么 JDK 9 中将 String 的 char 数组改为 byte 数组？

核心原因就是节省内存。

JDK 9 之前，String 底层是 `char[]`，用 UTF-16 编码，每个字符固定占 2 个字节。但实际上大量应用场景里，字符串都是纯英文或数字，比如 URL、JSON 的 key、日志内容，这些用 1 个字节就够了，硬塞 2 个字节纯属浪费。

JDK 9 引入了 **Compact Strings** 优化，底层改成 `byte[]`，同时加了一个 `coder` 字段来标记编码方式。如果字符串里全是 Latin-1 字符，就用单字节存储；如果有中文或其他非 Latin-1 字符，才切换到 UTF-16 双字节。

举个例子，存储字符串 `"Hello"` 这 5 个字符： JDK 8 用 char 数组，每个字符 2 字节，一共 10 字节 JDK 9+ 用 byte 数组 + Latin-1 编码，每个字符 1 字节，一共 5 字节 内存直接省了一半：

## String 源码对比

JDK 8 的 String 实现：

```
public final class String {
    private final char[] value;
    // ...
}
```

JDK 9+ 的 String 实现：

```
public final class String {
    private final byte[] value;
    private final byte coder; // 0 = Latin-1, 1 = UTF-16
    // ...
}
```

`coder` 字段只有两个取值：`LATIN1 = 0` 和 `UTF16 = 1`。JVM 在创建字符串时会自动判断内容，选择合适的编码。

## 面试官追问

提问：如果一个字符串里既有英文又有中文，用什么编码存储？

回答：用 UTF-16。JVM 在创建字符串时会扫描所有字符，只要有一个字符超出 Latin-1 范围，整个字符串就用 UTF-16 编码。不存在混合编码的情况，要么全是 Latin-1，要么全是 UTF-16。

# 41、如何在 Java 中调用外部可执行程序或系统命令？

Java 提供了两种方式调用外部程序：`Runtime.exec()` 和 `ProcessBuilder`。两者都是创建子进程来执行命令，`ProcessBuilder` 功能更强，推荐使用。

## Runtime.exec() 方式

Runtime 是最简单的方式，一行代码就能执行命令：

```
try {
    // 执行命令
    Process process = Runtime.getRuntime().exec("notepad.exe");
    // 等待外部程序结束
    int exitCode = process.waitFor();
    // 检查执行结果
    if (exitCode == 0) {
        System.out.println("命令成功执行");
    } else {
        System.out.println("命令执行失败");
    }
} catch (IOException | InterruptedException e) {
    e.printStackTrace();
}
```

exec 方法返回一个 Process 对象，可以通过它获取命令的输出、错误信息和退出码。`waitFor` 方法会阻塞当前线程，直到子进程执行完毕。

## ProcessBuilder 方式

`ProcessBuilder` 比 `Runtime.exec()` 更灵活，可以设置工作目录、环境变量、重定向输入输出：

ProcessBuilder 的使用流程：

1. 创建 ProcessBuilder 对象，传入命令和参数
2. 配置工作目录、环境变量、重定向等
3. 调用 `start()` 启动子进程
4. 读取子进程的输出流和错误流
5. 调用 `waitFor()` 等待子进程结束，获取退出码

## 两种方式的区别

`Runtime.exec()` 底层其实也是调用 ProcessBuilder，属于简化版 API。ProcessBuilder 的优势在于：

1. 可以设置工作目录：`directory()` 方法
2. 可以修改环境变量：`environment()` 方法返回一个 Map，直接改就行
3. 可以合并标准输出和错误输出：`redirectErrorStream(true)`
4. 支持重定向到文件：`redirectOutput()`、`redirectInput()`

```
ProcessBuilder pb = new ProcessBuilder("python", "script.py");
pb.directory(new File("/home/app"));        // 设置工作目录
pb.environment().put("JAVA_HOME", "/usr/lib/jvm/java-11"); // 设置环境变量
pb.redirectErrorStream(true);              // 合并错误流到标准输出
Process p = pb.start();
```

无论是 ProcessBuilder 还是 Runtime.exec()，它们的底层机制都是启动一个新的操作系统进程。这意味着它们都会在操作系统层面创建一个新的进程，与调用它们的 Java 进程独立运行。

# 42、如果一个线程在 Java 中被两次调用 `start()` 方法，会发生什么？

直接抛 `IllegalThreadStateException`。Java 规定一个 Thread 对象只能调用一次 `start()`，第二次调用时线程状态已经不是 NEW 了，JVM 会拒绝启动并抛异常。

线程调用 `start()` 后状态从 NEW 变成 RUNNABLE，执行完 `run()` 方法后变成 TERMINATED。不管是 RUNNABLE 还是 TERMINATED，再调 `start()` 都会因为 `threadStatus != 0` 而抛异常。

线程状态是单向流转的，一旦离开 NEW 状态就回不去了。这跟操作系统线程的设计有关：一个线程执行完毕后，它的栈空间、寄存器上下文都被回收了，没法复活。

## 扩展知识

### Java 线程的 6 种状态

Java 在 `Thread.State` 枚举里定义了 6 种线程状态：

1. `NEW`：线程对象刚创建，还没调 `start()`
2. `RUNNABLE`：调了 `start()` 之后进入，包含了操作系统层面的 Ready 和 Running 两种状态。因为 JVM 不区分“等待 CPU 时间片”和“正在执行”，统一叫 RUNNABLE
3. `BLOCKED`：等待获取 `synchronized` 锁时进入，拿到锁就回到 RUNNABLE
4. `WAITING`：调用 `Object.wait()`、`Thread.join()`、`LockSupport.park()` 后进入，必须被其他线程显式唤醒
5. `TIMED_WAITING`：和 WAITING 类似，但指定了超时时间，比如 `Thread.sleep(1000)`、`Object.wait(1000)`，时间到了自动醒
6. `TERMINATED`：`run()` 执行完毕或者抛了未捕获异常，线程生命周期结束

这里有个细节：`Blocked`、`Waiting`、`Timed_Waiting` 在操作系统层面都是休眠状态，区别只是唤醒条件不同。

### 操作系统线程 vs Java 线程状态

操作系统的线程只有 5 种状态：New、Ready、Running、Blocked、Terminated。

Java 把 Ready 和 Running 合并成了 RUNNABLE，原因是 JVM 跑在用户态，根本感知不到线程有没有真正拿到 CPU。一个线程从就绪变成运行再被抢占回就绪，这些切换发生在操作系统内核，JVM 层面看到的始终是“可以跑”。

另外 Java 把 Blocked 细分成了 BLOCKED、WAITING、TIMED_WAITING 三种，方便开发者排查问题。`jstack` 打出来的线程堆栈，一眼就能看出线程卡在在哪了。

### 想复用线程怎么办

既然 Thread 对象不能重复 `start()`，那想复用线程该怎么办？用线程池。

线程池里的工作线程不是执行完一个任务就销毁，而是在一个 while 循环里不断从任务队列取任务执行。这些线程始终处于 RUNNABLE 状态，执行完任务后不会变成 TERMINATED，而是继续等待下一个任务。


# 43、栈和队列在 Java 中的区别是什么？

栈和队列的区别

- 栈：先进后出，操作的是同一端
- 队列：先进先出，一端进另一端出

栈和队列在 Java 中的实现

- 栈：`Stack`、双端队列 `Deque`（`LinkedList`、`ArrayDeque`）
- 队列：`Queue`（`LinkedList`）

使用场景

- 栈：函数调用
- 队列：消息队列

## 扩展知识 
别用 `java.util.Stack` 
很多人写栈直接用 `Stack<E>` 类，这是个历史遗留问题。`Stack` 继承自 `Vector`，`Vector` 的所有方法都加了 `synchronized`，单线程场景下白白损耗性能。而且 `Stack` 继承了 `Vector` 的 `get(int index)` 方法，可以随机访问中间元素，这完全违背了栈的语义。

JDK 官方文档都建议用 `Deque` 代替 `Stack`：

```
// 不推荐
Stack<String> stack = new Stack<>();

// 推荐
Deque<String> stack = new ArrayDeque<>();
```

`ArrayDeque` 内部用数组实现，没有同步开销，`push/pop` 都是 O (1)，比 `Stack` 快得多。


# 44、Java 的 Optional 类是什么？它有什么用？

在 Java 中，`Optional` 类是 Java 8 引入的一个容器类，主要用于表示一个值可能存在也可能不存在的情况。它为处理 `null` 值提供了一种更优雅的方式，避免直接使用 `null` 引发的空指针异常（`NullPointerException`）。

# 45、Java 的 I/O 流是什么？

Java 的 I/O 流就是一套用来读写数据的类库，程序通过它从文件、网络等地方读数据进来，或者把数据写出去。 

I/O 流按数据单位分成两大类：字节流和字符流。 

字节流处理的是 8 位的原始字节，适合处理图片、视频、压缩包这类二进制文件，核心类是 InputStream 和 OutputStream。

字符流处理的是 16 位的 Unicode 字符，专门用来读写文本文件，核心类是 Reader 和 Writer。

# 46、什么是 Java 的网络编程？

Java 网络编程就是用 `java.net` 包提供的类来实现网络通信，最核心的就是 Socket 编程。客户端用 Socket 连接服务器，服务器用 ServerSocket 监听端口接收连接，双方通过输入输出流收发数据。

TCP 通信的基本流程是这样的：服务端先创建 ServerSocket 绑定端口开始监听，客户端创建 Socket 指定服务端 IP 和端口发起连接，服务端 accept 方法返回一个新的 Socket 代表这个连接，之后双方通过各自 Socket 的输入输出流进行通信，用完后关闭连接。

# 47、Java 中的基本数据类型有哪些？

整型四兄弟按大小排列：`byte` 占 1 字节存小数字，`short` 占 2 字节基本没人用，`int` 占 4 字节是最常用的默认整数类型，`long` 占 8 字节用来存大数字，赋值时要加 L 后缀。

浮点型两种：`float` 占 4 字节要加 F 后缀，`double` 占 8 字节是默认的小数类型。金融场景别用这俩，精度会丢，老老实实使用 `BigDecimal`。

`char` 占 2 字节存一个 Unicode 字符，底层就是个无符号整数，范围 0 到 65535。

`boolean` 表示真假，JVM 规范没设定死大小，实际运行时通常占 1 字节，数组里每个元素也是 1 字节。

## 扩展知识：
### 类型转换的坑

小转大没问题，自动提升。大转小要强转，可能丢数据。

整型和浮点型运算时，整型会先提升成浮点型。两个 int 相除想要小数结果，必须先把其中一个转成 double。

### 浮点数为什么会丢精度

`float` 和 `double` 用 IEEE 754 标准存储，把小数转成二进制科学计数法。问题是很多十进制小数转不成有限的二进制小数，比如 0.1 在二进制里是无限循环的，只能截断存储，所以会有精度误差。

### 基本类型和包装类型的区别

基本类型直接存值，放在栈上或者对象里，访问快。包装类型 `Integer`、`Double` 这些是对象，存在堆上，有对象头的开销，一个 `Integer` 至少占 16 字节，而 `int` 只占 4 字节。

但包装类型能存 `null`，能放进泛型集合里，基本类型不行。自动装箱拆箱让两者可以互相赋值，但要注意 `null` 拆箱会抛 `NullPointerException`。

## 面试官追问

提问：`int` 和 `Integer` 在内存里有什么区别？ 
回答：`int` 就存 4 个字节的原始值，没有任何额外开销。`Integer` 是对象，在 64 位 JVM 上光对象头就占 12 字节，加上 4 字节存实际值，再对齐到 8 字节的倍数，一个 `Integer` 至少 16 字节，是 `int` 的 4 倍。大量数值计算时用 `int` 数组性能比 `ArrayList<Integer>` 好得多，内存也省得多。

提问：为什么说浮点数不能用 `==` 比较？ 
回答：因为精度误差的存在，两个理论上相等的浮点数在内存里可能差一点点。比如 `0.1 + 0.2 != 0.3` 在 Java 里是 true。正确做法是比较差值的绝对值是否小于一个很小的阈值，像 `Math.abs(a - b) < 1e-9` 这样。或者干脆用 `BigDecimal` 的 `compareTo` 方法。

提问：`byte` 类型做加法会发生什么？
回答：两个 `byte` 相加结果自动提升成 `int`。如果把结果赋回给 `byte` 变量，必须强转，不然编译不过：

```
byte a = 1, b = 2;
byte c = a + b;        // 编译错误
byte c = (byte)(a + b); // 正确
```

这是因为 JVM 的整数运算指令只有 `int` 和 `long` 两种，`byte` 和 `short` 运算时先转成 `int` 计算。

# 48、什么是 Java 中的自动装箱和拆箱？

自动装箱就是 Java 编译器自动把基本类型转成对应的包装类型，比如 `int` 变成 `Integer`；自动拆箱则反过来，把包装类型自动转成基本类型。

这俩机制是 Java 5 引入的，目的很简单：让代码写起来更顺手。以前往集合里塞个数字还得手动 `new Integer(10)`，现在直接塞 `10` 就行了。

装箱和拆箱的转换过程：

1. 基本类型 `int` 通过 `Integer.valueOf()` 转换为 `Integer` 对象
2. `Integer` 对象通过 `intValue()` 转换回 `int` 基本类型
3. 集合类如 `ArrayList<Integer>` 只能存对象，所以 `add(10)` 时会自动装箱
4. 从集合取出做算术运算时会自动拆箱

## 扩展知识

### Integer 缓存池的坑

这是面试高频考点。`Integer.valueOf()` 内部有个缓存池，默认缓存 `-128` 到 `127` 的对象。在这个范围内，装箱拿到的是同一个对象；超出这个范围，每次都 new 一个新对象。

提问：三目运算符里的自动拆箱有什么坑？ 回答：当三目运算符的两个分支一个是基本类型、一个是包装类型时，编译器会把包装类型拆箱成基本类型做统一。如果这个包装类型是 `null`，直接 NPE。

```
Integer a = null;
int b = true ? a : 0; // a 被拆箱，NPE
```

解决办法是保证两边类型一致，要么都是包装类型，要么确保不为 null。

# 49、什么是 Java 中的迭代器（Iterator）？

迭代器就是 java 集合框架提供的一种用来遍历集合元素的接口。可以遍历和修改集合的元素（set，map）。

核心方法就三个：

1. `hasNext()` 判断还有没有下一个元素
2. `next()` 取出下一个元素
3. `remove()` 删除刚刚取出的那个元素

```
List<String> list = new ArrayList<>(Arrays.asList("A", "B", "C"));
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String item = it.next();
    if ("B".equals(item)) {
        it.remove(); // 安全删除，不会报错
    }
}
```

为什么要用 Iterator 而不是普通 for 循环删除？因为在遍历过程中用 `list.remove()` 直接删元素会触发 fail-fast 机制，抛 `ConcurrentModificationException`。Iterator 的 `remove()` 内部会同步修改计数器，所以不会报错。

# 50、Java 运行时异常和编译时异常之间的区别是什么？

编译时异常是指在编写程序时编译器检查出来的异常，需要显式地进行处理，用 try-catch 捕获或者 throw 抛出。常见的编译异常，如 FileNotFoundException、IOException 等。 运行时异常，是在程序运行时抛出的异常，需要在代码编写时处理好逻辑，减少运行时异常。常见的运行时异常如算数异常、空指针异常，数组下标越界异常等。

Java 异常继承体系： 
1）`Throwable` 是顶层父类 
2）`Throwable` 分为 `Error` 和 `Exception` 两个子类 
3）`Error` 表示系统级错误，如 `OutOfMemoryError`、`StackOverflowError`，程序无法处理 
4）`Exception` 分为两类：

- `RuntimeException` 及其子类：运行时异常，不强制处理
- 其他 `Exception` 子类：编译时异常，必须处理 

5）常见运行时异常：`NullPointerException`、`ArrayIndexOutOfBoundsException`、`ClassCastException` 
6）常见编译时异常：`IOException`、`SQLException`、`FileNotFoundException`

## 面试官追问

提问：`Exception` 和 `Error` 有什么区别？ 
回答：`Error` 表示系统级严重错误，JVM 自己都扛不住的那种，比如 `OutOfMemoryError` 内存炸了、`StackOverflowError` 栈溢出。这类问题程序基本没法处理，只能让运维介入或者重启。`Exception` 是程序级异常，设计上就是让程序员捕获处理的。两者都继承自 `Throwable`，但设计目的完全不同。

提问：`catch` 多个异常时顺序有讲究吗？ 
回答：有讲究，子类异常必须写在父类前面。比如 `FileNotFoundException` 是 `IOException` 的子类，如果 `IOException` 写前面，`FileNotFoundException` 的 catch 块永远走不到，编译器会直接报错。原则就是从具体到宽泛，先捕获小的再捕获大的。

# 51、什么是 Java 中的继承机制？

继承是 Java 面向对象的核心特性，允许子类复用父类的字段和方法，用 `extends` 关键字建立继承关系。Java 只支持单继承，一个类最多只能有一个直接父类，但可以通过继承链形成多层结构。
子类能继承父类的 `public` 和 `protected` 成员，`private` 成员虽然存在于子类对象的内存空间里，但子类代码访问不了，只能通过父类提供的 `public/protected` 方法间接操作。

子类构造方法执行前，必须先调用父类构造方法。如果父类有无参构造，编译器会自动加上 `super()`；如果父类只有带参构造，子类必须显式调用 `super(参数)`，否则编译报错。
## 扩展知识 ：
### super 关键字的用法

super 有三个核心用途： 1）调用父类构造方法，必须放在子类构造方法第一行

```
public Dog(String name, int age) {
    super(name); // 调用 Animal(String name)
    this.age = age;
}
```

2）调用父类被重写的方法

```
@Override
public void eat() {
    super.eat(); // 先执行父类逻辑
    System.out.println("Dog eats bones");
}
```

3）访问父类被隐藏的字段，当子类定义了同名字段时用 super 区分。

# 52、什么是 Java 的封装特性？

封装就是把数据和操作数据的方法绑在一起，对外只暴露必要的接口，内部实现细节藏起来不让外面直接碰。Java 通过访问修饰符实现封装，字段用 `private` 藏起来，通过 `public` 的 getter/setter 方法控制访问。

```
public class BankAccount {
    private double balance; // 余额不能让外面随便改

    public double getBalance() {
        return balance;
    }

    public void deposit(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("存款金额必须大于0");
        }
        this.balance += amount;
    }

    public void withdraw(double amount) {
        if (amount > balance) {
            throw new IllegalArgumentException("余额不足");
        }
        this.balance -= amount;
    }
}
```

上面的 `BankAccount` 就是典型的封装。balance 字段用 private 修饰，外部代码没法直接写 `account.balance = -100` 把余额改成负数。想操作余额只能走 `deposit` 和 `withdraw` 方法，这两个方法里做了合法性校验，保证数据始终处于合法状态。

封装的核心价值在于“控制”：你控制了数据怎么被读取、怎么被修改，就控制住了数据的正确性。

## 扩展知识：
### 四种访问修饰符

Java 提供了 4 种访问级别，从严到宽依次是：

|修饰符|本类|同包类|子类|任意类|
|---|---|---|---|---|
|private|✓|×|×|×|
|默认（不写）|✓|✓|×|×|
|protected|✓|✓|✓|×|
|public|✓|✓|✓|✓|

实际项目里，字段基本都是 private，方法根据是否需要对外暴露选择 public 或 private。protected 用得少，主要是给子类留的扩展点。默认访问级别在框架内部类之间用得多，比如 Spring 很多内部实现类就是包级别访问。

### 封装不只是 getter/setter

很多人以为封装就是字段 private 然后生成一堆 getter/setter，这其实是对封装的误解。如果每个字段都无脑暴露 getter/setter，那跟直接 public 有什么区别？

真正的封装是暴露行为而不是数据。比如订单类，不应该暴露 `setStatus()` 让外面随便改状态，而应该提供 `pay()`、`ship()`、`cancel()` 这些业务方法，方法内部控制状态流转。

### 封装与不可变对象

封装的极致形态是不可变对象。字段全 `private final`，不提供任何 setter，对象一旦创建就不能修改。`String`、`Integer`、`LocalDate` 都是这种设计。

不可变对象天然线程安全，不用加锁，适合做缓存 key、Map 的 key、跨线程传递的数据。缺点是修改属性要创建新对象，频繁修改场景下 GC 压力大。

### 封装与 Lombok

实际项目里很少手写 getter/setter，都用 Lombok 自动生成：

```
@Getter
@Setter
public class User {
    private String name;
    private int age;
}

// 不可变对象用 @Value
@Value
public class Point {
    int x;
    int y;
}
```

Lombok 编译时生成字节码，不影响运行时性能。但要注意 `@Data` 会同时生成 getter、setter、equals、hashCode、toString，有时候你并不想暴露 setter，用 `@Getter` 加 `@AllArgsConstructor` 更精确。

# 53、Java 中的访问修饰符有哪些？

Java 有 4 种访问修饰符，用来控制类、字段、方法和构造函数的可见范围，从宽到严依次是：`public`、`protected`、默认（不写）、`private`。

|修饰符|当前类|同一包内|子类（不同包）|其他包|
|---|---|---|---|---|
|public|是|是|是|是|
|protected|是|是|是|否|
|默认|是|是|否|否|
|private|是|否|否|否|

## 扩展知识

### 为什么需要访问控制

写代码不做访问控制，所有字段和方法全暴露出去，后果很严重。比如你写个 User 类，password 字段设成 public，别人拿到对象就能 `user.password = "123"` 随便改，连校验逻辑都绕过去了。

访问修饰符本质上是在做信息隐藏：把不该暴露的细节藏起来，只留必要的接口给外部。好处有三个： 
1）降低耦合：外部代码只依赖公开接口，内部实现随便改，不影响调用方 
2）保护数据：敏感字段用 private 锁死，必须通过 getter/setter 走校验逻辑 
3）减少心智负担：看一个类只需要关注 public 方法就行，private 的东西压根不用管

### protected 的特殊性

`protected` 是最容易理解错的修饰符。很多人以为 protected 就是“子类可见”，实际上它是**同包可见 + 子类可见**，同包优先级更高。

举个例子，A 类在 `com.a` 包，有个 protected 方法 `foo()`：

```
package com.a;
public class A {
    protected void foo() {}
}
```

B 类在同一个包 `com.a`，不是 A 的子类，但可以直接调用 `foo()`：

```
package com.a;
public class B {
    void test() {
        new A().foo(); // 编译通过，同包可见
    }
}
```

C 类在 `com.b` 包，继承了 A，只能通过继承关系访问：

```
package com.b;
import com.a.A;
public class C extends A {
    void test() {
        foo();            // 编译通过，通过继承访问
        new A().foo();    // 编译失败！不能通过父类实例访问
    }
}
```

注意最后一行，即使 C 是 A 的子类，也不能 new 一个 A 然后调用它的 protected 方法。protected 只保证子类能访问自己继承来的那份，不能访问别的父类实例上的。

# 54、Java 中静态方法和实例方法的区别是什么？

核心区别一句话：静态方法属于类，不需要对象就能调用；实例方法属于对象，必须先 new 出来才能调用。

静态方法用 `static` 修饰，通过类名直接调用，比如 `Math.sqrt(4)`。它在类加载时就存在了，不依赖任何对象实例。正因为不依赖对象，所以静态方法里不能用 `this`，也不能直接访问实例变量和实例方法。

实例方法不带 `static`，必须通过对象调用，比如 `user.getName()`。它能访问当前对象的实例变量，也能调用静态方法和静态变量，权限比静态方法大。

举两个典型例子：

```
// 静态方法：工具类，不需要状态
public class StringUtils {
    public static boolean isEmpty(String str) {
        return str == null || str.length() == 0;
    }
}
// 调用：StringUtils.isEmpty(name)

// 实例方法：需要操作对象状态
public class Counter {
    private int count = 0;
    public void increment() {
        count++; // 依赖实例变量
    }
}
// 调用：new Counter().increment()
```

## 扩展知识

### 静态方法不支持多态

这是很多人忽略的点。静态方法在编译期就绑定了，不走虚方法表，所以即使子类定义了同签名的静态方法，调用时也不会有多态效果。

```
class Parent {
    static void say() { System.out.println("Parent"); }
}
class Child extends Parent {
    static void say() { System.out.println("Child"); }
}

Parent p = new Child();
p.say(); // 输出 Parent，不是 Child！
```

这里 `p.say()` 看的是变量声明类型 `Parent`，不是运行时类型 `Child`。用对象调用静态方法本身就不推荐，IDE 会给警告，应该写成 `Parent.say()`，意图更清晰。

### 静态方法能被“隐藏”但不能被“重写”

父类有个静态方法，子类定义一个同签名的静态方法，这叫隐藏，不叫重写。区别在于： 1）重写：运行时看实际类型，走多态 2）隐藏：编译时看声明类型，静态绑定

面试问“静态方法能重写吗”，标准答案是不能。子类的同名静态方法只是隐藏了父类的，用 `@Override` 注解会编译报错。

### 为什么静态方法不能用 this

`this` 是 JVM 隐式传给实例方法的第一个参数，指向当前对象。

```
public void foo() {
    System.out.println(this);
}
```

编译后 foo 方法的局部变量表第 0 槽就是 this。静态方法压根没有这个隐式参数，所以用 `this` 语义上就讲不通，编译器直接禁止。

### 什么时候用静态方法

实际开发中，静态方法主要用在这几个场景： 1）工具类：比如 Apache Commons 的 `StringUtils`、`CollectionUtils`，方法都是 static 的，不需要维护状态，直接类名调用 2）工厂方法：`Integer.valueOf()`、`LocalDate.now()` 这种，通过静态方法创建对象，可以控制实例创建逻辑、做缓存等 3）入口方法：`main` 方法必须是 static，因为程序启动时还没有对象 4）函数式接口的默认实现：Java 8 的 `Comparator.comparing()` 这种静态工厂方法

不该用静态方法的场景：需要维护状态、需要多态、需要依赖注入。把有状态的逻辑写成静态方法是代码坏味道，测试也不好 mock。


# 55、Java 中 for 循环与 foreach 循环的区别是什么？

`for` 循环是传统循环结构，能完全控制循环的初始化、条件判断和步进；`foreach` 是 Java 5 引入的增强型 for 循环，专门用来遍历数组或实现了 `Iterable` 接口的集合，语法更简洁但功能上有限制。

**for 循环的核心能力：**

1. 可以自定义起点、终点、步长，正序、倒序、隔一个取一个都可以
2. 能通过索引直接访问和修改元素
3. 循环过程中可以增删集合元素，自己控制好索引就行

**foreach 循环的核心能力：**

1. 语法简洁，不用写初始化、条件、步进那套模板代码
2. 拿不到当前索引，只能顺序读取每个元素
3. 遍历过程中不能修改集合结构，否则直接抛 `ConcurrentModificationException`

```
List<String> names = Arrays.asList("Alice", "Bob", "Charlie");
for (String name : names) {
    System.out.println(name);
}
```

## 面试官追问

提问：为什么 foreach 遍历 List 时调用 `list.remove()` 会报错，但遍历数组时修改元素却没事？ 回答：数组没有 `modCount` 机制，foreach 遍历数组编译后就是普通的索引循环，改元素值不影响遍历过程。集合的 foreach 编译后用的是 `Iterator`，`ArrayList` 的迭代器每次 `next()` 都会校验 `modCount` 有没有被外部修改过，直接 `list.remove()` 会改 `modCount` 但不更新迭代器内部的 `expectedModCount`，下次 `next()` 就会发现对不上，抛出 `ConcurrentModificationException`。这是 fail‑fast 机制，防止并发修改导致数据错乱。

提问：遍历 LinkedList 时用 for 循环和 foreach 性能差多少？ 
回答：差距非常大。`for` 循环用 `get(i)` 访问 `LinkedList`，每次都要从链表头或尾遍历到目标位置，单次 O(n)，遍历整个链表就是 O(n²)。10 万个元素的链表，for 循环可能要跑好几秒。`foreach` 用迭代器内部维护当前节点引用，`next()` 直接拿下一个节点，单次 O(1)，整体 O(n)，几毫秒就完事。实际项目里遍历 `LinkedList` 一定要用 foreach 或迭代器，用索引访问就是给自己挖坑。

# 56、什么是 Java 中的双亲委派模型？

一句话定义： 双亲委派模型（Parent Delegation Model）是 Java 类加载器之间的协作规则：一个类加载器收到类加载请求，优先向上委派给父加载器；父加载器找不到，才由自己尝试加载。它不是强制语法，是推荐实现方式；父子是组合关系，不是继承。

完整流程：
1. 收到加载请求，先在自己已加载缓存里查找，已经加载过就直接返回；
2. 没有，则把请求交给父加载器；一路向上委托，直到启动类加载器；
3. 父加载器在自己的搜索范围内找不到该类，返回失败；
4. 回到子加载器，子加载器再尝试自己加载这个类；
5. 成功就定义这个类，失败抛出 `ClassNotFoundException`。

# 57、Java 中 `wait()` 和 `sleep()` 的区别？

1. `sleep` 是 `Thread` 类的方法，让出 CPU 给其他线程，**不释放锁资源**；`sleep(1000)` 等待超时后自动恢复。
2. `wait` 是 `Object` 类的方法，让出 CPU，**同时释放锁资源**；带超时的 `wait(1000)` 超时或者被唤醒，无参 `wait()` 会一直等待，需要 `notify` / `notifyAll` 唤醒。`wait` 必须在 `synchronized` 中使用，否则抛出 `IllegalMonitorStateException`。

```
// wait() 必须在 synchronized 里面
synchronized (lock) {
    while (!condition) {
        lock.wait(); // 释放 lock，进入等待队列
    }
    // 被唤醒后重新获得 Lock，继续执行
}

// sleep() 随便在哪用
Thread.sleep(1000); // 睡 1 秒，如果持有锁，锁不会释放
```

wait / notify 的协作流程：

1. 线程 A 获取 lock 对象的锁
2. 线程 A 检查条件不满足，调用 `lock.wait()`
3. 线程 A 释放锁，进入 lock 的等待队列
4. 线程 B 获取 lock 的锁
5. 线程 B 修改条件，调用 `lock.notify()`
6. 线程 A 被唤醒，重新竞争 lock 的锁
7. 线程 A 获得锁后从 `wait()` 返回，继续执行

## 面试官追问

提问：`wait()` 被唤醒后是直接执行还是要重新竞争锁？ 
回答：要重新竞争锁。`notify()` 只是把线程从等待队列移到锁的竞争队列，被唤醒的线程还得跟其他线程抢锁，抢到了才能从 `wait()` 返回继续执行。所以 `notify()` 之后，被唤醒的线程不一定马上执行。

提问：`notify()` 和 `notifyAll()` 怎么选？ 
回答：绝大多数场景用 `notifyAll()` 更安全。`notify()` 只唤醒一个线程，如果等待队列里有多个线程等不同条件，唤醒的那个可能条件还是不满足，继续 `wait`，其他满足条件的线程反而没被唤醒，整体就卡住了。`notifyAll()` 把所有线程都唤醒，各自检查条件，满足的继续跑，不满足的接着等。性能损耗其实不大，安全性高得多。

# 58、Java 和 Go 的区别

1. 语言设计理念 Java 是一个面向对象编程语言，具有封装、继承、多态三个特性，它运行在 JVM 上，实现了“编写一次，到处运行”的特点。目标是建立一个高度灵活和可扩展性的平台。Go 是一种注重简洁性和高效性的编程语言，主要面向系统级编程和并发处理。
2. 并发模型 Java 的并发模型基于操作系统线程。 Go 的并发模型基于 Goroutine。
3. 内存 Go 的 GC 更适合处理大量并发请求。
4. 生态与应用场景 Java 具有庞大的生态系统和丰富的库支持。 Go 在云计算，微服务，容器化技术得到广泛应用。

# 59、Java Object 类中有什么方法，有什么作用？

Object 类是 Java 所有类的根类，定义了 11 个方法，可以分成三大类：对象通用操作、线程协作、对象生命周期。

## 对象通用操作（5 个）

- `equals()`：判断对象是否相等
- `hashCode()`：返回哈希值
- `toString()`：返回字符串表示
- `getClass()`：获取运行时类型
- `clone()`：复制对象

## 线程协作（5 个）

等待机制

- `wait()`：线程等待
- `wait(timeout)`：超时等待
- `wait(timeout, nanos)`：纳秒级等待

唤醒机制

- `notify()`：唤醒单个线程
- `notifyAll()`：唤醒所有线程

## 对象生命周期（1 个）

- `finalize()`：GC 回收前调用（已废弃）
    - 不推荐使用！
    - 替代方案：Cleaner 或 PhantomReference
    - 垃圾回收（GC）

# 60、Java 中的字节码是什么？

字节码是 Java 源代码编译后产生的中间代码，存储在 `.class` 文件里。它不是直接跑在 CPU 上的机器码，而是给 JVM 看的一套指令集。

Java 的“一次编写，到处运行”就是靠字节码实现的。源代码用 `javac` 编译成字节码，字节码是平台无关的；然后不同平台的 JVM 负责把字节码翻译成对应平台的机器码执行。Windows 上的 JVM 翻译成 x86 指令，Mac M1 上的 JVM 翻译成 ARM 指令，同一份 `.class` 文件都能跑。

举个简单的例子，一个加法方法：

```
public int add(int a, int b) {
    return a + b;
}
```

编译后对应的字节码大概长这样：

```
0: iload_1      // 把第一个参数 a 压入操作数栈
1: iload_2      // 把第二个参数 b 压入操作数栈
2: iadd         // 弹出两个数相加，结果压回栈顶
3: ireturn      // 返回栈顶的 int 值
```

字节码是基于栈的指令集，绝大多数操作都是围绕操作数栈进行的：从局部变量表加载数据到栈上，在栈上做运算，再把结果存回去或者返回。

字节码存储在 class 文件当中，包含了类的相关信息以及一系列指令。是 java 编译器将 java 源代码编译后生成的中间表示形式，由解释器或 JIT 编译成机器码执行。

# 61、什么是 BIO、NIO、AIO？

1. **BIO（同步阻塞 IO）** 同步阻塞，一连接一线程。发起 IO 请求后线程阻塞等待内核数据就绪，数据就绪再拷贝到用户空间。缺点：高并发下线程数量暴涨，资源开销大；适合连接数少场景。
2. **NIO（同步非阻塞 IO）** 同步非阻塞，基于多路复用。一个线程通过 Selector 管理多个 Channel，轮询监听连接就绪事件；数据就绪后，仍由线程主动把数据从内核拷贝到用户空间。Netty 底层基于 NIO，适合高并发大量连接场景。
3. **AIO（异步非阻塞 IO）** 异步非阻塞。发起 IO 后线程直接返回，内核负责等待数据 + 拷贝数据全部流程，IO 完成后主动回调通知程序。Java 提供 AIO 实现，但框架生态不如 NIO，生产使用较少。

# 62、什么是 Channel？

Channel 是 Java NIO 里的核心组件，可以理解为数据传输的“双向通道”。和传统的 `InputStream`、`OutputStream` 不一样，Channel 天生就是双向的，一个通道既能读也能写，不用分别搞一个输入流一个输出流。

传统 IO 是单向的，`InputStream` 只能读，`OutputStream` 只能写。要实现双向通信，必须同时持有两个流对象。 Channel 是双向的，一个 Channel 对象既可以 `read` 也可以 `write`，网络通信只需要一个 `SocketChannel` 就能搞定收发。

Channel 本身不存数据，它必须配合 Buffer 使用。读数据就是从 Channel 读到 Buffer 里，写数据就是把 Buffer 的内容写到 Channel 里。

常用的 Channel 有 4 种： 
1）`FileChannel`：专门用来读写文件，支持内存映射和零拷贝，Kafka、RocketMQ 底层就靠它来实现高性能磁盘读写 
2）`SocketChannel`：TCP 客户端通道，连上服务器之后用它收发数据 
3）`ServerSocketChannel`：TCP 服务端通道，负责监听端口、接收新连接，每接收一个连接就生成一个 `SocketChannel` 
4）`DatagramChannel`：UDP 通道，不需要建立连接，直接发送数据报

## 扩展知识

### 为什么要设计 Channel

Java 1.4 之前只有传统 IO，也就是 BIO，所有读写操作都是阻塞的。一个线程读 Socket，数据没到就干等着，这个线程就废掉了。服务器要支持 1000 个连接，就得开 1000 个线程，线程切换的开销比干正事的开销还大。

NIO 就是为了解决这个问题。Channel 配合 Selector 可以实现一个线程管理几千个连接，哪个连接有数据了再去处理哪个，这就是所谓的 IO 多路复用。Netty、Tomcat NIO 模式底层都是这套东西。

## 面试官追问

提问：Channel 的 read 方法返回 -1 是什么意思？ 回答：返回 -1 表示对端关闭了连接，也就是读到了 EOF。这时应该关闭这个 Channel，释放资源。如果返回 0，在非阻塞模式下表示暂时没数据可读，不是连接断了。

# 63、什么是 Selector?

Selector 是 Java NIO 里实现 IO 多路复用的核心组件，一个线程通过 Selector 就能同时监听成百上千个 Channel 的读写事件，不用给每个连接开一个线程。

传统 BIO 模型，来一个连接就得开一个线程守着，1000 个连接就要 1000 个线程，线程切换的开销比干正事的开销还大。Selector 就是为了解决这个问题，Tomcat NIO 模式、Netty、Redis 的网络层都是基于这套机制。

传统 BIO 模型：每个客户端连接对应一个独立线程，线程阻塞等待数据。 Selector 模型：一个线程持有一个 Selector，多个 Channel 注册到 Selector 上。Selector 轮询检测哪些 Channel 有事件，有事件才去处理，没事件就等着。

Selector 能监听 4 种事件：

1. OP_ACCEPT：ServerSocketChannel 专用，表示有新连接进来了
2. OP_CONNECT：客户端专用，表示连接建立完成
3. OP_READ：通道里有数据可读
4. OP_WRITE：通道可以写数据了，发送缓冲区有空间

## 扩展知识：

```
// 1. 创建 Selector
Selector selector = Selector.open();

// 2. Channel 必须设置成非阻塞
channel.configureBlocking(false);

// 3. 注册到 Selector，声明感兴趣的事件
SelectionKey key = channel.register(selector, SelectionKey.OP_READ);

// 4. 事件循环
while (true) {
    int readyNum = selector.select();  // 阻塞等待事件
    if (readyNum == 0) continue;
    
    Set<SelectionKey> selectedKeys = selector.selectedKeys();
    Iterator<SelectionKey> it = selectedKeys.iterator();
    while (it.hasNext()) {
        SelectionKey k = it.next();
        if (k.isAcceptable()) {
            // 处理新连接
        } else if (k.isReadable()) {
            // 处理读事件
        } else if (k.isWritable()) {
            // 处理写事件
        }
        it.remove();  // 必须手动移除，否则下次还会处理
    }
}
```
### SelectionKey 是什么

Channel 注册到 Selector 后会返回一个 SelectionKey，它代表了这个 Channel 和 Selector 之间的绑定关系。通过 SelectionKey 可以：

1. 判断当前是什么事件：isAcceptable、isReadable、isWritable、isConnectable
2. 拿到对应的 Channel：调用 channel() 方法
3. 挂载附件：调用 attach() 方法可以绑定一个对象，比如把业务上下文挂上去，处理事件的时候再取出来
4. 取消注册：调用 cancel() 方法

### select 方法的三个版本

1. select()：一直阻塞，直到有事件发生或者被 wakeup 唤醒
2. select(long timeout)：最多阻塞 timeout 毫秒，超时了就返回
3. selectNow()：立即返回，不阻塞，没事件就返回 0

返回值是就绪的 Channel 数量。selectNow 要慎用，放在死循环里不停调用会导致 CPU 空转。 还有个 wakeup() 方法，可以从另一个线程唤醒阻塞在 select 上的线程，多线程协作的时候经常用到。

## 面试官追问

提问：为什么 Channel 必须设置成非阻塞才能注册到 Selector？ 
回答：因为 Selector 的核心思想就是用一个线程管理多个连接，如果 Channel 是阻塞的，read 没数据就卡住了，其他 Channel 的事件就没法处理，违背了多路复用的初衷。所以 FileChannel 不能用 Selector，因为它压根不支持非阻塞模式。

提问：selectedKeys 处理完为什么要手动 remove？ 
回答：Selector 不会自动清理 selectedKeys 集合，处理完一个事件不 remove 的话，下次 select 返回，这个 key 还在集合里，就会被重复处理。轻则逻辑出错，重则死循环。这是 NIO API 设计上的一个坑，用的时候必须注意。

# 64、Float 经过一系列的操作后（加减乘除），如何判断是否和另一个数相等呢？

浮点数经过运算后，绝对不能用 `==` 直接比较。因为二进制没法精确表示所有十进制小数，运算过程中误差会累积，两个理论上相等的值实际存储的可能差了那么一丁点。

常用的解决方案有三种： 
1）阈值比较法：设一个误差容忍范围，两个数的差值小于这个阈值就认为相等

```
public static boolean floatEquals(double a, double b, double epsilon) {
    return Math.abs(a - b) < epsilon;
}
// 使用示例
floatEquals(0.1 + 0.2, 0.3, 1e-9); // true
```

阈值怎么选取取决于业务精度要求。金融场景可能用 `1e-10`，物理模拟可能 `1e-6` 就够了。

2）BigDecimal：需要精确计算时，用 BigDecimal 存储和运算

```
BigDecimal a = new BigDecimal("0.1");
BigDecimal b = new BigDecimal("0.2");
BigDecimal c = new BigDecimal("0.3");

System.out.println(a.add(b).compareTo(c) == 0); // true
```

注意一定要用字符串构造，`new BigDecimal(0.1)` 传进去的 0.1 本身就带误差了。

3）整数化处理：如果业务允许，直接把小数转成整数来算。比如金额用分做单位，1.23 元存成 123 分，运算完再除回去。
## 扩展知识：
### 三种方案怎么选

|场景|推荐方案|原因|
|---|---|---|
|金融交易、账务计算|BigDecimal|精度要求最高，一分钱都不能差|
|科学计算、物理模拟|阈值比较|性能优先，允许一定误差|
|游戏坐标、图形渲染|阈值比较|对精度要求不高，float 都够用|
|电商价格、库存数量|整数化|金额用分存储，数量本身是整数|

阈值比较性能最好，但要自己把控误差范围。BigDecimal 精度最高，但性能差，内存占用也大。整数化是个取巧的办法，前提是业务能接受这种转换。

## 面试官追问：
提问：BigDecimal 性能差在哪？差多少？
回答：主要差在两点：一是对象创建开销，每次运算都要 new 新对象；二是大整数运算，CPU 没有原生指令支持，得用软件模拟。实测下来，简单的加减乘除 BigDecimal 比 double 慢 50 到 100 倍左右。高频计算场景比如风控规则引擎，每秒几万笔交易，全用 BigDecimal 可能扛不住，得想办法优化。

# 65、PO、VO、BO、DTO、DAO、POJO 有什么区别？

一句话总结：PO 是存数据库的，VO 是给前端看的，DTO 是拿来传的，BO 是干业务的，DAO 是管数据库操作的，POJO 是最原始的普通 Java 对象，是这些概念的“母体”。

逐一分析： 
1）PO，Persistent Object，持久化对象。对应数据库表的镜像，字段和表结构一一对应，主要用于和数据库交互存取数据，通常只包含字段和 get/set 方法。

2）VO，View Object，视图对象。给前端页面用的数据包装，按需组装前端需要的字段，比如隐藏敏感信息、合并多表数据，和前端展示强相关。 

3）BO，Business Object，业务对象。业务层专用，封装业务逻辑，可能包含多个 PO。比如订单 BO 可能包含订单 PO + 用户 PO + 商品 PO，里面会有业务处理方法，像计算订单金额。 

4）DTO，Data Transfer Object，数据传输对象。用于跨层或跨服务传输数据，比如远程调用时服务 A 调用服务 B，按需裁剪数据，避免传输冗余字段。 

5）DAO，Data Access Object，数据访问对象。这个不是数据对象，是接口或类，负责和数据库打交道执行 CRUD，隔离业务逻辑和数据操作。比如 OrderDAO 里有 saveOrder、getOrderById 等方法。 

6）POJO，Plain Old Java Object，简单老式 Java 对象。最基础的 Java 类，没有继承特定类或实现特定接口。上面的 PO、VO、BO、DTO 其实都是 POJO 的“特殊形态”。

常见的调用链路： 
1）请求方向：前端表单 → DTO → BO → PO → 数据库 

2）响应方向：数据库 → PO → BO → DTO → VO → 前端页面