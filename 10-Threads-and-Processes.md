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

### 线程变量

### 线程与异常

## 控制线程调度器

## 互斥

### 条件变量

## 运行多进程

### 生成新进程

### 独立的子进程

### 代码块和子进程

****

> 本文翻译自《Programming Ruby》，主要目的是自己学习使用，文中翻译不到位之处烦请指正，如需转载请注明出处
>
> 本章原文为 [Threads and Processes](https://ruby-doc.com/docs/ProgrammingRuby/html/tut_threads.html)

