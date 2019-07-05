Cpp_MFC_argvargc
===

```c
// argv처리
/*
for(int i = 0; i < __argc; i++)
{
    CString str;
    str.Format(_T("%s"), __argv[i]);
}
*/

if(__argc == 2)
{
    CString strOpt;
    strOpt.Format(_T("%s"), __argv[1]);
    
    if(strncmp(strOpt.GetBuffer(), _T("LEFT"), 4) == 0)
        
    else if(strncmp(strOpt.GetBuffer(), _T("CENTER"), 6) == 0)
        
    else if(strncmp(strOpt.GetBuffer(), _T("BOTTOM"), 6) == 0)
        
    else if(strncmp(strOpt.GetBuffer(), _T("LBOTTOM"), 7) == 0)
        
    else if(strncmp(strOpt.GetBuffer(), _T("RBOTTOM"), 7) == 0)
        
    else if(strncmp(strOpt.GetBuffer(), _T("TOP"), 3) == 0)
        
    else if(strncmp(strOpt.GetBuffer(), _T("RIGHT"), 5) == 0)
        
    else	//Default
        
}
else
{
    // Default
    
}
```


---

