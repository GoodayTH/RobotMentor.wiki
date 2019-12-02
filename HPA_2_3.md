```cpp
#include "Thread.h"

int main ( ) {

	Thread producer( ThreadType::PRODUCER );
	Thread consumer( ThreadType::CONSUMER );

	producer.start();
	consumer.start();

	producer.join();
	consumer.join();

	return 0;
}
```

```cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <condition_variable>
#include <queue>
#include <string>

using namespace std;

enum ThreadType {
	PRODUCER,
	CONSUMER
};

class Thread {
private:
			static mutex locker;
			static condition_variable untilReady;
			static bool ready;
			static queue<int> appQueue;
			thread *pThread;
			ThreadType threadType;
			bool stopped;
			string name;

	void run();
public:
			Thread(ThreadType typeOfThread);
			~Thread();
			void start();
			void stop();
			void join();
			void detach();
};
```

```cpp
#include "Thread.h"

mutex Thread::locker;
condition_variable Thread::untilReady;
bool Thread::ready = false;
queue<int> Thread::appQueue;

Thread::Thread( ThreadType typeOfThread ) {
	pThread = NULL;
	stopped = false;
	threadType = typeOfThread;
	(CONSUMER == typeOfThread) ? name = "CONSUMER" : name = "PRODUCER";
}

Thread::~Thread( ) {
	delete pThread;
	pThread = NULL;
}

void Thread::run() {
	int count = 0;
	int data = 0;
	while ( 1 ) {
		switch ( threadType ) {
		case CONSUMER:
		{

			cout << name << " waiting to acquire mutex ..." << endl;

			unique_lock<mutex> uniqueLocker( locker );

			cout << name << " acquired mutex ..." << endl;
			cout << name << " waiting for conditional variable signal..." << endl;

			untilReady.wait ( uniqueLocker, [] { return ready; } );
			cout << name << " received conditional variable signal ..." << endl;

			data = appQueue.front( ) ;
			cout << name << " received data " << data << endl;

			appQueue.pop( );
			ready = false;
		}
			cout << name << " released mutex ..." << endl;
		break;

		case PRODUCER:
		{
			cout << name << " waiting to acquire mutex ..." << endl;

			unique_lock<mutex> uniqueLocker( locker );
			cout << name << " acquired mutex ..." << endl;

			if ( 32000 == count ) count = 0;
			appQueue.push ( ++ count );

			ready = true;

			uniqueLocker.unlock();
			cout << name << " released mutex ..." << endl;

			untilReady.notify_one();
			cout << name << " notified conditional signal ..." << endl;
		}
		break;
	}
	}
}

void Thread::start( ) {
	pThread = new thread ( &Thread::run, this );
}

void Thread::stop( ) {
	stopped = true;
}

void Thread::join( ) {
	pThread->join( );
}

void Thread::detach( ) {
	pThread->detach( );
}
```

