### 목차

* [Ver.1](#Ver.1)
* [Ver.2](#Ver.2)

---

### Ver.1

```cpp
#include <iostream>
#include <thread>
#include <mutex>
#include "Account.h"
using namespace std;

enum ThreadType {
	DEPOSITOR,
	WITHDRAWER
};

mutex locker;

Account account(5000.00);

void threadProc ( ThreadType typeOfThread ) {

	while ( 1 ) {
	switch ( typeOfThread ) {
		case DEPOSITOR: {

			locker.lock();

			cout << "Depositor: Current Balance is  "
			     << account.getBalance() << endl;

			account.deposit( 2000.00 );

			cout << "Depositor: Account balance after deposit is "
			     << account.getBalance() << endl;

			locker.unlock();
			this_thread::sleep_for( 1s );
}
break;

		case WITHDRAWER: {

			locker.lock();

			cout << "Withdrawer: Current balance is "
			     << account.getBalance() << endl;

			account.withdraw( 1000.00 );
			
			cout << "Withdrawer: Account balance after withdrawing is "
			     << account.getBalance() << endl;

			locker.unlock();
			this_thread::sleep_for( 1s );
		}
		break;
	}
	}
}

int main( ) {
	thread depositor ( threadProc, ThreadType::DEPOSITOR );
	thread withdrawer ( threadProc, ThreadType::WITHDRAWER );

	depositor.join();
	withdrawer.join();

	return 0;
}
```

```cpp
#include <iostream>
using namespace std;

class Account {
private:
			double balance;
public:
			Account( double balance );
			double getBalance();
			void deposit(double amount);
			void withdraw(double amount);
};
```

```cpp
#include "Account.h"

Account::Account(double balance) {
	this->balance = balance;
}

double Account::getBalance() {
	return balance;
}

void Account::withdraw(double amount) {
	if ( balance < amount ) {
		cout << "Insufficient balance, withdraw denied." << endl;
		return;
	}

	balance = balance - amount;
}

void Account::deposit(double amount) {
	balance = balance + amount;
}
```

```s
$ g++-7 Account.cpp main.cpp -std=c++17 -lpthread
```

---

### Ver.2

```cpp
#include "Account.h"
#include "Thread.h"

int main( ) {

	Account account(5000.00);

	Thread depositor ( &account, ThreadType::DEPOSITOR );
	Thread withdrawer ( &account, ThreadType::WITHDRAWER );

	depositor.start();
	withdrawer.start();

	depositor.join();
	withdrawer.join();

	return 0;
}
```

```cpp
#ifndef __THREAD_H
#define __THREAD_H

#include <iostream>
#include <thread>
#include <mutex>
using namespace std;
#include "Account.h"

enum ThreadType {
   DEPOSITOR,
   WITHDRAWER
};

class Thread {
private:
      thread *pThread;
      Account *pAccount;
      static mutex locker;
      ThreadType threadType;
      bool stopped;
      void run();
public:
      Thread(Account *pAccount, ThreadType typeOfThread);
      ~Thread();
      void start();
      void stop();
      void join();
      void detach();
};

#endif
```

```cpp
#include "Thread.h"

mutex Thread::locker;

Thread::Thread(Account *pAccount, ThreadType typeOfThread) {
	this->pAccount = pAccount;
	pThread = NULL;
	stopped = false;
	threadType = typeOfThread;
}

Thread::~Thread() {
	delete pThread;
	pThread = NULL;
}

void Thread::run() {
  while(1) {
	switch ( threadType ) {
		case DEPOSITOR:
			locker.lock();

			cout << "Depositor: Current Balance is "
			<< pAccount->getBalance() << endl;

			pAccount->deposit(2000.00);

			cout << "Depositor: Account balance after deposit is "
			<< pAccount->getBalance() << endl;

			locker.unlock();

			this_thread::sleep_for(1s);
			break;

		case WITHDRAWER:
			locker.lock();

			cout << "Withdrawer: Current balance is "
			<< pAccount->getBalance() << endl;

			pAccount->withdraw(1000.00);

			cout << "Withdrawer: Account balance after withdrawing is "
			<< pAccount->getBalance() << endl;

			locker.unlock();

			this_thread::sleep_for(1s);
			break;
	}
    }
}

void Thread::start() {
	pThread = new thread( &Thread::run, this );
}

void Thread::stop() {
	stopped = true;
}

void Thread::join() {
	pThread->join();
}

void Thread::detach() {
	pThread->detach();
}
```

```cpp
#ifndef __ACCOUNT_H
#define __ACCOUNT_H

#include <iostream>
using namespace std;

class Account {
private:
	double balance;
public:
	Account( double balance );
	double getBalance();
	void deposit(double amount);
	void withdraw(double amount);
};

#endif
```

```cpp
#include "Account.h"

Account::Account(double balance) {
	this->balance = balance;
}

double Account::getBalance() {
	return balance;
}

void Account::withdraw(double amount) {
	if ( balance < amount ) {
		cout << "Insufficient balance, withdraw denied." << endl;
		return;
	}

	balance = balance - amount;
}

void Account::deposit(double amount) {
	balance = balance + amount;
}
```