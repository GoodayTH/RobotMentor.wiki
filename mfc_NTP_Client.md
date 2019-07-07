[GitLab](https://gitlab.com/taehyeongkim77/mfc_ntp_client)을 참조하자

```c

#include "Sntp.h"

int TimeSync(TCHAR *pszServer = NULL)
{
	WSADATA wsaData;
	CSNTPClient sntp;
	NtpServerResponse response;
	CString strUrl;

	do 
	{
		if (WSAStartup(MAKEWORD(2,2), &wsaData) != 0) 
			break;

		if(pszServer)
			strUrl = pszServer;
		else
			strUrl = _T("time.kriss.re.kr");	// 한국표준과학연구원 타임서버,  접속 원활치 않음

		if(!sntp.GetServerTime(strUrl, response)) // 서버 시간 가져오기
		{
			strUrl = _T("time2.kriss.re.kr"); // 한국표준과학연구원 타임서버2
			if(!sntp.GetServerTime(strUrl, response))
				break;
		}

		//시스템 시간을 서버 시간 차이를 더해서 동기화 시킨다.
		CNtpTime newTime(CNtpTime::GetCurrentTime() + response.m_LocalClockOffset); 

		if(!sntp.SetClientTime(newTime))
			break;

	} while(0);

	WSACleanup();

	return 0;
}


TimeSync(_T("zero.bora.net"));

```

---

[참고사이트](https://m.blog.naver.com/PostView.nhn?blogId=dks444&logNo=90192524058&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F)