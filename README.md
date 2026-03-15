# Smalltalk Hello World Demo

本 Demo 展示如何使用 Smalltalk 语言编写最基本的 Hello World 程序。

## 关于 Smalltalk

Smalltalk 是一种纯面向对象的编程语言，由 Xerox PARC 在 1970 年代开发。它开创了许多现代编程概念，如即时编译、反射、垃圾回收等。Smalltalk 对后来的面向对象编程语言（如 Python、Ruby）产生了深远影响。

## 源代码

```smalltalk
"Smalltalk Hello World Demo"
"这是一个简单的 Smalltalk 程序，展示基本的输出功能"

Transcript show: '=============================='; cr.
Transcript show: '   Smalltalk Hello World Demo   '; cr.
Transcript show: '=============================='; cr.
Transcript show: 'Hello, World!'; cr.
Transcript show: 'Welcome to Smalltalk programming!'; cr.
Transcript show: 'Smalltalk is a pure object-oriented language'; cr.
```

## 代码说明

- **注释**: 使用双引号 `"..."` 包裹
- **Transcript**: Smalltalk 中的标准输出对象，类似于其他语言中的 stdout
- **show:**: 向 Transcript 发送消息，显示字符串
- **cr**: 发送换行消息（carriage return）
- **分号 (;)**: 消息链，允许在一个对象上连续发送多条消息

## 运行方式

### 运行
```bash
gst hello.st
```

或者在 Smalltalk 环境中交互式运行：
```bash
gst -q
```

然后输入：
```smalltalk
Transcript show: 'Hello, World!'; cr.
```

### 输出
```
==============================
   Smalltalk Hello World Demo
==============================
Hello, World!
Welcome to Smalltalk programming!
Smalltalk is a pure object-oriented language
```

## 扩展阅读

- [GNU Smalltalk 官方文档](https://www.gnu.org/software/smalltalk/)
- [Smalltalk 编程入门](https://www.tutorialspoint.com/smalltalk/index.htm)

## 相关信息

- 源码下载: https://github.com/freewind-demos/smalltalk-hello-world-demo/archive/refs/heads/main.zip
- 演示语言: Smalltalk
- 难度: 入门级
