Welcome to the WebViewGadget wiki!

The WebViewGadget is based on the WebView control of the Edge browser from Microsoft and allows PureBasic programmers to display modern web pages in their applications.

``` 
WebViewGadget(ID, X, Y, Width, Height, ParentWindowID)
  
FreeWebViewGadget(ID)

WebViewGadgetSetSource(ID, Source.p-Unicode)

WebViewGadgetNavigateToString(ID, HTML.p-Unicode)

WebViewGadgetResize(ID, X, Y, Width, Height)

WebViewGadgetExecuteScriptAsync(ID, Script.p-Unicode)

WebViewGadgetBindWebMessageReceivedEvent(ID, PBProcedureHandle, PID)

WebViewGadgetGetLastError()
  
WebViewGadgetSetUserDataFolder(NewUserDataFolder.p-Unicode)
  
WebViewGadgetIsBusy(ID)
  
WebViewGadgetIsSuccess(ID)

WebViewGadgetWebErrorStatus(ID)

WebViewGadgetGetContent(ID, PBProcedureHandle, PID)

WebViewGadgetExecuteScriptAsyncWithResult(ID, Script.p-Unicode, PBProcedureHandle, PID)

WebViewGadgetExecuteScriptAsyncWithResult2(ID, Script.p-Unicode, Result)

WebViewGadgetOpenDevToolsWindow(ID)

WebViewGadgetReload(ID)

WebViewGadgetStop(ID)

WebViewGadgetCanGoBack(ID)

WebViewGadgetGoBack(ID)

WebViewGadgetCanGoForward(ID)

WebViewGadgetGoForward(ID)

WebViewGadgetSetZoomFactor(ID, Zoofactor.d)

WebViewGadgetGetZoomFactor(ID)

WebViewGadgetSetSetting(ID, WebViewGadgetSetting, Value)
```