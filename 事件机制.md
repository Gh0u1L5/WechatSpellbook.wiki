在[快速上手](https://github.com/Gh0u1L5/WechatSpellbook/wiki/快速上手)的最后两节，我们演示了如何创建简单的Plugin并将它添加到Spellbook引擎中。接下来让我们初步讲解一下Spellbook中两种基本的事件机制： Plugin与Hooker。

## Xposed的事件机制
在正式开始之前，先为不了解Xposed的读者简单讲解一下Xposed。这是之后所有内容的基础，已经了解Xposed的读者可以直接跳过。

Xposed作为一款久负盛名的DIY框架，其主要功能就是让使用者能够篡改任意一款Java应用的内部逻辑。具体来说，它能够劫持任意一个Java函数，注入你想注入的Java代码，随意篡改参数、返回值或者直接跳过执行。

让我们用Xposed最常用的劫持方式[findAndHookMethod](https://api.xposed.info/reference/de/robv/android/xposed/XposedHelpers.html#findAndHookMethod(java.lang.Class%3C?%3E,%20java.lang.String,%20java.lang.Object...))举个栗子。
``` Kotlin
    findAndHookMethod(
            "org.chromium.chrome.browser.util.UrlUtilities", loader, "isHttpOrHttps", String::class.java,
            object : XC_MethodHook() {
        override fun afterHookedMethod(param: ) {
            val url = param.args[0]
            log("Chrome.UrlUtils.isHttpOrHttps => $url")
        }
    })
```

这段代码的前四个参数都是用来定位到某个具体的方法的，具体来说，就是在UrlUtilities这个类里面寻找一个名叫"isHttpOrHttps"的函数。因为Java语言中存在“函数重载”这个特性，同名的函数可能不止一个，所以又提供了一个```String::class.java```来指明我们要找的函数只有一个参数，其类型为String。

而最后的参数``` object ： XC_MethodHook（） { ... }```就是实际注入的代码了，这个```XC_MethodHook```类提供了两个函数供你填入代码，分别是"beforeHookedMethod"和"afterHookedMethod"，其字面意义就是”在目标函数调用前执行的代码“和”在目标函数调用后执行的代码“。

这两个回调函数都只有一个参数，类型为[MethodHookParam](https://api.xposed.info/reference/de/robv/android/xposed/XC_MethodHook.MethodHookParam.html)。这个MethodHookParam的成员变量名(如args, thisObject)和方法名（如setResult/getResult）非常直白，基本是一看就懂的，就不多做赘述了。

## Spellbook的事件机制
正如前面所讲的，Xposed所提供的接口，是一套非常泛用，但是使用起来不太友好的接口。用户需要自己去确认参数在args数组里的位置、不停地写代码完成this对象、参数、返回值等各个变量的类型转换。想要为类似微信的大型应用写Xposed插件的话，就需要先花大量的时间逆向或者查阅不知道什么年代的过时资料，然后摸着石头过河去调用Xposed接口实现各种功能。

因此，Spellbook首要想解决的，就是封装出一套简单好用的接口，让开发者能够轻松地基于事件驱动的模型来开发自己的微信插件，这也就是Plugin机制的初衷。每一个Plugin要实现[com.gh0u1l5.wechatmagician.spellbook.interfaces](https://github.com/Gh0u1L5/WechatSpellbook/tree/master/src/main/kotlin/com/gh0u1l5/wechatmagician/spellbook/interfaces)之中的一个或多个接口，实现了这些接口之后，将其传递给Spellbook的startup函数，就能够

### Plugin机制详解
Plugin，直译就是“插件”，为了避免跟Xposed中的同名概念混淆，文档中所有的“插件”都是指Xposed插件，而英文“Plugin”则特指Spellbook中的Plugin。

在一个插件启动的时候，需要调用Spellbook.startup，向Spellbook注册自己需要使用的所有Plugin与Hooker。

### Hooker机制详解