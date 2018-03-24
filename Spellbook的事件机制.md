在[快速上手](https://github.com/Gh0u1L5/WechatSpellbook/wiki/快速上手)的最后两节，我们演示了如何创建简单的Plugin并将它添加到Spellbook引擎中。接下来让我们简单讲解一下Spellbook中两种基本的事件机制：Plugin与Hooker。

## Xposed的事件机制
在正式开始之前，先为不了解Xposed的读者简单讲解一下Xposed。这是之后所有内容的基础，已经了解Xposed的读者可以直接跳过。

Xposed作为一款久负盛名的DIY框架，其主要功能就是让使用者能够篡改任意一款App的内部逻辑。具体来说，它能够劫持每一次Java方法的调用，随意篡改参数、返回值或者直接跳过执行。

## Spellbook的事件机制
Plugin，直译就是“插件”，为了避免跟Xposed中的同名概念混淆，文档中所有的“插件”都是指Xposed插件，而英文“Plugin”则特指Spellbook中的Plugin。

在一个插件启动的时候，需要调用Spellbook.startup，向Spellbook注册自己需要使用的所有Plugin与Hooker（）。
实现[com.gh0u1l5.wechatmagician.spellbook.interfaces](https://github.com/Gh0u1L5/WechatSpellbook/tree/master/src/main/kotlin/com/gh0u1l5/wechatmagician/spellbook/interfaces)之中一个或多个接口。