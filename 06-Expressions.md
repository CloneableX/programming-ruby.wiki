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

如同之前所有例子中展示的一样，我们使用了许多赋值的特性。或许也是到我们谈论这些知识的时候了。

赋值声明就是将左边的值或者属性指向右边的值。并且会返回值作为赋值表达式的结果。这意味着你可以使用链式调用赋值，也可以在意想不到的地方使用赋值。

```ruby
a = b = 1 + 2 + 3
a                  »6
b                  »6
a = (b = 1 + 2) + 3
a                  »6
b                  »3
File.open(name = gets.chomp)
```

Ruby
中有两种基本的赋值方式。一种是将对象引用赋值给变量或者常量。这种赋值是语言天生就有的。

```ruby
instrument = "piano"
MIDDLE_A = 440
```

赋值的另一种形式是左侧已经包含了对象属性或元素的引用。

```ruby
aSong.duration = 234
instrument["ano"] = "ccolo"
```

这些形式都比较特别，因为都是通过左侧值调用方法实现的，这意味着你可以重写它们。

我们已经了解了如何定义可写的对象属性。一般定义一个以等号结尾的名字的方法即可。方法会接收赋值的右侧值为参数。

```ruby
class Song
  def duration=(newDuration)
    @duration = newDuration
  end
end
```

自然而然地，属性的设置方法必须与内部实例参数一致，否则就必须为每个可写的属性创建相应的属性读取方法（反之亦然）。

```ruby
class Amplifier
  def volume=(newVolume)
    self.leftChannel = self.rightChannel = newVolume
  end
  # ...
end
```

> **提示：在类中使用访问器**
>
> 为什么我们在上面的例子中会写为
> `self.leftChannel`？这是因为可写属性有一个隐藏问题。一般情况下，类中的方法都可以调用相同类中或超类中的其它方法（这种情况下隐含了调用者是
> `self` 的条件）。然而，对于属性设置器并不会照常运转。Ruby
> 解析到赋值操作，并会将左侧作为局部变量处理，而不是作为属性设置器调用。
>
>```ruby
> class BrokenAmplifier
>   attr_accessor :leftChannel, :rightChannel
>   def volume=(vol)
>     leftChannel = self.rightChannel = vol
>   end
> end
> ba = BrokenAmplifier.new
> ba.leftChannel = ba.rightChannel = 99
> ba.volume = 5
> ba.leftChannel   »99
> ba.rightChannel  »5
>```
> 我们忘记在给 `leftChannel` 赋值前添加 `self.`，所以 Ruby
> 将新的值存储为 `volume=`
> 方法的本地变量，对象的属性并没有发生变化。这个问题的追踪会变得十分棘手。

### 平行赋值

在第一周的编程课程中，你会被要求编写代码将两个变量的值进行交换。

```c
int a = 1;
int b = 2;
int temp;

temp = a;
a = b;
b = temp;
```

在 Ruby 中你可以更加便捷地做到这点。

```ruby
a, b = b, a
```

Ruby
的赋值可以进行有效的平行操作，所以被赋予的值不会被赋值本身影响。右边的值在进行赋值前已经按照匹配顺序评估给了左边的变量或属性。一些特意制作的例子可以说明这种方式。第二行分别将
`x`，`x+=1` 和 `x+=1` 的值分别赋值给了 `a`，`b`，`c` 变量。

```ruby
x = 0                            »0
a, b, c = x, (x += 1), (x += 1)  »[0, 1, 2]
```

当赋值超过一个左侧值时，右侧的表达式将会返回一个右侧值数组。如果赋值时左侧比右侧值多，多余的左侧值会设置为
`nil`。如果赋值时右侧比左侧多，额外的值会被忽略。如同 Ruby 1.6.2
描述的，如果赋值时是一个左侧值和多个右侧值，右侧值会被转换为数组并分配给左侧值。

你还可以用平行赋值收缩和展开数组。如果左侧值是以星号起始，所有剩下的右侧值都会被收集并作为数组赋值给左侧值。相似情况下，如果左侧值是数组并且以星号开头，它将会把所有元素展开。（如果右侧只有数组值，它将会自动展开）。

```ruby
a = [1, 2, 3, 4]
b,  c = a         »b == 1,c == 2
b, *c = a         »b == 1,c == [2, 3, 4]
b,  c = 99,  a    »b == 99,c == [1, 2, 3, 4]
b, *c = 99,  a    »b == 99,c == [[1, 2, 3, 4]]
b,  c = 99, *a    »b == 99,c == 1
b, *c = 99, *a    »b == 99,c == [1, 2, 3, 4]
```

### 嵌套赋值

平行赋值还有些特性应该被提及。赋值的左侧可能包含被小括号包含的列表。Ruby
将这些条目视作嵌套赋值声明。在继续更高级别的赋值前，会将与嵌套提取一致的右侧值赋值给小括号中的条目。

```ruby
b, (c, d), e = 1,2,3,4     »b == 1,c == 2,d == nil,e == 3
b, (c, d), e = [1,2,3,4]   »b == 15,c == 2,d == nil,e == 3
b, (c, d), e = 1,[2,3],4   »b == 1,c == 2,d == 3,e == 4
b, (c, d), e = 1,[2,3,4],5 »b == 1,c == 2,d == 3 e == 5
b, (c,*d), e = 1,[2,3,4],5 »b == 1,c == 2,d == [3, 4],e == 5
```

### 赋值的其他形式

不止是常见的一些语言中，在 Ruby 中也有语法的快捷方式，比如
`a=a+2` 写为 `a+=2`。

第二种形式是对第一种的内部转换。这意味着你需要按照你的期望在自己的类中定义相应操作符的方法。

```ruby
class Bowdlerize
  def initialize(aString)
    @value = aString.gsub(/[aeiou]/, '*')
  end
  def +(other)
    Bowdlerize.new(self.to_s + other.to_s)
  end
  def to_s
    @value
  end
end
a = Bowdlerize.new("damn ")  »d*mn
a += "shame"                 »d*mn sh*m*
```

## 执行条件

****

> 本文翻译自《Programming Ruby》，主要目的是自己学习使用，文中翻译不到位之处烦请指正，如需转载请注明出处
>
> 本章原文为
> [Expressions](https://ruby-doc.com/docs/ProgrammingRuby/html/tut_expressions.html)
