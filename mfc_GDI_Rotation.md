```c
CPaintDC dc(this);
Graphics ScreenG(dc.GetSafeHdc());
Bitmap *pBitmap;
pBitmap = (Bitmap*)Image::FromFile(가져올JPG경로);
Gdiplus::Matrix matrix;
matrix.RotateAt(원하는 각도(예:235.7), Gdiplus::PointF((float)(pBitmap->GetWidth()/2), (float)(pBitmap->GetHeight()/2)));
                           //해당 이미지의 정중앙을 기준으로 235.7도 돌리라는 얘기입니다. 
                           //참고로 가운데를 기준으로 돌리기 위해서는 이미지의 가로세로 사이즈가 홀수여야 깔끔하게 돌아갈겁니다.
ScreenG.SetTransform(&matrix); //ScreenG를 위에 규칙대로 돌려버렸습니다.
ScreenG.DrawImage(pBitmap, 0, 0); //이미 돌아간 ScreenG에 pBitmap 이미지를 그려줍니다. 알아서 같이 돌아가게됩니다.
delete pBitmap;
```

> Roation시 Matrix 중복해서 사용하면 안됨
>
> Rotation이후 Matrix 리셋해줘야함 이후에 영향을 줌

* [참고사이트](https://redstory2010.tistory.com/157)