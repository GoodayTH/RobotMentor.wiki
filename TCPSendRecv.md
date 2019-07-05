TCPSendRecv
===

## Little and Big Endian 알기

### Little Endian

Intel CPU 계열에서 사용됨

데이터 : 0x01 02 03 04 라면

메모리 : 04 03 02 01 으로 저장이된다.

한 마디로 

 주소 3번 | 주소 2번 | 주소 1번 | 주소 0번 |<br>
 04 | 03 | 02 | 01<br>

![이미지](TCPSendRecv_image3.png)<br>

---

### Big Endian

Network에서 사용되는 엔디언

데이터 : 0x01 02 03 04

메모리 : 01 02 03 04

 주소 0번 | 주소 1번 | 주소 2번 | 주소 3번 |<br>
 01 | 02 | 03 | 04<br>

![이미지](TCPSendRecv_image3.png)<br>

---

`Example2 만 보면됨.`

### Example

App1.

데이터 : 0x01 02 03 04

메모리 : 04 03 02 01

<네트워크로 송신>

Net.

01 02 03 04

<네트워크로 송신>

App2.

주소값 04 | 주소값 03 | 주소값 02 | 주소값 01<br>
메모리 : 01 02 03 04 `(이렇게 읽어오는 이유? Net.은 Big Endian 04 -> 03 -> 02 -> 01 순으로 보내고 App2는 Little Endian으로 주소값 01 -> 02 -> 03 -> 04 순으로 저장된다.)`

데이터 : 04 03 02 01

---

### Example2 - 데이터가 뒤집혀 들어오게 된다 / 어떻게 해야하나??

해결방법이 어려개임 아는한 모두 설명

App1.

데이터 : 0x12 34 56 78

<메모리 스왑> `(메모리를 스왑하는 이유는 여러가지가 있겠지만 네트워크에서 보기 좋게(원하는 메모리형태로) 하기 위해서가 가장크다.)`

![이미지](TCPSendRecv_image4.png)<br>

메모리 : 78 56 34 12

<네트워크로 송신>

Net.

12 34 56 78

![이미지](TCPSendRecv_image5.png)<br>

<네트워크로 송신>

App2.

`App2에서 수신하는 방법이 두 가지이다.`

`방법1 - memcpy`

메모리 : 04 03 02 01

데이터 : 01 02 03 04

![이미지](TCPSendRecv_image6.png)<br>


App2.



---

![이미지](TCPSendRecv_image1.png)<br>

와이어 샤크에서 TCP 통신을찍어본 그림

보내는 쪽에서는 어떻게 보냈는지 확인해보자.

---

## Sender

![이미지](TCPSendRecv_image2.png)<br>

```c

_message.RBitResultReportSwap.nresult = 1;

_message.RBitResultReportSwap.MessageHeader.uiMsgID = 0x03002010;
_message.RBitResultReportSwap.MessageHeader.uiMsgCount = 0;
_message.RBitResultReportSwap.MessageHeader.uiMsgLength = sizeof(_message.RBitResultReportSwap) - sizeof(_message.RBitResultReportSwap.MessageHeader);

_message.RBitResultReportSwap.MessageHeader.uiMsgCount = _message.SWap32(_message.RBitResultReportSwap.MessageHeader.uiMsgCount);
_message.RBitResultReportSwap.MessageHeader.uiMsgLength = _message.SWap32(_message.RBitResultReportSwap.MessageHeader.uiMsgLength);
_message.RBitResultReportSwap.nresult = _message.SWap32(_message.RBitResultReportSwap.nresult);


write(sockfd,(char *)&_message.RBitResultReportSwap,sizeof(_message.RBitResultReportSwap));

```

---

## (참고) 8bit / 1byte / 64bytes

0xff ff ff ff 는 몇 바이트일까?

8bit가 1byte임을 안다

f = 1111 = 4bits이고

ff = 1111 1111 = 8bits = 1bytes이다.

따라서

0xff ff ff ff = 4bytes이다.

---

## (참고) 바이트 스위칭


```c

#define CH_2BYTE(type)		SwapTwoByte((unsigned char *)&type, (unsigned char *)&type)        
#define CH_4BYTE(type)		SwapFourByte((unsigned char *)&type, (unsigned char *)&type)       
#define CH_8BYTE(type)		SwapEightByte((unsigned char *)&type, (unsigned char *)&type)  

```

```c

template <class type> 
void	SwapThreeByte(type *source, type *dest)                              
{                                                                            
	unsigned char temp[3];                                                             
	temp[0] = source[2];                                                       
	temp[1] = source[1];                                                       
	temp[2] = source[0];                                                       
	memcpy(dest, temp, 3);                                                     
}        
template <class type> 
void	SwapTwoByte(type *source, type *dest)                                
{                                                                            
	unsigned char temp[2];                                                             
	temp[0] = source[1];                                                       
	temp[1] = source[0];                                                       
	memcpy(dest, temp, 2);                                                     
}      
template <class type>
void	SwapBytes(type *source, int length)                                   
{                                                                            
	unsigned char temp;                                                                

	for ( int i=0; i<length; i+=2)                                             
	{                                                                          
		temp = source[i];                                                        
		source[i] = source[i+1];                                                 
		source[i+1] = temp;                                                      
	}                                                                          
}        

```