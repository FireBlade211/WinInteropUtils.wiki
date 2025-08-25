# `User32` class
Declares P/Invoke functions from `User32.dll`.

## Functions
- `nint SetWindowLongPtr(nint, int, nint)` (wraps [`SetWindowLongPtrW`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setwindowlongptrw))
- `nint GetWindowLongPtr(nint, int)` (wraps [`GetWindowLongPtrW`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getwindowlongptrw))
- `nint SendMessage(nint, uint, nuint, nint)` (wraps [`SendMessage`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendmessage))
- `bool IsGUIThread(bool = false)` (wraps [`IsGUIThread`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-isguithread))
- `TitleBarInfo? GetTitleBarInfo(nint)` (wraps [`GetTitleBarInfo`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-gettitlebarinfo))
- `nint? GetWindowAtPoint(Point)` (wraps [`WindowFromPoint`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-windowfrompoint))
- `WindowState GetWindowState(nint)` (wraps [`IsZoomed`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-iszoomed), [`IsIconic`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-isiconic), and [`IsWindowVisible`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-iswindowvisible))