我们已经开发了一些代码，比较完美的是暂时还没有出现错误。每个库都可以成功调用，用户从不输入无效的数据，并且资源丰富且易获得。但事事无常。欢迎来到真实的世界。

在真实的世界中错误时常发生。好的程序和程序会预计到它们的出现并且合理地处理它们。不过要做到这点并是如同想像的那么简单。通常一段发现错误的代码是没有相应的上下文指导其如果进行下一步的。比如，当尝试打开一个不存在的文件时，有些环境是可以接受的，对另外一些环境却是重大的错误。你的文件处理模块是如何做的呢？

传统方式都是返回错误码。`open`
方法会返回指定值用于表达当前操作的失败。这个值通过调用过程传递回去，直到某人想对其做出反应为止。

这种处理方式的问题在于管理过多的错误代码会十分痛苦。如果一个函数按顺序分别调用了
`open`，`read`，`close`，每个方法都可能返回错误信息，这个函数的调用者应该如何从返回值中区分这些错误代码？

异常最大程度地解决了这个问题。异常可以让你将错误信息打包成一个对象。异常对象会自动传回调用栈，直到运行时系统发现它，并且能明确这种类型的异常如何处理时为止。

## 异常类

`Exception` 类及其子类的对象都可以将异常信息包装起来。Ruby
预定义了一个整洁的异常体系，详情可见在 91 页的表
8.1。如同稍后我们要了解的一样，这个体系让我们更容易考虑对异常的处理。

当你需要抛出异常时，你可以用预定义的 `Exception` 类，也可以用自己定义的。如果想自定义异常，需要将其作为 `SandardError` 的子类，或继承 `SandardError` 的子类。如果不这样做，自定义的异常默认是不会被捕捉的。

每个 `Exception`
都关联着信息字符串和栈内回溯信息。如果是你自定义的异常，你也可以添加额外的信息。

## 处理异常

我们的点唱机通过 TCP
接口从网络下载歌曲。最简单的代码可以这个写：

```ruby
opFile = File.open(opName, "w")
while data = socket.read(512)
  opFile.write(data)
end
```

如果在下载中途遇到重大的报错应该怎么办？可以确认的是，我们不希望在歌单中存储未传输完成的歌曲。

让我们添加一些异常处理的代码并看看对我们是否有帮助。我们用 `begin/end`
将可能会抛出异常的代码包围起来，并用 `rescue` 语法告诉 Ruby
我们需要处理的异常类型。在这个例子中，我们主要关注
`SystemCallError` 异常（当然，这也暗含了 `SystemCallError`
的异常子类），这就是需要通过 `rescue`
处理的事情。在错误处理块的代码块中，我们不仅要报告错误，关闭和删除输出文件，还需要将异常抛出。

```ruby
opFile = File.open(opName, "w")
begin
  # Exceptions raised by this code will
  # be caught by the following rescue clause
  while data = socket.read(512)
    opFile.write(data)
  end

rescue SystemCallError
  $stderr.print "IO failed: " + $!
  opFile.close
  File.delete(opName)
  raise
end
```

当异常被抛出时，包括随后处理的异常，Ruby 都会将它们的 `Exception`
对象引用关联至全局变量 `$!`
（这个感叹号反应出我们面对代码出现的错误时表示的惊讶）。在之前的例子中，我们通过变量对错误信息进行格式化。

在关闭及删除文件之后，我们直接调用 `raise`
并且没有传递参数，它会通过 `$!`
抛出异常。这是一个有用的技巧，它允许你写的代码对异常进行过滤，将当前无法处理的异常抛出至更高层级。不过对于错误流程它也喜欢实现一个继承体系。

在 `begin` 代码块中你也会有多个 `rescue` 句式，每个 `rescue`
都可以指定多个异常抛出。在每个 `rescue` 语句的结尾你都会给
Ruby 一个局部变量名以接收匹配的异常。许多人发现这样比 `$!`
全局替换的方式可读性更高。

```ruby
begin
  eval string
rescue SyntaxError, NameError => boom
  print "String doesn't compile: " + boom
rescue StandardError => bang
  print "Error running script: " + bang
end"'"
```

Ruby 是如何决定哪个 `rescue` 语句应该执行的？它的执行方式和
`case` 声明十分相似。对 `begin` 代码块中的每个 `rescue` 语句而言，Ruby
依次将引发的异常与每个参数进行比较。如果引发的异常与参数匹配，Ruby
将执行 `rescue` 体的代码并停止查找。匹配操作是通过
`$!.kind_of?(parameter)`
方法实现，因此无论异常与参数是相同的类还是参数是异常的祖先类都将匹配成功。如果 `rescue` 是无参语句，会默认参数是 `StandardError`。

如果没有任何 `rescue` 语句可以匹配，或异常是在 `begin/end`
代码块外被引发，Ruby
将移动堆栈并在调用者中寻找异常处理器，如果没有找到将延着调用链一直查找。

尽管 `rescue` 语句的参数代表 `Exception`
类的名字，但实际上这些参数可以是任意返回 `Exception`
类的表达式（也包括方法调用）。

### 打扫房间

### 再做一次

## 抛出异常

## 捕捉和抛出

****

> 本文翻译自《Programming Ruby》，主要目的是自己学习使用，文中翻译不到位之处烦请指正，如需转载请注明出处
>
> 本章原文为 [Exceptions, Catch, and
> Throw](https://ruby-doc.com/docs/ProgrammingRuby/html/tut_exceptions.html)

