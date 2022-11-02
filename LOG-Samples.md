如何使用 ozakboy.NLOG 來快速建立 LOG.txt 文件

只要`using ozakboy.NLOG;`即可

***

修改預設參數
* SetLogKeepDay
* SetBigFilesByte

`SetLogKeepDay` 

可以設定你檔 txt檔案要留在本地端多久的時間

Log紀錄檔保存天數  預設3天(-3) 

請設定天數為負數

```csharp
LOG.SetLogKeepDay(-7);
```

`SetBigFilesByte`

可以設定你的txt檔案超過多少大小自動分割檔案

主要預防檔案過大反而txt檔案打不開無法確認 LOG的問題

設定預設最大檔案限制

預設最大檔限制 50MB


```csharp
LOG.SetBigFilesByte(50 * 1024 * 1024);
```


***

可以選擇寫入的方法有
* Trace_Log    
* Info_Log
* Debug_Log
* Error_Log
* Warn_Log
* Fatal_Log
* CostomName_Log

建立txt的方式
```csharp
LOG.Trace_Log("LOG_TEST");
LOG.Trace_Log($"LOG_TEST_{123}");
```
系統會自動建立出 Trace_Log.txt 檔

不建立txt的方式
```csharp
LOG.Trace_Log("LOG_TEST",false);
LOG.Trace_Log($"LOG_TEST_{123}",false);
```

自訂意LOG檔案名稱
```csharp
LOG.CostomName_Log("ABC","LOG_TEST",false);
LOG.CostomName_Log("ABC",$"LOG_TEST_{123}",false);
```
系統會自動建立出 ABC_Log.txt 檔

