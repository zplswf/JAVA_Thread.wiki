Thread类有一些保存信息的属性,这些属性可以用来标识线程，显示线程的状态或者控制线程的优先级<br/>
ID:保存了线程的唯一标识符<br/>
Name:保存了线程的名称<br/>
Priority:保存了线程对象的优先级,线程的优先级是从1到10，其中1是最低的优先级，10是最高的优先级。`**不推荐修改线程的优先级**`<br/>
Status:保存了线程的状态，在Java中,线程的状态有6中：new、runnable、blocked、waiting、time waiting或者terminated


如果设置setPriority()方法设置优先级不是从1到10的这个范围的值,运行是就会抛出IllegalArgumentException异常

线程的中断：


