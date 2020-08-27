在QT的QWidgets接口中，有grabShortcut()可以接管快捷键信号，快捷键的响应在event()函数中处理，接受的类型为QEvent::Shortcut的事件。

在QT文档中写对其进行了描述
Adds a shortcut to Qt's shortcut system that watches for the given key sequence in the given context. If the context is Qt::ApplicationShortcut, the shortcut applies to the application as a whole. Otherwise, it is either local to this widget, Qt::WidgetShortcut, or to the window itself, Qt::WindowShortcut.

If the same key sequence has been grabbed by several widgets, when the key sequence occurs a QEvent::Shortcut event is sent to all the widgets to which it applies in a non-deterministic order, but with the ``ambiguous'' flag set to true.

Warning: You should not normally need to use this function; instead create QActions with the shortcut key sequences you require (if you also want equivalent menu options and toolbar buttons), or create QShortcuts if you just need key sequences. Both QAction and QShortcut handle all the event filtering for you, and provide signals which are triggered when the user triggers the key sequence, so are much easier to use than this low-level function.

注意到中间一句说明如果快捷键被多个widgets获取，则事件会发送给所有widgets，但是发送的顺序是无序的(non-deterministic)，所以如果在当前widgets正常响应，需要对其它widgets进行释放(releaseShortcut)。