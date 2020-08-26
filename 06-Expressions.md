一直以来我们使用 Ruby
的表达式时都表现得十分傲慢。毕竟，`a=b+c`
是标准事物。你完全可以不阅读本章也可以完成大量的 Ruby 代码工作。

但你的代码就不会写得那么愉快。

Ruby
中的第一个不同点在于任何操作都会返回合理的值，就像所有的事物都是表达式一样。实际上这是什么意思呢？

非常明显的就是声明链的功能。

```ruby
a = b = c = 0                »0
[ 3, 1, 7, 0 ].sort.reverse  »[7, 3, 1, 0]
```

或许还没有那么明显，一般情况下在 C 和 Java 中的声明都是 Ruby
中的表达式。例如，`if` 和 `case`
表达式都会返回最后一个表达式的结果。

```ruby
songType = if song.mp3Type == MP3::Jazz
             if song.written < Date.new(1935, 1, 1)
               Song::TradJazz
             else
               Song::Jazz
             end
           else
             Song::Other
           end

 rating = case votesCast
          when 0...10    then Rating::SkipThisOne
          when 10...50   then Rating::CouldDoBetter
          else                Rating::Rave
          end
```

我们会从 70 页开始讨论 `if` 和 `case` 的更多内容。

## 操作符表达式

Ruby
很平常的语言一样有一些基本操作符（+,-,*,/等）。完整的操作符列表及它们的优先级在
219 页的表格 18.4 列出。

在 Ruby 中，许多操作符其实是方法的调用。当编写 `a*b+c`
的时候，你实际上是需要对象引用 `a` 执行方法 `*`，并且将 `b`
作为参数传递。然后你需要结果对象以 `c` 参数进行 `+`
的计算运行。这与下面的写法是等价的

```ruby
(a.*(b)).+(c)
```

因为万物皆对象，并且你也可以定义实例方法，所以你问题可以通过重新定义基础数学算法获得自己期望的答案。

```ruby
class Fixnum
  alias oldPlus +
  def +(other)
    oldPlus(other).succ
  end
end
1 + 2  »4
a = 3
a += 4 »8
```

实际中更有意义的点在于你可以如同构建对象一样参与到操作符表达式的编写中。例如，你也许需要从一首歌曲的中提取指定一段时间的音乐。我们可以通过下标操作符
`[]` 指定被提取的音乐。

```ruby
class Song
  def [](fromTime, toTime)
    result = Song.new(self.title + " [extract]",
                      self.artist,
                      toTime - fromTime)
    result.setStartTime(fromTime)
    result
  end
end
```

这段代码继承于 `Song` 的 `[]`
方法，并且定义了两个参数（开始时间和结束时间）。最后会返回一段位于传递的时间间隔间的音乐。接着我们就可以播放一首歌曲的简介了，如同下面代码写的一样：

```ruby
aSong[0, 0.15].play
```

## 混杂表达式

除了操作符表达式和方法调用，以及一些声明表达式（比如 `if` 和 `case`）之外，Ruby 中还有很多表达式的使用方式。

### 命令扩张

如果你用反引号或者 `%x`
前缀包围字符串，它将会以操作系统的命令方式执行。这种表达式的值是命令的标准输出。不过换行不会被影响，就如同有一个尾部返回或者换行符让你从操作系统回来一样。

```ruby
`date`                  »"Sun Jun  9 00:08:26 CDT 2002\n"
`dir`.split[34]         »"lib_singleton.tip"
%x{echo "Hello there"}  »"Hello there\n"
```

你也可以使用扩张表达式，以及在命令字符串中使用常用的反义序列。

```ruby
for i in 0..3
  status = `dbmanager status id=#{i}`
  # ...
end
```

命令的退出状态值可以存储于全局变量 `$?` 。

### 反引号是灵活的

在命令的转出表达式描述中，我们讲过被反引号包围着的字符串默认以命令的方式执行。实际上，字符串是被传参至
「Kernel::\`」方法。你甚至可以重写它。

```ruby
alias oldBackquote `
def `(cmd)
  result = oldBackquote(cmd)
  if $? != 0
    raise "Command #{cmd} failed"
  end
  result
end
print `date`
print `data`
```

结果是：

```ruby
Sun Jun  9 00:08:26 CDT 2002
prog.rb:3: command not found: data
prog.rb:5:in ``': Command data failed (RuntimeError)
from prog.rb:10'
```

## 赋值

****

> 本文翻译自《Programming Ruby》，主要目的是自己学习使用，文中翻译不到位之处烦请指正，如需转载请注明出处
>
> 本章原文为
> [Expressions](https://ruby-doc.com/docs/ProgrammingRuby/html/tut_expressions.html)
