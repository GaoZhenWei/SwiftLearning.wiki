### 1. Swift中延时调用某个方法
#### Step 1: 使用GCD(Grand Central Dispatch)中的`dispatch_after`封装一个通用的函数：
<pre><code>func delay(delay:Double, closure:()->()) {
    dispatch_after(
        dispatch_time(
            DISPATCH_TIME_NOW,
            Int64(delay * Double(NSEC_PER_SEC))
        ),
        dispatch_get_main_queue(), closure)
}</code></pre>
#### Step 2: 调用的方式如下：
<pre><code>// Delay for 2 seconds, then run the code between the braces.
delay(2) {
   self.checkPassword()
}</code></pre>


### 2. iOS9的 App Transport Security（ATS）
#### 2.1 info.plist中对ATS的设置
![](https://github.com/GaoZhenWei/SwiftLearning/blob/master/images/ATSInfoplist.png?raw=true)
#### 2.2 ATS for all, with some exceptions 
![](https://github.com/GaoZhenWei/SwiftLearning/blob/master/images/ExampleB.png?raw=true)
#### 2.3 ATS disabled, with some exceptions
![](https://github.com/GaoZhenWei/SwiftLearning/blob/master/images/ExampleC.png?raw=true)
#### 2.4 ATS entirely disabled
![](https://github.com/GaoZhenWei/SwiftLearning/blob/master/images/ExampleE.png?raw=true)


### 3. Swift中使用`?`与`!`的区别
* 两者都用于定义一个Optinal类型的变量，即可以设置变量的值为nil
* 使用这两者定义之后，Swift编译器不再强制必须在初始化方法中赋初值了
* 使用`!`定义的变量，在使用时Swift编译器会自动对其拆包得到实际值，无须我们手动去拆包
* 使用`?`定义的变量，在使用时，需要手动去判断是否为nil，有值时需要手动拆包得到实际值，通常使用 `if let`语句
* 当我们能够确定变量在运行期间一直都存在值，那么使用`!`来定义变量，这样就避免了拆包操作，但是万一其值为nil，则会产生Crash
* 当变量的值可能为nil时，需要使用`?`来定义变量