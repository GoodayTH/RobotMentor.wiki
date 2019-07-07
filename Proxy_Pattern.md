### 정의

> 대리자로써 일을 맡기면 그 일을 처리하고 완료되면 그 결과를 알려주는 패턴

---

### 예시로 설명

![이미지1](Proxy_Pattern_image1.jpg)<br>

```c
// Main
int _tmain(int argc, _TCHAR* argv[])
{
    Image* pImage = new ProxyImage(_T("Image.png"));

    // 하고 싶은게 한 번 메모리에 로드 되면 다음부터는 그냥 불러서 쓰고 싶음
    pImage->ShowImage();    // 로딩 및 출력

    // 여기는 그냥 불러 쓰는 부분.
    pImage->ShowImage();    // 캐싱 출력
    pImage->ShowImage();    // 캐싱 출력
    delete pImage;
 
    return 0;
}
```

```c
// Subject 인터페이스
class Image
{
public:
    virtual void ShowImage() = 0;
};
```

```c
// RealSubject 상속 클래스
class RealImage : public Image
{
public:
    RealImage(const TCHAR* name) : mFile(name) {}
 
public:
    void LoadImage() { wcout << "disk from loading file : " << mFile.c_str() << endl; }
    void ShowImage() { wcout << "show image : " << mFile.c_str() << endl; }
 
private:
    tstring mFile;
};
 
//------------------------------------------------------------------
// Proxy 상속 클래스
class ProxyImage : public Image
{
public:
    ProxyImage(const TCHAR* name) : mFile(name), mImage(NULL) {}
    ~ProxyImage() { if (mImage) delete mImage; }
 
public:
    void ShowImage() 
    {
        if (!mImage)
        {
            mImage = new RealImage(mFile.c_str());
            mImage->LoadImage();
        }
 
        mImage->ShowImage();
    }
 
private:
    RealImage* mImage;
    tstring mFile;
};
```

---

### 참고사이트

* [참고사이트](http://copynull.tistory.com/133?category=139133)