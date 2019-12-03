```cpp
// Ex 1
#include <iostream>
#include <future>
using namespace std;

void sayHello( ) {
	cout << endl << "Hello Concurrency support library!" << endl;
}

int main ( ) {
	future<void> futureObj = async ( launch::async, sayHello );
	futureObj.wait( );

	return 0;
}
```

```cpp
// Ex 2
#include <iostream>
#include <future>
using namespace std;

void sayHello( promise<string> promise_ ) {
	promise_.set_value ( "Hello Concurrency support library!" );
}

int main ( ) {
	promise<string> promiseObj;

	future<string> futureObj = promiseObj.get_future( );
	async ( launch::async, sayHello, move( promiseObj ) );
	cout << futureObj.get( ) << endl;

	return 0;
}
```