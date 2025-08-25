# `COM` class
Provides COM (Component-Object Model) methods from `Ole32.dll`.

## Functions
- `HRESULT CoInitializeEx(CoInit)` (wraps [`CoInitializeEx`](https://learn.microsoft.com/en-us/windows/win32/api/combaseapi/nf-combaseapi-coinitializeex))
- `void CoUninitialize()` (wraps [`CoUninitialize`](https://learn.microsoft.com/en-us/windows/win32/api/combaseapi/nf-combaseapi-couninitialize))

## Enums
- `CoInit`