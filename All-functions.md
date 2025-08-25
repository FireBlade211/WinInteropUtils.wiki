# All functions
This page lists all functions currently wrapped by **WinInteropUtils**.

<!-- Links will be added once the pages are made -->

## Shell32
- `bool ShowPickIconDialog(nint, string, int, out string, out int)` (wraps [`PickIconDlg`](https://learn.microsoft.com/en-us/windows/win32/api/shlobj_core/nf-shlobj_core-pickicondlg))
- `bool ShowPickIconDialog(string, int, out string, out int)` (wraps [`PickIconDlg`](https://learn.microsoft.com/en-us/windows/win32/api/shlobj_core/nf-shlobj_core-pickicondlg))
- `bool ShowPickIconDialog(nint, string, int, out System.Drawing.Icon)` (wraps [`PickIconDlg`](https://learn.microsoft.com/en-us/windows/win32/api/shlobj_core/nf-shlobj_core-pickicondlg))
- `bool ShowPickIconDialog(string, int, out System.Drawing.Icon)` (wraps [`PickIconDlg`](https://learn.microsoft.com/en-us/windows/win32/api/shlobj_core/nf-shlobj_core-pickicondlg))
- `bool ShellAbout(nint, string, string?, Icon? = null)` (wraps [`ShellAboutW`](https://learn.microsoft.com/en-us/windows/win32/api/shellapi/nf-shellapi-shellaboutw))
- `bool ShellAbout(string, string, Icon? = null)` (wraps [`ShellAboutW`](https://learn.microsoft.com/en-us/windows/win32/api/shellapi/nf-shellapi-shellaboutw))
- `bool DestroyIcon(nint)` (wraps [`DestroyIcon`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-destroyicon))
- `WindowsFile? GetFileInfo(string)` (wraps [`SHGetFileInfoW`](https://learn.microsoft.com/en-us/windows/win32/api/shellapi/nf-shellapi-shgetfileinfow))
- `nuint GetFileInfoEx(string, WindowsFileAttributes, SHGetFileInfoFlags, ref SHFILEINFO)` (wraps [`SHGetFileInfoW`](https://learn.microsoft.com/en-us/windows/win32/api/shellapi/nf-shellapi-shgetfileinfow))
- `HRESULT ShowFileProperties(params string[])` (wraps [`SHMultiFileProperties`](https://learn.microsoft.com/en-us/windows/win32/api/shlobj/nf-shlobj-shmultifileproperties))

## COM
- `HRESULT CoInitializeEx(CoInit)` (wraps [`CoInitializeEx`](https://learn.microsoft.com/en-us/windows/win32/api/combaseapi/nf-combaseapi-coinitializeex))
- `void CoUninitialize()` (wraps [`CoUninitialize`](https://learn.microsoft.com/en-us/windows/win32/api/combaseapi/nf-combaseapi-couninitialize))

## User32
- `nint SetWindowLongPtr(nint, int, nint)` (wraps [`SetWindowLongPtrW`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setwindowlongptrw))
- `nint GetWindowLongPtr(nint, int)` (wraps [`GetWindowLongPtrW`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getwindowlongptrw))
- `nint SendMessage(nint, uint, nuint, nint)` (wraps [`SendMessage`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendmessage))
- `bool IsGUIThread(bool = false)` (wraps [`IsGUIThread`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-isguithread))
- `TitleBarInfo? GetTitleBarInfo(nint)` (wraps [`GetTitleBarInfo`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-gettitlebarinfo))
- `nint? GetWindowAtPoint(Point)` (wraps [`WindowFromPoint`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-windowfrompoint))
- `WindowState GetWindowState(nint)` (wraps [`IsZoomed`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-iszoomed), [`IsIconic`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-isiconic), and [`IsWindowVisible`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-iswindowvisible))