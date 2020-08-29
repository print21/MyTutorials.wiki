事件处理：
1、返回 true：告诉Qt已经处理的这个事件
2、返回 false：Qt会把这个事件传递给它的父窗口部件来处理
3、返回 基类的event（QEvent*）：Qt把这个事件交个它的基类来处理（注意与返回 false 的区别）

事件过滤器：
1、返回 true：告诉Qt已经处理的这个事件
2、放回 false：该函数未处理，交给Qt，Qt将会把这个事件发送给指定的目标对象
3、返回 基类的eventFileter(QObject*, QEvent*) ：Qt把这个事件交个它的基类来处理（有点窗口部件会对它们的子窗口部件经行监控）（注意与返回false的区别）。

给qApp添加事件过滤

Case 1:

`qApp->installEventFilter(a);`

`a->installEventFilter(b);`

那么当有Event到来的时候，是a::eventFilter 还是 b::eventFilter 先收到Event呢？
答案是只有a::eventFilter会收到event

Case 2:

`qApp->installEventFilter(a);`

`qApp->installEventFilter(b); `

那么当有Event到来的时候，是a::eventFilter 还是 b::eventFilter 先收到Event呢？
答案是a::eventFilter会收先手到event，a如果不做处理，b::eventFilter会收到。

Case 3:

`myObject->installEventFilter(a);`

`a->installEventFilter(b);`

那么当有Event到来的时候，是a::eventFilter 还是 b::eventFilter 先收到Event呢？
答案是只有a::eventFilter会收到event

Case4:

`myObject->installEventFilter(a);`

`myObject->installEventFilter(b);`

那么当有Event到来的时候，是a::eventFilter 还是 b::eventFilter 先收到Event呢？
答案是b::eventFilter会收先手到event，ab如果不做处理，ba::eventFilter才会收到。