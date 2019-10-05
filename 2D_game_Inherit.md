> yellow triangle, red circle, blue box 을 그리기 위해서
>
> 아래와 같이 매번 함수를 호출하는 것이 번거롭다.

```c
namespace jm
{
	class Example : public Game2D
	{
	public:
		Example()
			: Game2D()
		{}

		void update() override
		{
			// yellow triangle
			beginTransformation();
			{
				translate(vec2{ -0.5f, -0.05f });
				drawFilledTriangle(Colors::yellow, 0.3f);
			}
			endTransformation();

			// red circle
			beginTransformation();
			{
				drawFilledCircle(Colors::red, 0.15f);
			}
			endTransformation();

			// blue box
			beginTransformation();
			{
				translate(vec2{ 0.5f, 0.0f });
				drawFilledBox(Colors::blue, 0.25f, 0.3f);
			}
			endTransformation();
		}
	};
}
```

---

> 다음과 같이 클래스화 한다.

```c
#include "Triangel.h"

namespace jm
{
	class Example : public Game2D
	{
	public:
		Example()
			: Game2D()
		{}

		void update() override
		{
            Triangel my_tri;
            my_tri.draw();

            Circle my_cir;
            my_cir.draw();

            bluebox my_bb;
            my_bb.draw();
```

```c
// Triangel.h
#pragma once
#include "Game2D.h"

namespace jm
{
    class Triangel
    {
    public:
        void draw()
        {
            beginTransformation();
			{
				translate(vec2{ -0.5f, -0.05f });
				drawFilledTriangle(Colors::yellow, 0.3f);
			}
			endTransformation();
        }
    };
}
```

```c
// Circle.h
namespace jm
{
    class Circle
    {
    public:
        void draw()
        {
            beginTransformation();
			{
				drawFilledCircle(Colors::red, 0.15f);
			}
			endTransformation();
        }
    };
}
```

```c
// bluebox.h
namespace jm
{
    class bluebox
    {
    public:
        void draw()
        {
            beginTransformation();
			{
				translate(vec2{ 0.5f, 0.0f });
				drawFilledBox(Colors::blue, 0.25f, 0.3f);
			}
			endTransformation();
        }
    };
}
```

> 매번반복되는 beginTransformation();, endTransformation();의 중복을 피하고 싶다.

---

```c
namespace jm
{
    class GeometricObject
    {
        virtual void drawGeometry() const = 0;

		void draw()
		{
			beginTransformation();
			{
				translate(pos);
				drawGeometry();
			}
			endTransformation();
		}
    };
}
```

```c
// Triangel.h
#pragma once
#include "GeometricObject"
#include "Game2D.h"

namespace jm
{
    class Triangel : public GeometricObject
    {
    public:
        void drawGeometry() override
        {
            translate(vec2{ -0.5f, -0.05f });
            drawFilledTriangle(Colors::yellow, 0.3f);
        }
    };
}
```

> 이런식으로 공통된 부분을 하나로 모을 수 있다.

---

> 마지막으로 한 가지 더 생각해 봐야할 점...
>
> 매번 #include "class.h"를 해야하나?
>
> -> Factory Pattern으로 해결이 가능하다.

---

### 다형성을 추가

```c
namespace jm
{
	class Example : public Game2D
	{
	public:
		std::vector<std::unique_ptr<GeometricObject>> my_objs;

		Example()
			: Game2D()
		{
			my_objs.push_back(std::make_unique<Triangle>(Colors::gold, vec2{ -0.5f, 0.2f }, 0.25f));
			my_objs.push_back(std::make_unique<Circle>(Colors::olive, vec2{ 0.1f, 0.1f }, 0.2f));
			my_objs.push_back(std::make_unique<Box>(Colors::blue, vec2{ 0.0f, 0.5f }, 0.15f, 0.25f));
		}

		~Example()
		{
			//delete is unnecessary with shared_ptr
			//for (const auto & obj : my_objs)
			//	delete obj;
		}

		void update() override
		{
			for (const auto & obj : my_objs)
				obj->draw();
		}
	};
}
```