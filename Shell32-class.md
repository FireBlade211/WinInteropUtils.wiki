# `Shell32` class
Declares P/Invoke functions from `Shell32.dll`.

## Functions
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

## Structs and enums
- `SHFILEINFO` struct
- `SHGetFileInfoFlags` enumeration

## Constants
- `MAX_PATH` = `260`