Ruby
提供了两种管理程序的基本方式，所以你可以同时运行程序的不同部分。你可以通过多线程分离同一程序中多个合作任务，你也可以通过多进程分离不同程序间的任务。让我们依次来看一下。

## 多线程

通常可以使用 Ruby 的线程一次性做两件事。这些都是进程内，并且在 Ruby 解释器中实现的。这种方式使 Ruby 线程变得便携，它不需要依赖操作系统，而且使用原生线程也不会获得什么好处。你可能会体验到线程饥饿（由于低优先权的线程没有机会运行）。如果你管理的线程发生了死锁，整个进程可能会逐渐停止。如果某些线程调用操作系统需要花费较长时间，所有线程都将挂起，直到解释器获得控制权。不过，还要让这些潜在的问题阻止你，Ruby 线程是一种轻量级且让代码有效获得并发功能的方式。

### 创建 Ruby 线程

创建新线程的方式十分直接。下面是一段简单的代码，用于对网页的平行下载。对每个请求而言，代码都为其创建了分隔的线程对 HTTP 交互进行处理。

```ruby
require 'net/http'

pages = %w( www.rubycentral.com
            www.awl.com
            www.pragmaticprogrammer.com
           )

threads = []

for page in pages
  threads << Thread.new(page) { |myPage|

    h = Net::HTTP.new(myPage, 80)
    puts "Fetching: #{myPage}"
    resp, data = h.get('/', nil )
    puts "Got #{myPage}:  #{resp.message}"
  }
end

threads.each { |aThread|  aThread.join }
```

结果是：

```ruby
Fetching: www.rubycentral.com
Fetching: www.awl.com
Fetching: www.pragmaticprogrammer.com
Got www.rubycentral.com:  OK
Got www.pragmaticprogrammer.com:  OK
Got www.awl.com:  OK
```

让我们观察上面代码的细节，其中有一些精妙的知识点需要了解。

新线程由 `Thread.new` 创建。伴随创建时编写的代码块表示着新线程运行时将会执行的代码。在我们例子中，代码块通过 `net/http` 库从我们定义的网站获取首页数据。我们也清晰地记录了对于这些网页的平行摘取结果。

当创建线程时，我们将需要的 HTML 页面作为入参传递。这个入参被传递至代码块内作为 `myPage`。为什么我们这样做，而不是直接在代码块中使用 `page` 变量？

线程共享线程启动时的所有全局变量，实例变量和局部变量。任何有兄弟姐妹的人都会告诉你，分享不一定是件好事。在这个例子中，如果三个线程都共享 `page` 变量。第一个线程启动时，`page` 被置为 `http://www.rubycentral.com`。同时，循环创建的其他线程也开始运行。第二次时 `page` 被置为 `http://www.awl.com`。如果第一个线程还没有结束对 `page` 变量的使用，此时它使用的 `page` 将会是新值。这样的问题是很难跟踪的。

不过，在线程代码块中创建的局部变量对线程来说是真正局部私有的，每个每种都将拥有这些变量的拷贝。在我们的例子中，`myPage` 变量将归属于同时被创建的线程，每个线程也都将拥有属于自己的网页拷贝。

### 操作线程

在上个例子中应该有人敏锐地关注到了最后一行代码。为什么我们需要让每个创建的线程调用 `join` 方法？

当一个 Ruby 程序停止时，所有运行的线程将会被杀死，不论这些线程当前处于什么状态。然而，你可以通过调用 `Thread#join` 方法使程序等待一个特殊线程结束后再停止。只有提供的线程完成后调用的特殊线程才会停止。通过对每个请求者线程调用 `join` 方法，你可以确认所有的三个请求在主程序停止前都已经完成。

关于 `join` 还需要提到一点，我们需要通过一些其他的例程来操作线程。首先，当前线程总是通过 `Thread.current` 方法访问。你也可以通过 `Thread.list` 获取线程列表，这个列表中有所有可运行的和已经停止的 `Thread` 对象。你可以用 `Thread#status` 和 `Thread#alive?` 确认指定线程的状态。

你也可以用 `Thread#priority=` 调整线程的权重。高权重的线程将会在低权重的线程之前运行。我们还会讨论线程调度，停止和启动线程等等。

### 线程变量

如同上一部分我们提到的一样，一个线程可以正常地访问被创建时作用域中的变量。归属于线程代码块的变量只归属于此线程，并且不能共享。

但是如果我需要每个线程中的变量能被其他线程（包括主线程）访问时要怎么办？`Thread` 有一个特殊能力，它允许线程本地变量能被创建以及通过名字访问。你可以简单地将线程对象视作 `Hash`，并通过 `[]=` 写入元素和通过 `[]` 读取元素。在这个例子中，每个线程都以本地变量的形式记录了 `count` 变量的当前值，并且 `count` 变量以 `mycount` 作为键。（这段代码中有一个竞态条件，但我们还没有讲过同步问题，所以我们现在暂时先忽略它）。

```ruby
count = 0
arr = []
10.times do |i|
  arr[i] = Thread.new {
    sleep(rand(0)/10.0)
    Thread.current["mycount"] = count
    count += 1
  }
end
arr.each {|t| t.join; print t["mycount"], ", " }
puts "count = #{count}"
```

结果是：

```ruby
8, 0, 3, 7, 2, 1, 6, 5, 4, 9, count = 10
```

主线程会等待子线程完成然后打印每个线程中捕获的 `count` 值。为了让例子更加有趣，在记录数值之前我们让每个线程进行一个随机时间的等待。

### 线程与异常

如果线程抛出了没有处理的异常会发生什么？这种情况需要依赖于 `abort_on_exception` 标识的设置，关于具体情况的内容在 384 和 387 页。

`abort_on_exception` 默认条件是 `false`，这种情况下未处理的异常会直接杀掉当前线程，剩下的所有线程还将继续运转。在下面的例子中，线程 3 将崩溃并且不会再产生任何输出内容。不过，你依然可以观察到其他线程的记录。

```ruby
threads = []
6.times { |i|
  threads << Thread.new(i) {
    raise "Boom!" if i == 3
    puts i
  }
}
threads.each {|t| t.join }
```

结果是：

```ruby
0
1
2
4
5
prog.rb:4: Boom! (RuntimeError)
from prog.rb:80:in `join'
from prog.rb:8
from prog.rb:8:in `each'
from prog.rb:80
```

不过，将 `abort_on_exception` 设置为 `true` 时，未处理的异常将导致所有运行的线程被杀掉。一旦线程 3 死亡就不会再有任何线程的输出出现。

```ruby
Thread.abort_on_exception = true
threads = []
6.times { |i|
  threads << Thread.new(i) {
    raise "Boom!" if i == 3
    puts i
  }
}
threads.each {|t| t.join }
```

结果是：

```ruby
0
1
2
prog.rb:5: Boom! (RuntimeError)
from prog.rb:7:in `initialize'
from prog.rb:7:in `new'
from prog.rb:7
from prog.rb:3:in `times'
from prog.rb:3'
```

## 控制线程调度器

在设计良好的应用中，你通常让线程做自己的事情，在多线程应用中构建时序依赖通常被认为是种糟糕形式。

不过，有时线程也需要控制。或许点唱机中有一个线程进行灯光展示。当音乐停止时我们需要让它也暂停。你可能会按照生产者-消费者模式（如果生产者产品积压订单消费者必须暂停）管理两个线程。

`Thread` 类提供了一些方法控制线程调度器。可以调用 `Thread.stop` 停止线程，而 `Thread#run` 是指派特定线程进行运行。`Thread.pass` 通过调度当前线程让其他线程运行，并且 `Thread#join` 和 `Thread#value` 会推迟线程的调用，直到被提供的线程结束。

我们会在下面这个完全没有意义的例子中展示这些特性。

```ruby
t = Thread.new { sleep .1; Thread.pass; Thread.stop; }
t.status      »"sleep"
t.run
t.status      »"run"
t.run
t.status      »false
```

然而，通过这些基本方式要获得真正的同步性最多成败各半，并且还总有竞态条件等着攻击你一下。而且当你是基于共享数据运转时，竞态条件会保持较长时间，同时也会带来令人沮丧的调试情况。所幸，线程还有一个额外功能是临界区的概念。通过这个能力，我们可以构建一些安全的同步性方案。

## 互斥

阻止其他线程运行的最低级别方法是使用全局「线程边界」条件。当条件被设置为 `true`（使用 `Thread.critical=` 方法） 时，调度器不会再调度已经存在的线程进行运转。但是，这并不会阻止新线程被创建和运行。某些线程操作（比如，停止或杀掉线程，使当前线程休眠或抛出异常）会导致在临界情况下线程也会被调度。

直接使用 `Thread.critical=` 确实也可行，不过并不是太方便。幸运地是，Ruby 库中还有几个实现类似功能的方法。这些方法中有两个比较好用，分别是 `Mutex` 类和 `ConditionVariable` 类，它们都是作为 `thread` 库中的模块使用，可以从 457 页文档开始了解相关内容。

### Mutex 类

`Mutex` 是一个实现了互斥访问共享资源基本信号锁的类。也就是说，在同一给定时间只能有一个线程持有锁。其他线程可能会选择排队等待锁，也可能选择获取一个指明锁不可用的即时错误。

当需要原子更新共享数据时互斥通常会被使用。比如说我们需要更新一个交易中的两个变量。我们可以通过一个能够添加计数器的程序模拟这个过程。这个更新假设是原子性的，真实世界也不太可能看到关于不同值的计数器。没有任何类型的互斥控制它将不会运转。

```ruby
ount1 = count2 = 0
difference = 0
counter = Thread.new do
  loop do
    count1 += 1
    count2 += 1
  end
end
spy = Thread.new do
  loop do
    difference += (count1 - count2).abs
  end
end
sleep 1
Thread.critical = 1
count1                    »184846
count2                    »184846
difference                »58126
```

通过这个例子可以看到 spy 线程被唤醒了许多次，并且还有 `count1` 和 `count2` 不一致的值。

所幸我们还可以用互斥锁解决这个问题。

```ruby

require 'thread'
mutex = Mutex.new

count1 = count2 = 0
difference = 0
counter = Thread.new do
  loop do
    mutex.synchronize do
      count1 += 1
      count2 += 1
    end
  end
end
spy = Thread.new do
  loop do
    mutex.synchronize do
      difference += (count1 - count2).abs
    end
  end
end
```

```ruby
sleep 1
mutex.lock
count1           »21192
count2           »21192
difference       »0
```

通过将所有共享数据的访问都置于互斥锁的控制下数据得以保持了一致性。不太圆满的是，你可以计数结果上看出程序的性能受到了一定的影响。

### 条件变量

使用互斥锁保护临界数据有时并不足够。假如你处于临界情形中，但是你需要等待一些特殊资源时。如果你的线程是通过休眠方式等待资源，由于线程不能进入临界区（比如原始进程将它锁定的时候）就有可能导致它无法释放资源。你需要临时性放弃排他性地使用临界区域，同时告诉大家你正在等候资源。当资源可以使用时，你需要同时获取资源和锁。

这正是条件变量的用武之地。一个条件变量就是一个信号，这个信号表明资源已经被分配并且被互斥锁保护。当你需要不可用的资源时你需要等待一个条件变量。这个行为会使相应的互斥锁将锁释放。当一些其他线程信号表明资源可用时，原始线程将结束等待并立即获取临界区上的锁。

```ruby
require 'thread'
mutex = Mutex.new
cv = ConditionVariable.new

a = Thread.new {
  mutex.synchronize {
    puts "A: I have critical section, but will wait for cv"
    cv.wait(mutex)
    puts "A: I have critical section again! I rule!"
  }
}

puts "(Later, back at the ranch...)"

b = Thread.new {
  mutex.synchronize {
    puts "B: Now I am critical, but am done with cv"
    cv.signal
    puts "B: I am still critical, finishing up"
  }
}
a.join
b.join
```

结果是：

```ruby
(Later, back at the ranch...)
A: I have critical section, but will wait for cv
B: Now I am critical, but am done with cv
B: I am still critical, finishing up
A: I have critical section again! I rule!
```

关于同步性方案的选择可以参考 `monitor.rb` 和 `sync.rb`，它们都分布在 `lib` 子路径中。

## 运行多进程

### 生成新进程

### 独立的子进程

### 代码块和子进程

****

> 本文翻译自《Programming Ruby》，主要目的是自己学习使用，文中翻译不到位之处烦请指正，如需转载请注明出处
>
> 本章原文为 [Threads and Processes](https://ruby-doc.com/docs/ProgrammingRuby/html/tut_threads.html)

