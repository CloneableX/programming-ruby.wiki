我们已经实现了很多点唱机的代码片段，但我们疏忽了一些问题。虽然我们已经了解过数组，散列表以及
`procs`，但是还没有了解过 Ruby
的基础类型：数字，字符串，范围和正则表达式。让我们通过本章的内容学习了解这部分知识。

## 数字

Ruby
支持整型和浮点型数字。整型的长度不定（最大值由系统的可用存储决定）。在指定范围内创建的整型数是以二进制的形式保存（一般范围为 -2<sup>30</sup> 到 2<sup>30</sup>-1 或者 -2<sup>62</sup> 到 2<sup>62</sup>-1 之间），这个范围内的整型数都是 `Fixnum` 类的对象。超过这个长度范围的整型数就以 `Bignum` 类型存储（当前以一组变长的短整型数实现）。这个过程是透明的，Ruby 会自动管理类型的转换。

```ruby
num = 8
7.times do
  print num.type, " ", num, "\n"
  num *= num
end
```

结果是

```rubyFixnum 8
Fixnum 64
Fixnum 4096
Fixnum 16777216
Bignum 281474976710656
Bignum 79228162514264337593543950336
Bignum 6277101735386680763835789423207666416102355444464034512896
```

你可以使用一个开头符号书写整形数，开头符号起着标识作用（0 是八进制，0x
是十六进制，0b
是二进制），标识符号后跟一串数字。下划线在数字串中会被忽略。

```ruby
123456                    # Fixnum
123_456                   # Fixnum (underscore ignored)
-543                      # Negative Fixnum
123_456_789_123_345_789   # Bignum
0xaabb                    # Hexadecimal
0377                      # Octal
-0b101_010                # Binary (negated)
```

可能你还接触过以 ASCII
码或者问号开头的转义序列表示的整型数。控制和元组合也可以用
?\C-x，?\M-x 和 \M-\C-x 生成。数值的控制版本与 `value & 0x9f`
相似。数值的元版本是 `value | 0x80`。所以 ?\C-?
会生成「删除」的 ASCII 码——0177。

```ruby
?a                        # character code
?\n                       # code for a newline (0x0a)
?\C-a                     # control a = ?A & 0x9f = 0x01
?\M-a                     # meta sets bit 7
?\M-\C-a                  # meta and control a
?\C-?                     # delete character
```

一个带有小数点或者以指数形式表示的数字都会被转换为 `Float`
对象，相当于自然体系中的 `double`
数据类型。你一定会在小数点后跟上数字，比如 `1.e3` 会尝试将 `e3` 调用
`Fixnum` 类中的方法。

所有的数字都是对象，并且表现各种各样的信息（会在 290，313,315，323 和
349 页列举）。因此和 C++ 不一样，需要编写 aNumber.abs
获得绝对值，而不是编写 abs(aNumber)。

整型数也支持几种有用的迭代器。刚才我们已经见到过其中的一些用法，例如
`7.times`。还有一些是 `upto` 和
`downto`，分别表示在两个整型数之间向上或向下遍历，还有 `step`
也是一种使用方式，它的用法与 `for` 循环十分相似。

```ruby
3.times        { print "X " }
1.upto(5)      { |i| print i, " " }
99.downto(95)  { |i| print i, " " }
50.step(80, 5) { |i| print i, " " }
```

结果是

```ruby
X X X 1 2 3 4 5 99 98 97 96 95 50 55 60 65 70 75 80
```

最后，需要提醒一下 Perl
语言用户。当使用表达式时，包含数字的字符串并不会被自动转换为数字。这会导致从文件中读取数字时通常是使用字节。下面的代码（可能）不会达到我们的期望。

```ruby
DATA.each do |line|
  vals = line.split    # split line, storing tokens in val
  print vals[0] + vals[1], " "
end
```

文件中内容如下

```ruby
3 4
5 6
7 8
```

结果程序会输出 `34 56 78`。为什么会这样？

因为读取文件的输入是以字符串而不是数字。所以加号是针对字符串的计算，于是我们就看到了如上所述的结果。如果要处理这个问题，可以通过
`String#to_i` 方法将字符串转换为整型数进行处理。

```ruby
DATA.each do |line|
  vals = line.split
  print vals[0].to_i + vals[1].to_i, " "
end
```

结果是

```ruby
7 11 15
```

## 字符串

Ruby 中的字符串就是单纯的 8
比特的字节序列。字符串通常保存可打印的字符，但这还是必要条件，因为字符串也可以保存二进制数据。字符串是
`String` 类的对象。

字符串通过用字符表达式表达，在引号之间的字符就是字符串。因为二进制数据在源码中较难表示的，你可以在字符串中使用转义字符处理。每一个二进制数据在编译阶段都会被相应的二进制值替换。在不同引号的字符串中会有不同级别的替换执行等级。在单引号字符串中，两个连续反斜杠会被一个反斜杠替换，一个反斜杠加单引号会转换成一个单引号。

```ruby
'escape using "\\"'   »escape using "\"
'That\'s right'       »That's right
```

双引号字符串支持一堆转义序列。最常用的应该是
`\n`，可以用来换行。203 页的表 18.2
展示了完整列表。而且，你可以在字符串中使用 Ruby 表达式 `#{ expr }`
进行替换。如果表达式只是一个全局变量或者一个类变量，或者一个实例变量，这些情形都可以忽略花括号。

```ruby
"Seconds/day: #{24*60*60}"      »Seconds/day: 86400
"#{'Ho! '*3}Merry Christmas"Ho  »Ho! Ho! Ho! Merry Christmas
"This is line #$."              »This is line 3
```

还有更多的方式可以构造字符串，包括 %q，%Q 和 here document。

%q 和 %Q 分别表示单引号和双引号的字符串。

```ruby
%q/general single-quoted string/      »general single-quoted string
%Q!general double-quoted Stringing!   »general double-quoted string
%Q{Seconds/day: #{24*60*60}}          »Seconds/day: 86400
```

字符 `q` 和 `Q`
后跟随的字符是一个分隔符。如果它是一个左花括号，左中括号，中小括号或者小于符号，一直到相应的闭符号内的代码都会被作为字符串读取。其他的情况就是直到相同的分隔符之间都会被认为是一个字符串。

接着，你可以通过 here document 创建字符串。

```ruby
aString = <<END_OF_STRING
    The body of the string
    is the input lines up to
    one ending with the same
    text that followed the '<<'
END_OF_STRING
```

here document 由跟随在 `<<`
字符后的标记间的字符串组成，但不包含标记字符。一般情况下，第一行的起始就是标记符。如果你在
`<<` 后跟随减号，你就可以缩进标识符。

```ruby
print <<-STRING1, <<-STRING2
   Concat
   STRING1
      enate
      STRING2
```

结果是

```ruby
     Concat
        enate
```

### 使用字符串工作

> 本文翻译自《Programming Ruby》，主要目的是自己学习使用，文中翻译不到位之处烦请指正，如需转载请注明出处
>
> 本章原文为
> [Standard Types](https://ruby-doc.com/docs/ProgrammingRuby/html/tut_stdtypes.html)
