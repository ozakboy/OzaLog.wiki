如何使用 ozakboy.NLOG 附帶的 ErrorMessageException 錯誤方法

來快速寫入專屬錯誤訊息

只要`using ozakboy.NLOG;`即可

使用的方式

```csharp
try
{
    throw new ErrorMessageException("發生錯誤");
}
catch (ErrorMessageException ex)
{
    LOG.Warn_Log(ex);
}
```

LOG訊息呈現

`
15:28:04[1] 
發生錯誤
   at Program.<Main>$(String[] args) in C:\Users\WIN\source\repos\Ozakboy\ozakboy.NLOG\ozakboy.NLOG\ozakboy.NLOG.Test\Program.cs:line 28
`