悲观地讲，就算使用 Ruby 编写程序也不能避免出现许多问题。虽然很抱歉谈论起这个问题。

但不需要担心！Ruby 拥有一些可以帮助我们调试的特性。稍后我们会看到这些特性，并且我们也会展示你使用 Ruby 时通常会遇到的问题，以及如何解决这些问题。

## Ruby 调试器

Ruby 本身带有调试器，并且可以在基础系统上很方便地构建。你可以通过 `-r debug` 调用解释器将调试器运转，也可以添加其他 Ruby 参数以及脚本名称。

```ruby
ruby -r debug [
            options
            ] [
            programfile
            ] [
            arguments
            ]
```

调试器支持一般情况下你期望的调试器功能功能，包括设置断点，步入和下一步方法调用，以及展示栈结构和变量。

它也可以列举指定对象或类定义的实例方法列表，还允许你列举和控制 Ruby 中的线程。131 页的表格 12.1 列举了在调试器中可用的命令。

如果你的 Ruby 也支持 `readline`，你可以将光标移回历史命令的前方，然后用编辑行的方式修改之前输入的命令。

下面通过一下简单的场景让你看看 Ruby 调试器是什么样的。

```ruby
% 
              ruby -rdebug t.rb
            
Debug.rb
Emacs support available.
t.rb:1:def fact(n)
(rdb:1) 
              list 1-9
            
[1, 10] in t.rb
=> 1  def fact(n)
   2    if n <= 0
   3      1
   4    else
   5      n * fact(n-1)
   6    end
   7  end
   8
   9  p fact(5)
(rdb:1) 
              b 2
            
Set breakpoint 1 at t.rb:2
(rdb:1) 
              c
            
breakpoint 1, fact at t.rb:2
t.rb:2:  if n <= 0
(rdb:1) 
              disp n
            
  1: n = 5
(rdb:1) 
              del 1
            
(rdb:1) 
              watch n==1
            
Set watchpoint 2
(rdb:1) 
              c
            
watchpoint 2, fact at t.rb:fact
t.rb:1:def fact(n)
1: n = 1
(rdb:1) 
              where
            
--> #1  t.rb:1:in `fact'
    #2  t.rb:5:in `fact'
    #3  t.rb:5:in `fact'
    #4  t.rb:5:in `fact'
    #5  t.rb:5:in `fact'
    #6  t.rb:9
(rdb:1) 
              del 2
            
(rdb:1) 
              c
            
120'
```

## 交互式 Ruby

### 支持的编辑器

## 它不运行了！

## 它太慢了！

### 创建本地边界封锁

### 使用分析器

****

> 本文翻译自《Programming Ruby》，主要目的是自己学习使用，文中翻译不到位之处烦请指正，如需转载请注明出处
>
> 本章原文为 [When Trouble Strikes](http://ruby-doc.com/docs/ProgrWhen%20Trouble%20StrikesammingRuby/html/trouble.html)
