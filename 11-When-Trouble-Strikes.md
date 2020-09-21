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

如果你希望能运用 Ruby，那它被称作交互式 Ruby 的能力—— irb 就非常适用。irb 本质上就是 Ruby 的 shell，它与操作系统的 shell 非常相似（都是通过任务控制完成）。并且它提供了一个你可以在真实环境中使用 Ruby 操作的环境。你可以通过命令提示符运行它。

```ruby
irb [
            irb-options
            ] [
            ruby_script
            ] [
            options
            ]
```

irb 会显示你完成的每个表达式的值。有如下例子：

```ruby
% irb
irb(main):001:0> 
              a = 1 +
            
irb(main):002:0* 
              2 * 3 /
            
irb(main):003:0* 
              4 % 5
            
2
irb(main):004:0> 
              2+2
            
4
irb(main):005:0> 
              def test
            
irb(main):006:1> 
              puts "Hello, world!"
            
irb(main):007:1> 
              end
            
nil
irb(main):008:0> 
              test
            
Hello, world!
nil
irb(main):009:0> 
```

irb 也允许你创建子会话，每个子会话也有自己的上下文。例如，你可以用与原始会话一致的上下文创建子会话，或者通过特定类或实例的上下文完成对子会话的创建。普通的会话在 126 页图 12.1 中展示，而且也显示了如何创建子会话和对它们进行切换。

对于所有关于 irb 支持的命令的描述可以查看 517 页开始的内容。

和调试器一样，如果你的 Ruby 版本是构建于 GNU Readline 支持之上，你便可以使用箭头键或者 vi 风格键绑定编辑单独行，也可以回到之前的命令行再执行或编辑它，就如同 shell 命令一样。

irb 是一个非常好的学习工具，如果你想快速验证一个想法并看到它运行，irb 是一个非常便捷的工具。

### 支持的编辑器

Ruby 被设计为一次读取一个程序，这意味着你可以传递一个完整的程序给 Ruby 的标准输入，它将运转良好。

我们在编辑器中运行 Ruby 代码时也会从这个特性获益。例如，在 Emacs 中，你可以选择一块 Ruby 字符并且用命令 `Meta-|` 运行它。Ruby 解释器会将选择区域作为标准输入，然后输出至叫做 「Shell Commad Output」的缓冲区。在编写这本书的时候这个特性让我们工作很顺手，比如可以选择一段中的几行代码并运行它们。

你还可以通过 vi 编辑器实现类似的功能，vi 编辑器中可以使用 「:!ruby」将运行输出替换程序字符，或者使用「:w !ruby」可以不受缓冲影响地显示输出。其他编辑器也有类似的特性。

当我们进行这个主题时，也许是个好机会，我们可以了解该改造版中包含了一种用于 Emacs 的 Ruby 模式也就是 misc/Ruby-mode.el。在 vim 中也有一些语法高亮，jed 以及其他的编辑器也非常好用。可以查看 Ruby 的 FAQ 了解学前情况和可用性。

## 它不运行了！

## 它太慢了！

### 创建本地边界封锁

### 使用分析器

****

> 本文翻译自《Programming Ruby》，主要目的是自己学习使用，文中翻译不到位之处烦请指正，如需转载请注明出处
>
> 本章原文为 [When Trouble Strikes](http://ruby-doc.com/docs/ProgrWhen%20Trouble%20StrikesammingRuby/html/trouble.html)
