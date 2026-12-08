# 1、说说 Java 中 HashMap 的原理？

1. HashMap底层是数组+链表+红黑树的结构。
2. 当创建对象时，将加载因子初始化为0.75
3. 向HashMap中添加一个元素时，通过元素key的哈希值运算得到一个table表的索引
4. 查看索引处是否有元素 
	i. 没有，则直接添加 
	ii. 有，则判断该位置的元素和要加入的元素的key的内容是否相同 
		a. 相同：替换value 
		b. 不同：需要判断是树结构还是链表结构，做出相应处理 
			a. 红黑树进行添加元素操作 
			b. 链表进行添加元素操作 
				a. 整个链表没有与当前key相同，则加入到链表最后，判断当前链表个数是否超过8，再判断table大小是否>=64，是，则转变为红黑树，否则扩容table表
5. 第一次添加table容量为16，临界值为12（16*0.5）
6. 再扩容，table容量为32，临界值为24

# 2、什么是 Hash 碰撞？怎么解决哈希碰撞？

Hash 碰撞就是：两个不同的 key，经过 hash 函数计算后，得到了同一个数组下标。

常见有以下几种方式解决哈希碰撞问题： 
1）拉链法 
将哈希表中每个槽的位置变成一个链表，当多个键的哈希值相同时，将它们存储在同一个链表中。Java 的 HashMap 就是这么干的。 

2）开放寻址法 
如果出现碰撞，寻找哈希表中的下一个可用位置。Java 的 ThreadLocalMap 用的就是这种方式。

3）再哈希法 
在出现碰撞时，使用第二个哈希函数计算新的索引位置，如果还冲突则再用另一个哈希函数重新算一次位置，直到无冲突。

三种方式对比：

|对比维度|拉链法|开放寻址法|再哈希法|
|---|---|---|---|
|代表实现|HashMap|ThreadLocalMap|布谷鸟哈希|
|内存利用|需要指针，开销大|无指针，紧凑|无指针，紧凑|
|缓存友好度|差，链表分散|好，数组连续|一般|
|删除复杂度|简单|复杂，需墓碑标记|复杂|
|负载因子容忍度|高，>1 也能跑|低，0.7 开始下降|中等|
|最坏查询复杂度|O(n)，转红黑树后 O(log n)|O(n)|O(n)|

## 面试官追问

提问：为什么 HashMap 选择拉链法而不是开放寻址法？ 
回答：主要是删除操作的考虑。HashMap 要支持频繁的增删改查，开放寻址法删除元素时不能直接删，得留个墓碑标记，否则会截断后续元素的探测路径。墓碑多了还得定期清理，逻辑复杂。拉链法删除就简单多了，链表里摘掉一个节点就行。另外 HashMap 设计上允许负载因子比较高，默认 0.75，开放寻址法在这个负载因子下性能已经开始下降了。

提问：为什么 ThreadLocalMap 用开放寻址法而不是拉链法？ 
回答：ThreadLocalMap 的使用场景比较特殊。一个线程里通常不会放太多 ThreadLocal 变量，一般也就几个到十几个，冲突概率本来就低。而且 ThreadLocal 很少删除，主要是 set 和 get，删除操作的劣势影响不大。用开放寻址法可以省掉链表节点的额外内存开销，数据都在数组里，缓存命中率也更高。

提问：Hash 洪水攻击是怎么回事？怎么防范？ 
回答：攻击者构造大量 hashCode 相同的 key 塞进 HashMap，让所有数据都挂在同一个桶的链表上，查询复杂度从 O(1) 退化到 O(n)。如果服务端用用户输入作为 key 存进 HashMap，就容易被攻击。Java 8 引入红黑树就是为了缓解这个问题，链表超过 8 个节点就转红黑树，复杂度变成 O(log n)。另外可以在应用层做防护，比如限制单次请求的参数数量，或者对 key 做额外的扰动处理。

提问：负载因子和碰撞概率有什么关系？ 
回答：负载因子 = 元素数量 / 数组长度。负载因子越高，数组越拥挤，碰撞概率就越大。HashMap 默认负载因子 0.75，意味着数组用了 75% 就扩容。如果把负载因子调到 0.5，碰撞会少一些但浪费空间；调到 1.0，空间利用率高了但碰撞明显增多，查询性能下降。0.75 是时间和空间的折中点。

# 3、使用 HashMap 时，有哪些提升性能的技巧？

提升 HashMap 性能，核心就俩字：少扩容、少冲突。

1）初始容量一定要给够 
业务代码尽量别写 `new HashMap<>()`，而是 `new HashMap<>((int)((size / 0.75f)+1))`，size 是业务上能预估的最大元素数。HashMap 默认初始容量才 16，你往里塞 10 万条数据，得扩容十几次，每次扩容都是 O(n) 的全量 rehash，性能很差。

2）负载因子别乱调 
默认负载因子 0.75 是官方精心调的，时间复杂度和空间利用率的最佳平衡点。调低了虽然冲突少、查得快，但内存占用会上去；调高了省内存但冲突概率上升，查找性能下降。没有特殊场景，就用默认的。

3）确保 hashCode 均匀分布 
key 的 `hashCode()` 方法生成的哈希值必须均匀分布，不然大量 key 都落到同一个槽位上，链表或红黑树会变得很长，查找效率从 O(1) 退化到 O(n)（链表）或 O(log n)（红黑树）。

还有个遍历场景值得注意：优先用 `entrySet`。 错误写法：

```
for (String key : map.keySet()) {
    Object v = map.get(key); // 这里会再次 hash，一次 keySet + 一次 get
}
```

推荐写法：

```
for (Map.Entry<String, Object> entry : map.entrySet()) {
    var k = entry.getKey();
    var v = entry.getValue(); // 不需要再次 hash
}
```

## 扩展知识

### JDK 8 的 rehash 优化

JDK 7 扩容时每个元素都要重新计算 hash，JDK 8 做了巧妙优化：因为数组长度是 2 的幂次，扩容为 2 倍后，元素的新位置只有两种可能，要么在原位置，要么在原位置 + 老数组长度。

### 什么时候该用其他 Map 实现

|场景|推荐实现|原因|
|---|---|---|
|需要保持插入顺序|LinkedHashMap|内部维护双向链表，遍历顺序和插入顺序一致|
|需要按 key 排序|TreeMap|底层红黑树，key 天然有序|
|高并发读写|ConcurrentHashMap|分段锁/CAS，线程安全且性能好|
|key 是枚举类型|EnumMap|底层数组直接按枚举序号定位，极快|

### 容量计算的坑

很多人直接 `new HashMap<>(100)`，以为容量就是 100，其实 HashMap 会把它向上取整到最近的 2 的幂，也就是 128。然后 `128 * 0.75 = 96`，插入第 97 个元素就触发扩容了。 正确做法是用 Guava 的 `Maps.newHashMapWithExpectedSize(100)` 或者自己算 `(int)(100 / 0.75f)+1`，确保实际元素数不会触发扩容。

## 面试官追问：

提问：为什么 HashMap 的容量必须是 2 的幂次？ 
回答：为了用位运算替代取模。定位桶的公式是 `(n-1) & hash`，n 是 2 的幂次时，`n-1` 的二进制全是 1，这时 `& hash` 等价于 `hash % n`，但位运算比取模快得多。另外扩容时也能利用这个特性快速判断元素该去哪，不用重新计算 hash。


# 4、Java 的 CopyOnWriteArrayList 和 Collections.synchronizedList 有什么区别？分别有什么优缺点？

两者都能让 List 线程安全，但实现思路完全不同：CopyOnWriteArrayList 靠写时复制，synchronizedList 靠加锁。 
CopyOnWriteArrayList 每次写入都会复制整个底层数组，生成一个新数组来承载修改，读操作直接读旧数组，完全不用加锁。 synchronizedList 就是给原来的 List 套一层壳，每个方法都加 synchronized，读写都要抢同一把锁。

|对比维度|CopyOnWriteArrayList|synchronizedList|
|---|---|---|
|锁粒度|只有写操作加锁|读写都加锁|
|读性能|无锁，极高|要抢锁，一般|
|写性能|复制数组，开销大|只加锁，开销小|
|内存占用|写入时双倍内存|无额外开销|
|迭代安全|快照迭代，不抛异常|需手动加锁，否则可能抛 ConcurrentModificationException|
|适用场景|读多写少，如监听器列表|临时需要线程安全的简单场景|

简单来说：读多写少选 CopyOnWriteArrayList，写也不少就考虑 synchronizedList 或者干脆上 ConcurrentLinkedDeque。

## 面试官追问

提问：CopyOnWriteArrayList 能保证实时一致性吗？ 回答：不能。它只能保证最终一致性。读操作读的是旧数组，写操作在新数组上改，改完才把引用切过去。在切换引用之前，读线程看到的都是老数据。如果业务上要求读到的必须是最新数据，得自己加锁或者换别的方案。


提问：synchronizedList 和 Vector 有什么区别？ 回答：本质上差不多，都是靠 synchronized 保证线程安全。Vector 是每个方法直接加 synchronized，synchronizedList 是包装一层在外面加。性能上没啥区别，都是读写互斥。现在一般不推荐用 Vector，它是 Java 1.0 的老古董，API 设计有些过时。如果要用同步 List，synchronizedList 包装 ArrayList 更灵活，想换底层实现也方便。

# 5、Java 中有哪些集合类？请简单介绍

Java 集合框架分两大阵营：Collection 和 Map。Collection 存单个元素，Map 存键值对。

Collection 下面又分三条线： 
1）List：有序可重复，按下标访问。ArrayList 底层是数组，查询快增删慢；LinkedList 底层是双向链表，增删快查询慢；Vector 是线程安全版的 ArrayList，现在基本没人用了。 
2）Set：不允许重复元素。HashSet 基于哈希表，元素无序；LinkedHashSet 用链表维护插入顺序；TreeSet 基于红黑树，元素按大小排序。网上说 Set 是无序集合其实不准确，TreeSet 就是有序的。 
3）Queue：队列，先进先出。PriorityQueue 是优先级队列，按元素大小出队；LinkedList 也实现了 Queue 接口，可以当普通队列用。

Map：
1）HashMap 最常用，基于哈希表，键值对无序，key 不能重复，允许 null 键和 null 值 
2）LinkedHashMap 维护插入顺序，遍历的时候按放入顺序输出 
3）TreeMap 基于红黑树，key 按大小排序 
4）Hashtable 是远古时代的线程安全 Map，不允许 null，现在被 ConcurrentHashMap 替代了
5）ConcurrentHashMap 是高并发场景的首选，分段锁设计，性能比 Hashtable 强很多

# 6、数组和链表在 Java 中的区别是什么？

数组和链表最根本的区别在于内存布局。数组是一整块连续的内存，链表是散落在各处、靠指针串起来的节点。

数组在内存里是挨着放的，通过「基地址 + 下标 × 元素大小」就能直接算出任意元素的地址，所以随机访问是 O(1)。但也正因为要保持连续，中间插入或删除元素就得把后面的全部搬家，最坏 O(n)。

链表每个节点除了存数据，还要保存指向下一个节点的指针。节点可以散落在内存的任何角落，不需要连续空间。插入删除只需要改指针，O(1) 就搞定，但要访问第 n 个元素就得从头一个个过去，O(n)。

|对比维度|数组|链表|
|---|---|---|
|内存分配|连续内存，声明时就定死大小|散装内存，按需分配|
|随机访问|O(1)，直接算地址|O(n)，从头遍历|
|插入删除|O(n)，要搬运元素|O(1)，改指针就行|
|内存开销|紧凑，只存数据|每个节点多存指针|
|CPU 缓存|友好，预读有效|不友好，跳来跳去|
## 扩展知识：
### CPU 缓存和空间局部性

现代 CPU 读内存不是一个字节一个字节读的，而是一次读一个缓存行，通常是 64 字节。

数组内存连续，读一个元素的时候，相邻的元素大概率也被读进缓存了。下次访问相邻元素直接命中缓存，速度比访问内存快 100 倍。这就是空间局部性带来的好处。

链表节点散落各处，一次缓存加载只能命中当前节点，下一个节点在哪完全随机，大概率缓存不命中。所以即使两者理论复杂度一样，实际跑起来数组往往比链表快。

这也是为什么 ArrayList 在大多数场景下都比 LinkedList 快，虽然插入删除的理论复杂度 ArrayList 更高。

### Java 中的实际应用

数组最常见的封装是 ArrayList，它底层就是一个 Object[] 数组，增删时自动处理扩容和搬运。

链表对应的是 LinkedList，它是双向链表，每个节点存了前驱和后继两个指针，支持从头尾两端操作。

实际工作中，99% 的情况用 ArrayList 就够了。LinkedList 只在两个场景有优势：频繁在头部插入删除，或者用它当队列 / 双端队列用。

# 7、Java 中的 List 接口有哪些实现类？

ArrayList： 线程不安全，基于数组实现，随机访问快，删除添加元素慢。

LinkedList： 线程不安全，基于双向链表实现，随机访问慢，需要遍历链表；插入删除元素快

Vector： 线程安全，所有方法都是同步的，都由synchronized修饰，性能低；基于数组实现

CopyOnWriteArrayList： 线程安全，读操作不加锁，写操作加锁。 写操作的时候是将原始数组复制一份，加锁进行写操作；读操作还是在原始数组上。 可能读不到最新的数据，要想读到最新的数据，得用锁或者并发安全容器例如ConcurrentHashMap 适合读多写少的场景


实现类选型：

|场景|推荐实现|理由|
|---|---|---|
|普通业务场景|ArrayList|随机访问快，内存紧凑|
|频繁头部增删|LinkedList|头部操作 O(1)|
|当队列/栈用|ArrayDeque|比 LinkedList 更快|
|线程安全读多写少|CopyOnWriteArrayList|读不加锁|
|线程安全写也多|Collections.synchronizedList|或者外部加锁|
# 8、Java 中 ArrayList 和 LinkedList 有什么区别？

ArrayList 和 LinkedList 最核心的区别就是底层数据结构不同，一个是动态数组，一个是双向链表。 ArrayList 底层是一块连续的内存空间，元素挨着存着。LinkedList 每个节点包含前驱指针、后继指针和数据本身，节点散落在堆内存各处，靠指针串起来。
## 扩展知识：
### ArrayList 中间插入真的慢吗

很多人背结论说“ArrayList 中间插入是 O(n)”，但实际情况要看具体场景。 数组的 `System.arraycopy` 是 native 方法，底层用的是 `memmove`，CPU 对这种连续内存块的批量搬运做了大量优化。测试下来，往一个 10 万元素的 ArrayList 中间插入 1 万次，耗时大概 200ms 左右。同样操作换成 LinkedList，光是定位到中间位置就要遍历 5 万次，实际耗时反而更长。

所以除非是频繁在头部插入删除，否则 ArrayList 的综合性能通常更好。

## 面试官追问

提问：你说 ArrayList 中间插入不一定比 LinkedList 慢，能展开讲讲吗？ 
回答：主要原因是 CPU 缓存的影响。ArrayList 的数据在内存里是连续存放的，访问时缓存命中率高，搬运数据用的 `System.arraycopy` 也是高度优化的原生方法。LinkedList 虽然插入本身是 O(1)，但首先得定位插入位置，这个遍历过程是 O(n)，而且每访问一个节点就可能触发一次缓存缺失。实测在中间位置插入大量数据，ArrayList 往往比 LinkedList 更快。只有在头部频繁插入删除时，LinkedList 才有优势。

# 9、Java ArrayList 的扩容机制是什么？

ArrayList 底层是个 Object 数组，当元素塞满了就得扩容。默认初始容量是 10，扩容时新容量是原来的 1.5 倍，计算公式是 `oldCapacity + (oldCapacity >> 1)`。

扩容流程：

1. add 元素时检查容量是否够用
2. 如果不够，计算新容量 = 老容量 * 1.5
3. 创建新数组，调用 `Arrays.copyOf()` 把老数据拷过去
4. elementData 指向新数组

## 扩展知识：

### ArrayList 和 LinkedList 扩容对比

|特性|ArrayList|LinkedList|
|---|---|---|
|底层结构|数组|双向链表|
|是否需要扩容|需要，1.5 倍|不需要，动态增长|
|随机访问|O(1)，数组下标直接定位|O(n)，要从头遍历|
|尾部插入|均摊 O(1)，扩容时 O(n)|O(1)，改指针就行|
|中间插入|O(n)，要搬移后面的元素|O(n)，要先找到位置|
|内存占用|连续内存，有预留空间|每个节点额外存两个指针|

大部分场景用 ArrayList 就够了，随机访问快，CPU 缓存命中率高。只有频繁在头部或中间插入删除的场景才考虑 LinkedList。

### JDK 版本差异

JDK 7 以前，`new ArrayList()` 会立刻分配默认容量 10 的数组。JDK 7 开始改成了懒初始化，`new ArrayList()` 只创建一个空数组，第一次 add 时才分配容量 10 的数组。这个优化对创建了 ArrayList 但没往里塞数据的场景能省不少内存。

# 10、Java 中的 HashMap 和 Hashtable 有什么区别？

1. HashMap 是线程不安全的，在多线程环境下可能会出现数据不一致的问题；HashTable 是线程安全的，使用了 `synchronized` 关键字进行同步，保证多线程的并发安全性。
2. HashMap 没有线程同步的开销，性能相比 HashTable 更好；HashTable 使用了全局锁，导致不同的操作也会被串行化，性能低于 HashMap。
3. HashMap 允许键值为 null；HashTable 不允许键值为 null。
4. HashMap 使用的是快速失败的 Iterator 迭代器，不允许在迭代过程中修改 map 的结构，会抛出异常；HashTable 使用的是弱一致性的 Enumerator 迭代器，可以在迭代过程中修改 map 的结构，不会抛出异常。

HashMap 用的是 fail-fast 的 Iterator，迭代时改结构直接抛 ConcurrentModificationException；Hashtable 用的 Enumerator 是弱一致性的，改了也不一定报错。

fail-fast 机制是 java 集合（Collection）中的一种错误机制。当多个线程对同一个集合的内容进行操作时，就可能会产生 fail-fast 事件。例如：当某一个线程 A 通过 iterator 去遍历某集合的过程中，若该集合的内容被其他线程所改变了；那么线程 A 访问集合时，就会抛出 ConcurrentModificationException 异常，产生 fail-fast 事件。

# 11、ConcurrentHashMap 和 Hashtable 的区别是什么？

二者虽然都是线程安全，但是区别还是挺大的，前者在多线程下性能优于后者。 ConcurrentHashMap 采用了分段锁，并且实现读写分离，只对写操作上锁（采用 CAS+synchronized），对于 node 节点为 null 时直接使用 CAS 写入值，如果不为 null 则使用 synchronized 锁，锁的颗粒度更细，仅锁住需要操作的地方，而非全表。读操作不上锁，可以并发读，不会阻塞，效率更高，而 HashTable 对读写操作都进行了上锁，效率低，无法并发访问。

还有个细节，Hashtable 不允许 key 或 value 为 null，ConcurrentHashMap 同样不允许。但 HashMap 是允许的，这点面试经常问。

ConcurrentHashMap 的 CAS + synchronized 机制 ：

往 ConcurrentHashMap 里插入数据时，先通过 hash 定位到桶的位置。如果桶是空的，用 CAS 原子操作把新节点设进去，不需要加锁。如果桶里已经有节点了，就用 synchronized 锁住头节点，然后遍历链表或红黑树找位置插入。

# 12、Java 中的 HashSet 和 HashMap 有什么区别？

HashSet 和 HashMap 最本质的区别是存储模型不同。HashMap 存的是键值对，一个 key 对应一个 value；HashSet 只存单个元素，压根没有 value 的概念。

但有意思的是，HashSet 底层其实就是套了一层 HashMap。你往 HashSet 里 add 一个元素，它内部就是调 HashMap 的 put，把你的元素当 key，value 统一塞一个叫 PRESENT 的空 Object 占位。所以 HashSet 的去重能力、查找效率，全是 HashMap 在干活。

从使用角度来看： 
1）HashMap 用来做映射关系，比如 userId 到 User 对象的映射，key 必须唯一，value 随便重复 
2）HashSet 用来做去重或判存，比如记录已处理的订单号，只关心元素有没有出现过，不关心对应什么值 
3）两者都不保证顺序，都允许 null 元素，都是 O(1) 的平均查找复杂度

## 扩展知识：
### LinkedHashSet 和 TreeSet

如果需要保持插入顺序，用 LinkedHashSet，它底层是 LinkedHashMap，通过双向链表维护元素的插入顺序。 如果需要排序，用 TreeSet，它底层是 TreeMap，基于红黑树实现，元素会按自然顺序或自定义 Comparator 排序。查找复杂度从 O(1) 退化到 O(log n)，但支持 first、last、higher、lower 这些范围查询操作。

### 选型建议

|场景|推荐使用|原因|
|---|---|---|
|键值映射|HashMap|存取都是 O(1)，最常用|
|去重判存|HashSet|封装简洁，语义清晰|
|保持插入顺序|LinkedHashMap / LinkedHashSet|双向链表维护顺序|
|需要排序|TreeMap / TreeSet|红黑树支持有序遍历|
|并发场景|ConcurrentHashMap|线程安全且高效|

## 面试官追问

提问：HashSet 的 add 方法返回值是什么含义？ 
回答：返回 boolean，表示集合是否发生了变化。如果元素之前不存在，add 成功返回 true；如果元素已经存在，add 不会改变集合，返回 false。底层就是看 HashMap 的 put 返回的旧 value 是不是 null，null 说明之前没这个 key，不是 null 说明 key 已经存在。

提问：HashSet 怎么判断两个元素是否相等的？ 
回答：先比 hashCode，hashCode 不同肯定不相等，直接放到不同的桶里。hashCode 相同再用 equals 判断，equals 返回 true 才认为是同一个元素。所以自定义对象放 HashSet 必须同时重写 hashCode 和 equals，只写一个会出问题。

提问：如果只重写 equals 不重写 hashCode 会怎样？ 
回答：两个 equals 相等的对象可能被分到不同的桶里。比如两个逻辑上相同的 User 对象，hashCode 用的是默认的内存地址，算出来不一样，被放到两个桶里，HashSet 就没法去重了。add 两次都返回 true，contains 也找不到。这是用 HashSet 和 HashMap 最常见的坑。

# 13、Java 中 HashMap 的扩容机制是怎样的？

HashMap 的扩容由负载因子控制，默认是 0.75。意思就是当元素数量超过 容量 × 0.75 时触发扩容。比如初始容量 16，阈值就是 12，存第 13 个元素时就会扩容。

扩容的规则很简单：容量直接翻倍，从 16 变 32，32 变 64，始终保持 2 的幂次。扩容后所有元素要重新分配位置，这个过程叫 rehashing。即每个元素的存储位置会根据新容量的大小重新计算，并移动到新的数组中。
## 扩展知识：
### 为什么负载因子是 0.75

这是时间和空间的权衡。负载因子太小，比如 0.5，HashMap 容量利用率低，一半空间就得扩容，内存浪费；负载因子太大，比如 0.9，桶位冲突概率高，链表变长，查询退化成 O(n)。

在 0.75 负载因子下，根据泊松分布分析，链表长度超过 8 的概率不到千万分之一，能在空间利用率和查询效率之间取得不错的平衡。

### JDK 1.7 和 1.8 扩容的区别

|特性|JDK 1.7|JDK 1.8|
|---|---|---|
|迁移算法|每个元素重新计算 hash 取模|位运算判断高位，只有两种位置|
|链表迁移|头插法，会改变顺序|尾插法，保持原顺序|
|多线程问题|可能成环导致死循环|不会成环，但仍可能丢数据|
|树化|无|链表超过 8 转红黑树|
## 面试官追问：
提问：HashMap 扩容时线程安全吗？ 
回答：不安全。JDK 1.7 用头插法，两个线程同时扩容可能把链表搞成环，之后 get 操作无限循环，CPU 打满。1.8 改成尾插法解决了成环问题，但两个线程同时 put 还是会丢失数据，一个线程的数据被另一个覆盖。多线程要用 ConcurrentHashMap。

# 14、为什么 HashMap 在 Java 中扩容时采用 2 的 n 次方倍？

计算元素在数组中的位置时，HashMap 用的是 `(n - 1) & hash` 这个运算公式。只有当 n 是 2 的次方时，`n - 1` 的二进制低位全是 1，这样 `&` 运算才能让 hash 值的低位完整保留，保证索引均匀分布。比如 n = 16 时，`n - 1 = 15`，二进制是 `0000 1111`，hash 值跟它 `&` 一下，低 4 位原封不动拿来当下标。

如果用取模运算 `hash % n`，CPU 要做除法，比位运算慢得多。

## 扩展知识

### 为什么 n-1 的低位必须全是 1

假设数组长度不是 2 的次方，比如 n = 10，`n - 1 = 9`，二进制是 `1001`。这时候拿 hash 值跟它 `&` 运算，中间那两个 0 的位置永远出不来 1，意味着下标 2、3、6、7 这些位置永远不会被映射到，数组利用率直接砍半，冲突概率飙升。

### rehash 时的迁移优化

扩容时最耗时的就是把老数组的元素搬到新数组。传统做法是每个元素重新算一遍 `hash % newSize`，JDK 1.8 利用 2 的次方这个特性做了个很巧妙的优化。

因为新容量是老容量的 2 倍，二进制上就是高位多了一个 1。比如从 16 扩到 32： 1）老容量 16，二进制 `0001 0000`，`n - 1 = 0000 1111` 2）新容量 32，二进制 `0010 0000`，`n - 1 = 0001 1111`

两者的差别就在第 5 位。所以判断一个元素该挪到哪，只需要看它 hash 值的第 5 位是 0 还是 1： 1）第 5 位是 0：新下标 = 老下标，不用动 2）第 5 位是 1：新下标 = 老下标 + 老容量

### 指定容量时的自动修正

如果你 `new HashMap(10)`，HashMap 不会真的用 10 作为容量，而是自动向上取整到最近的 2 的次方，也就是 16。

## 总结：
HashMap 采用 2 的 n 次方倍作为容量，是为了提高哈希值的均匀分布性和哈希计算的效率。

1. 当容量为 2 的 n 次方时，哈希码的低位对索引的影响更大，哈希值的分布更均匀，减少哈希碰撞。
2. HashMap 使用 `hash & (n - 1)` 来计算索引，位运算效率高于取模运算，提高了哈希计算的效率。
3. 简化扩容过程，扩容时容量为 2 的 n 次方，只需要通过简单的位运算判断是否需要迁移，减少了重新计算索引的开销。


# 15、为什么 Java 中 HashMap 的默认负载因子是 0.75？

0.75 是时间和空间之间的一个平衡点。负载因子太低，扩容太频繁，内存浪费；太高，冲突太多，查找变慢。0.75 经过大量实践验证，在大多数场景下都能保持不错的性能。

负载因子越小，桶里元素越稀疏，查找快但空间浪费；负载因子越大，桶里元素越密集，省空间但冲突多。0.75 是个折中值，既不会让数组太空旷，也不会让链表太长。

## 面试官追问

提问：实际项目中你会去改这个负载因子吗？什么情况下会改？ 
回答：基本不改。0.75 已经是个很好的平衡点，大多数业务场景都适用。只有两种极端情况会考虑调：一是内存特别紧张，比如嵌入式设备，可以调到 0.85 甚至 1.0；二是对查询延迟极度敏感，比如高频交易系统的热点缓存，可以调到 0.5 减少冲突。但一般来说，与其调负载因子，不如在初始化时合理预估容量。

提问：ConcurrentHashMap 的负载因子也是 0.75 吗？能改吗？ 
回答：是的，默认也是 0.75。不能改，内部写死 0.75。官方认为 0.75 已经足够通用，不值得为了这个参数增加 API 复杂度。如果非要改，只能通过反射，但不推荐。构造方法里面有一个 `ConcurrentHashMap(int initialCapacity, float loadFactor)`，该参数主要用于初始容量计算，扩容时内部还是使用固定比例。

# 16、为什么 JDK 1.8 对 HashMap 进行了红黑树的改动？

JDK 1.8 引入红黑树是为了解决哈希冲突严重时查找性能退化的问题。 

JDK 1.7 及之前，HashMap 用链表处理冲突，一旦冲突多了，链表变长，查找复杂度从 O(1) 退化成 O(n)。更严重的是，攻击者可以故意构造大量哈希冲突的 key，让 HashMap 变成一条超长链表，查询直接卡死，这就是所谓的哈希碰撞攻击。

JDK 1.8 的做法是：正常情况还是链表，但链表长度达到 8 且数组长度达到 64 时，自动转成红黑树，查找复杂度降到 O(log n)。反过来，红黑树节点数降到 6 以下时，又退化回链表。

## 扩展知识

### 树化的两个条件

链表转红黑树要同时满足两个条件： 
1）链表长度 >= 8 
2）数组长度 >= 64

如果链表长度到了 8 但数组长度不到 64，HashMap 会选择扩容而不是树化。原因很简单：小数组冲突多是正常的，扩容后槽位变多，冲突自然就散开了。这时候树化纯属浪费，扩容后可能链表就剩两三个元素了，白折腾一趟。

### 为什么不全用红黑树

红黑树节点占用的内存是链表节点的两倍。TreeNode 要额外存父节点、左右子节点、颜色标记这些字段，而链表节点只需要一个 next 指针。

在大多数场景下，HashMap 的冲突都很少，链表长度普遍在 1-3 之间。这时候用红黑树纯粹是浪费内存，遍历三四个节点的链表，性能跟红黑树查找没什么区别。所以 JDK 的设计是：默认用链表，只有在真正需要时才升级成红黑树。

# 17、JDK 1.8 对 HashMap 除了红黑树还进行了哪些改动？

JDK 1.8 对 HashMap 除了引入红黑树，还有三个重要改动：哈希函数简化、扩容机制优化、头插法改尾插法。 

1）哈希函数简化：1.7 的 hash 函数经过四次异或运算，1.8 只做一次，把 key 的 hashCode 高 16 位和低 16 位异或一下就完事了。这样既保证了高低位都能参与索引计算，又减少了运算开销。 

2）扩容不再逐个取模：1.7 扩容时每个元素都要重新算一遍 `hash % newCapacity`，1.8 利用了一个巧妙的特性，元素要么留在「原位置」，要么挪到「原位置 + 老数组长度」，通过一次位运算就能判断，省去了大量取模计算。

3）头插法改尾插法：1.7 插入新节点直接往链表头部塞，扩容时链表会倒过来。多线程环境下，两个线程同时扩容可能把链表搞成环，CPU 直接跑满死循环。1.8 改成尾插法，扩容后顺序不变，避免了成环问题。
## 扩展知识：
### 头插法的死循环问题

1.7 用头插法，新节点直接插到链表头部，不用遍历到尾巴，插入是 O(1)。但扩容时迁移节点也是从头开始取、往头上插，导致链表顺序会反过来。

假设线程 A 和线程 B 同时扩容，A 刚把节点 1 指向节点 2，还没来得及断开旧连接，B 又把节点 2 指向节点 1，环就形成了。后面任何 get 或 put 操作遍历到这条链表，就会陷入死循环。

1.8 改成尾插法，扩容后链表顺序保持不变，从根源上避免了成环的可能。 不过话说回来，改成尾插法之后 HashMap 就彻底线程安全了吗？并没有。多线程同时 put 还是可能丢数据，红黑树的树化和反树化过程也有并发问题。想要线程安全，老老实实使用 ConcurrentHashMap。

## 面试官追问：
提问：ConcurrentHashMap 1.8 和 1.7 的锁机制有什么区别？ 
回答：1.7 用的是分段锁 Segment，每个 Segment 继承 ReentrantLock，默认 16 个 Segment 意味着最多 16 个线程并发写。1.8 抛弃了 Segment，直接在数组的每个槽位上用 CAS + synchronized 做细粒度锁，锁的粒度从段级别降到了节点级别，并发度大幅提升。

# 18、Java 中的 LinkedHashMap 是什么？

LinkedHashMap 继承自 HashMap，在 HashMap 的基础上用双向链表把所有节点串起来，保证遍历顺序和插入顺序一致。

它有两种排序模式：插入顺序和访问顺序。默认是插入顺序，谁先 put 谁在前面；如果构造时把 accessOrder 设为 true，每次 get 或 put 已存在的 key 都会把对应节点挪到链表尾部，最近访问的永远在最后。

访问顺序模式天然适合做 LRU 缓存，只要继承 LinkedHashMap 重写 removeEldestEntry 方法，就能在插入新元素时自动淘汰最老的节点。Mybatis 的本地缓存 LruCache 就是这么实现的。

# 19、Java 中的 TreeMap 是什么？

问题 1：TreeMap 如何排序及特性？ 

问题 1 答案：TreeMap底层是红黑树，天生有序。它会根据key的大小自动排序，要么key实现Comparable接口定自然排序，要么构造时传个Comparator自定义排序规则。特性：基于红黑树，操作 O(log n)；键有序，可自定义排序；不允许 null 键，允许 null 值。

问题 2：TreeMap 实际业务应用场景？

问题 2 答案：常用于加解密业务，按字母顺序拼接字符串时，用 TreeMap 维护值可保证有序。

# 20、Java 中的 IdentityHashMap 是什么？

问题 1：IdentityHashMap 与普通 HashMap 有何不同？ 
问题 1 答案：IdentityHashMap（身份哈希映射）用引用相等性（`==`）比较键，所以只有两个键的引用相同时，才被认为是相同的键。而普通 HashMap 用 `equals()` 方法。

问题 2：IdentityHashMap 适用哪些场景？ 
问题 2 答案：IdentityHashMap 适用于基于对象身份（引用）进行区分的场景、也适用构建特殊缓存确保不同实例作不同键的场景。

问题 3：IdentityHashMap 有啥特性？ 
问题 3 答案：用 `==` 比较键；不使用对象的 `hashCode()` 方法，依赖 `System.identityHashCode()`；允许 null 键和 null 值，使用对 null 的引用比较；非线程安全。

问题 4：IdentityHashMap 如何判断键相等？ 
问题 4 答案：hash 用 `System.identityHashCode()`，它会返回原来默认的 hashCode 实现，不管对象是否重写了 hashCode 方法，默认实现返回的是对象的内存地址转化成的整数。get 不靠 hash 值和 equals，而是直接用 `==`，也就是进行地址判断，所以 IdentityHashMap 中的 key 只认对象本身。

问题 5：IdentityHashMap 为何返回 `tab[i + 1]`？ 
问题 5 答案：存储方式和普通的不同，其存储将 value 放在 key 后面，所以返回 `tab[i + 1]`。

问题 6：IdentityHashMap 在框架中有啥用？
问题 6 答案：框架中可用于代理对象按实际对象实例映射。

## 扩展知识：
### 存储结构不一样

HashMap 用的是数组 + 链表/红黑树的结构，每个位置放一个 Entry 对象，Entry 里包含 key、value 和 next 指针。 IdentityHashMap 更简单粗暴，它就用一个 Object 数组，把 key 和 value 相邻存放。偶数下标存 key，紧接着的奇数下标存 value。所以你看源码会发现 get 方法返回的是 `tab[i+1]`，就是因为 value 在 key 后面一格。

### 和 HashMap 的对比

|特性|HashMap|IdentityHashMap|
|---|---|---|
|键比较方式|equals + hashCode|`==` + System.identityHashCode|
|存储结构|数组 + 链表/红黑树|纯数组，key-value 相邻|
|冲突解决|链地址法|线性探测法|
|允许 null 键|允许|允许|
|线程安全|否|否|
|典型场景|通用键值存储|对象身份追踪、循环引用检测|
# 21、Java 中的 WeakHashMap 是什么？

问题 1：WeakHashMap 是什么，有什么特点？ 
问题 1 答案：WeakHashMap（弱哈希表）是 Java 中特殊的 Map 实现，它用弱引用作为键。弱引用让垃圾回收器在没有其他强引用指向对象时回收其内存，当键不再被其他对象引用，WeakHashMap 会自动删除相关条目。

问题 2：WeakHashMap 适用于什么场景，有什么作用？ 
问题 2 答案：WeakHashMap 常用于缓存这种内存敏感场景。当缓存中的键不再被其他地方引用，能自动移除相应缓存条目，节省内存，防止内存泄漏。

问题 3：WeakHashMap 在动态代理缓存中有什么应用？
问题 3 答案：Java 动态代理生成过程会产生多个代理类实例，不用时会浪费内存。WeakHashMap 可缓存这些代理类，确保代理类不再被引用时能及时回收。

问题 4：WeakHashMap 在 Event Listener 管理中有什么应用？
问题 4 答案：在某些事件监听器模式中，需要根据对象生命周期动态添加和移除监听器。WeakHashMap 可管理这些监听器，保证监听器对象不再使用时自动移除，避免内存泄漏。

# 22、Java 中 ConcurrentHashMap 1.7 和 1.8 之间有哪些区别？

1. 数据结构

- JDK1.7 时，ConcurrentHashMap 使用的是 Segment（分段锁）+ HashEntry 数组 + 链表 的数据结构
- JDK1.8 及其之后，使用的是 数组 + 链表/红黑树 的数据结构（与 HashMap 类似）

2. 锁的类型与粒度

- JDK1.7 的分段锁(Segment)继承了 ReentrantLock，Segment 容量默认16，不会扩容，也就是默认只能有16个线程同时访问当前数据结构。
- JDK1.8 使用的是 synchronized + CAS 来保证线程安全的。对于空结点，使用CAS执行添加操作；对于非空结点则使用 synchronized 保证线程安全。

3. 渐进式扩容

- JDK1.8 后引入了渐进式扩容，降低了大数据量扩容情况下的开销
- 基本过程就是: 当我们的元素个数达到 数组容量 * 负载因子(默认0.75) 时，就会进行 2 倍扩容。先创建一个容量为原数组 2 倍的新数组。然后后续每次有线程对当前数据结构进行操作（新增、修改等），都会帮忙迁移部分的数组槽位上的数据(使用transferIndex进行标记)，直到旧数组的数据完全迁移到新数组为止。

### 扩容的区别

1.7 每个 Segment 中包含一个 HashMap，当某个 Segment 内的 HashMap 达到扩容阈值时，单独为该 Segment 进行扩容，不会影响其他 Segment。每个 Segment 维护自己的负载因子，整体的 ConcurrentHashMap 并不是一次性全部扩容。

1.8 取消了 Segment，变成一个全局的数组。当任意位置的元素超过阈值时，整个数组都会被扩容。扩容时通过 CAS 操作确保线程安全，避免了锁住整个数组。

1.8 引入了渐进式扩容机制，多个线程可以同时帮助完成扩容操作。当 put 的时候发现当前 Node 的 hash 值是 -1，表明当前节点正在扩容，会触发协助扩容机制



# 23、Java 中 ConcurrentHashMap 的 get 方法是否需要加锁？

不需要加锁。ConcurrentHashMap 的 get 方法完全依赖 volatile 语义来保证线程安全，读取时能拿到最新的数据，不会有并发问题。 具体实现上，数组元素的读取用的是 `Unsafe#getObjectVolatile`，Node 节点的 val 和 next 指针也被 volatile 修饰，这三个关键点保证了整个读取链路的可见性。

get 流程分三步： 
1）通过 hash 定位数组下标，用 `getObjectVolatile` 读取数组槽位 
2）如果有 hash 冲突，沿着 next 指针遍历链表，next 是 volatile 的 
3）找到目标节点后读取 val，val 也是 volatile 的

## 扩展知识

写时加锁，读时无锁 
写操作如 put 和 remove 需要加锁来保证一致性，但 get 操作完全不需要锁。这种读写分离的设计让读操作不会阻塞写操作，并发性能比 Hashtable 高出一个量级。在读多写少的场景下，比如缓存系统，这个优势非常明显。

## 面试官追问

提问：既然 get 不加锁，那 put 的时候 get 会不会读到中间状态？ 
回答：不会。put 操作是先构造好新的 Node 节点，最后一步才用 CAS 把节点挂到数组或链表上。这个“挂载”动作是原子的，get 要么读到旧值，要么读到完整的新节点，不存在读到“半成品”的情况。

提问：为什么数组元素不直接用 volatile 修饰，而要用 Unsafe 来读？ 
回答：Java 的 volatile 只能修饰变量，没法修饰数组的某个元素。`volatile Node[] table` 只能保证 table 引用本身的可见性，但 `table[i]` 这个元素的可见性它管不了。所以只能借助 Unsafe 的 `getObjectVolatile` 来实现对数组元素的 volatile 读。

## 总结：
不需要。 因为 get 方法是读取数据操作，不对资源做处理，所以只要去保证我们每次读取的数据是最新的即可，不需要加锁。 ConcurrentHashMap 中 get 方法对于数组 Node 结点，是通过 Unsafe 方法 `getObjectVolatile()` 来保证可见性的。而对于链表还有红黑树结点，是通过 volatile 关键字去修饰 val 和 next 结点来保证可见性的。


# 24、为什么 Java 的 ConcurrentHashMap 不支持 key 或 value 为 null？

核心原因是消除歧义。ConcurrentHashMap 是为并发环境设计的，如果允许 value 为 null，调用 `get(key)` 返回 null 时，你没法判断是 key 不存在还是 value 本身就是 null。 单线程下这个问题可以用 `containsKey` 来区分，但在并发环境下，这两步操作之间可能有其他线程在修改 map，导致判断失效。Doug Lea 设计时直接禁止 null，从根源上避免了这种歧义。

并发场景下的歧义问题：

1. 线程 A 调用 `get(key)` 返回 null
2. 线程 A 调用 `containsKey(key)` 想确认 key 是否存在
3. 在这两步之间，线程 B 可能执行了 `put(key, value)` 或 `remove(key)`
4. 导致线程 A 的判断结果不可靠

另一个原因是简化实现，如果允许 null，代码里面就需要频繁的去判断 null 到底是代表 key 不存在或者是值本来就是 null。

对比一下各种 Map 对 null 的支持：

|Map 类型|key 允许 null|value 允许 null|
|---|---|---|
|HashMap|允许|允许|
|Hashtable|不允许|不允许|
|ConcurrentHashMap|不允许|不允许|
|TreeMap|不允许|允许|
|LinkedHashMap|允许|允许|

HashMap 允许 null 是因为它设计给单线程场景用，没有并发歧义问题。Hashtable 虽然是线程安全的，但它诞生于 JDK 1.0，当时设计就不允许 null，ConcurrentHashMap 沿用了这个约定。


# 25、Java 中的 CopyOnWriteArrayList 是什么？

CopyOnWriteArrayList：线程安全，写时复制。 
读操作不加锁，写操作加锁。在进行写操作的时候，会复制一份原数组出来，然后在新的数组上进行操作，读操作还是在老数组上。 
适合读多写少的场景，比如配置列表、监听器列表这种写入频率低但读取频繁的数据。
复制数组有一定的性能消耗，而且消耗内存。

写时复制机制： 
1）写操作加锁 
2）复制当前数组得到新数组 
3）在新数组上执行修改 
4）用新数组替换旧数组 
5）读操作无锁，直接读当前数组

## 面试官追问

提问：CopyOnWriteArrayList 和 `Collections.synchronizedList` 有什么区别？ 
回答：synchronizedList 是给所有方法加 synchronized，读和写都要抢锁，并发度低。CopyOnWriteArrayList 读操作完全无锁，只有写操作加锁，读多写少时性能好很多。另外 synchronizedList 迭代时需要手动加锁，CopyOnWriteArrayList 的迭代器是快照，不需要加锁。

提问：写时复制会不会有内存问题？ 
回答：会。每次写操作都产生一个新数组，旧数组要等没有线程引用才能被 GC 回收。如果写操作很频繁，内存里会同时存在多个数组副本，可能触发频繁 GC 甚至 OOM。所以数据量大或写入频繁的场景不应该用 CopyOnWriteArrayList。

提问：CopyOnWriteArrayList 能保证实时一致性吗？ 
回答：不能。读操作读到的是当前数组的快照，如果读的过程中有写操作完成，读操作看不到这个写入。这是它用无锁换来的代价。如果业务要求读到最新数据，得在外层自己加锁控制。

提问：CopyOnWriteArrayList 在迭代的时候能修改吗？ 
回答：可以。CopyOnWriteArrayList 的迭代器是在创建时拿到当时的数组快照，后续的修改是在新数组上进行的，不会影响迭代器正在遍历的老数组，所以不会抛 ConcurrentModificationException。代价是迭代器看到的数据可能是旧的，但这个 trade-off 在读多写少的场景下是可以接受的。

提问：CopyOnWriteArrayList 的迭代器支持 remove 操作吗？ 
回答：不支持。调用迭代器的 `remove()` 会直接抛 UnsupportedOperationException。因为迭代器拿到的是快照，快照是只读的，不允许通过迭代器修改。要删元素只能调用 CopyOnWriteArrayList 自己的 remove 方法。


# 26、你遇到过 ConcurrentModificationException 错误吗？它是如何产生的？

这是 Java 集合的 fail-fast 机制抛出的异常，专门用来检测"一边遍历一边改"的操作。 在非线程安全的集合里，如果你边迭代边修改，可能会出现数据丢失、跳过元素等奇怪问题。Java 不想让你糊里糊涂地跑下去，干脆在检测到修改时直接抛异常，让问题早点暴露出来。

它的实现原理很简单：集合内部维护一个 modCount 变量，记录修改次数。每次 add、remove 都会让 modCount 加 1。迭代器创建时会把当前 modCount 存到 expectedModCount 里，每次调用 next() 前都检查这俩值是否相等，不相等就抛 ConcurrentModificationException。

## 扩展知识 

单线程也能触发 很多人以为这个异常只在多线程才会出现，其实单线程用 for-each 循环直接 remove 也会触发：

```
List<String> list = new ArrayList<>(Arrays.asList("A", "B", "C"));
for (String s : list) {
    if ("A".equals(s)) {
        list.remove(s); // 直接调 list.remove()，必崩
    }
}
```

for-each 底层就是迭代器，你绕过迭代器直接改集合，modCount 就对不上了。

解决方法：

1. 使用Iterator遍历集合，使用remove方法安全的删除元素
```
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    if ("A".equals(it.next())) {
        it.remove();  // 迭代器自己删，会同步更新 expectedModCount
    }
}
```

2. 使用并发安全的容器。例如ConcurrentHashMap、CopyOnWriteList等
3. SYnchronized或者ReentrantLock显示控制