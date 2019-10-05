> 간단하기에 코드로 설명
>
> 싱글턴을 만드는 부분보다, [사용부분](#사용하기)을 위주로 보자

> 참고로 여기서 사운드 엔진을 예제로 든 이유는 사운드, 그래픽과 같이 HW를 직접 제어하는 엔진의 경우 인스턴스를 하나만 받는 것을 추천한다.
>
> HW를 제어하는 핸들을 여러개 생성할 경우 어떤 에러를 발생시킬지 모른다.

```c
// SoundEngine_Singleton.h
#pragma once

#include "fmod.hpp"
#include <iostream>
#include <map>
#include <string>

namespace jm
{
	//Note: This example implementation of sound engine is inefficient.
	class SoundEngine_Singleton
	{
	private:
		FMOD::System  *system = nullptr;
		//FMOD::Channel *channel = nullptr;
		std::map<std::string, FMOD::Sound*> sound_map;
		std::map<FMOD::Sound*, FMOD::Channel*> channel_map;// not efficient
		
		FMOD_RESULT   result;
		unsigned int  version;
		void          *extradriverdata = nullptr;

		static SoundEngine_Singleton * instance;
        // static으로 선언되어 단 하나만 생성 가능하다.

	public:
		static SoundEngine_Singleton * getInstance();

	private:
        // 생성자가 private이기에 본인만 선언이 가능하다.
		SoundEngine_Singleton()
		{
			using namespace std;

			result = FMOD::System_Create(&system);
			if (result != FMOD_OK) {
				cout << "FMOD::System_Create() fail" << endl;
				exit(-1);
			}

			result = system->getVersion(&version);
			if (result != FMOD_OK) {
				cout << "getVersion() fail" << endl;
				exit(-1);
			}
			else printf("FMOD version %08x\n", version);

			result = system->init(32, FMOD_INIT_NORMAL, extradriverdata);
			if (result != FMOD_OK) {
				cout << "system->init() fail" << endl;
				exit(-1);
			}
		}

	public:
		~SoundEngine_Singleton()
		{
			system->release();
		}

		void createSound(const std::string & filename, const std::string & sound_name, const bool & use_loop)
		{
			sound_map[sound_name] = nullptr;

			auto & sound_ptr = sound_map[sound_name];

			const int loop_flag = use_loop ? FMOD_LOOP_NORMAL : FMOD_LOOP_OFF;

			result = system->createSound(filename.c_str(), loop_flag, 0, &sound_ptr);
			
			if (result != FMOD_OK) {
				std::cout << "system->createSound() fail" << std::endl;
				exit(-1);
			}
		}

		void playSound(const std::string & sound_name)
		{
			if (sound_map.count(sound_name) <= 0) {
				std::cout << sound_name << " isn't initialized." << std::endl;
				exit(-1);
			}

			const auto & sound_ptr = sound_map[sound_name];
			auto & channel_ptr = channel_map[sound_ptr];

			bool is_playing = false;
			result = channel_ptr->isPlaying(&is_playing);

			if (is_playing) return; // don't play if this is already playing

			result = system->playSound(sound_ptr, 0, false, &channel_ptr);

			if (result != FMOD_OK) {
				std::cout << "system->playSound() fail" << std::endl;
				exit(-1);
			}
		}

		void stopSound(const std::string & sound_name)
		{
			if (sound_map.count(sound_name) <= 0) {
				std::cout << sound_name << " isn't initialized." << std::endl;
				exit(-1);
			}

			const auto & sound_ptr = sound_map[sound_name];
			auto & channel_ptr = channel_map[sound_ptr];

			bool is_playing = false;
			result = channel_ptr->isPlaying(&is_playing);

			if (is_playing == false) return; // don't stop playing if this is not playing

			result = channel_ptr->stop();

			if (result != FMOD_OK) {
				std::cout << "system->playSound() fail" << std::endl;
				exit(-1);
			}
		}
	};
}
```

```c
#include "SoundEngine_Singleton.h"

namespace jm
{
	SoundEngine_Singleton * SoundEngine_Singleton::instance = nullptr;

	SoundEngine_Singleton * SoundEngine_Singleton::getInstance()
	{
		if (instance == nullptr)
		{
			instance = new SoundEngine_Singleton();
		}

		return instance;
	}
}
```

---

### 사용하기

```c
#pragma once

#include "Game2D.h"
#include "SoundEngine_Singleton.h"

namespace jm
{
	class MyBullet
	{
	public:
		vec2 center = vec2(0.0f, 0.0f);
		vec2 velocity = vec2(0.0f, 0.0f);

		MyBullet()
		{
			SoundEngine_Singleton::getInstance()->playSound("missile");
		}

		~MyBullet()
		{
			SoundEngine_Singleton::getInstance()->stopSound("missile");
		}
```

> ???? 이게 가능해 ????

>  (::)Scope Operator 를 잘 몰라서 그렇다!
>
>  Scope Operator의 경우 class, namespace 에 접근이 가능하게 해준다.
>
> class::Fn이 가능하다는 말
