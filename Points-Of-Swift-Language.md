### 1.Swift中延时调用某个方法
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

![](/Users/gaozhenwei/Downloads/ExampleB.png)