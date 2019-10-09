### 목차

* [(Factory Method) 한 점을 받는 오브젝트를 구현해보자.](#(Factory-Method)-한-점을-받는-오브젝트를-구현해보자.)
* [(Factory Method) 전체코드](#(Factory-Method)-전체코드)
* [Factory 구현 전체코드](#Factory-구현-전체코드)

---

### (Factory Method) 한 점을 받는 오브젝트를 구현해보자.

> cartesian, polar로 점을 받을 수 있다고 생각하면 생성자를 어떻게 만들어야할까?

```c
enum class PointType
{
    cartesian,
    polar
};

struct Point 
{
    //Point(float x, float y) : x(x), y(y) {}

    // param a this is either x or rho
    // param b this is either y or theta
    // param type 
    Point(float a, float b, PointType type = PointType::cartesian)
    {
        if(type == PointType::cartesian)
        {
            x = a;
            y = b;
        } else {
            x = a * cos(b);
            y = a * sin(b);
        }
    }

    float x, y;
};

int main()
{
    return 0;
}
```

> 흠... 이게 과연 최선인가? 생성자에 매번  cartesian, polar쓸지 적어주는게 최선인가?

---

### (Factory Method) 전체코드

> 이런 코드는 어떨까? 생성자 자체에서  cartesian, polar를 선택하게 해보자.

```c
#define _USE_MATH_DEFINES
#include <cmath>
#include <iostream>

enum class PointType
{
  cartesian,
  polar
};

class Point
{
  /*Point(float a, float b, PointType type = PointType::cartesian)
  {
  if (type == PointType::cartesian)
  {
  x = a; b = y;
  }
  else
  {
  x = a*cos(b);
  y = a*sin(b);
  }
  }*/


  Point(const float x, const float y)
    : x{x},
      y{y}
  {
  }

public:
  float x, y;


  friend std::ostream& operator<<(std::ostream& os, const Point& obj)
  {
    return os
      << "x: " << obj.x
      << " y: " << obj.y;
  }

  static Point NewCartesian(float x, float y)
  {
    return{ x,y };
  }
  static Point NewPolar(float r, float theta)
  {
    return{ r*cos(theta), r*sin(theta) };
  }
};

int main_z()
{
  // will not work
  //Point p{ 1,2 };

  auto p = Point::NewPolar(5, M_PI_4);
  std::cout << p << std::endl;

  getchar();
  return 0;
}
```

---

### Factory 구현 전체코드

> Method보다 이런방식을 선호한다.

```c
#include <cmath>

enum class PointType
{
  cartesian,
  polar
};

class Point
{
  /*Point(float a, float b, PointType type = PointType::cartesian)
  {
    if (type == PointType::cartesian)
    {
      x = a; b = y;
    } 
    else
    {
      x = a*cos(b);
      y = a*sin(b);
    }
  }*/

  // use a factory method
  Point(float x, float y) : x(x), y(y){}
public:
  float x, y;

  friend class PointFactory;
};

class PointFactory
{
  static Point NewCartesian(float x, float y)
  {
    return Point{ x,y };
  }

  static Point NewPolar(float r, float theta)
  {
    return Point{ r*cos(theta), r*sin(theta) };
  }
};

int main()
{
    auto p = PointFacory::NewPolar(5, M_PI_4);
    cout << p << endl;

    return 0;
}
```

---

### Inner Factory

```c

```