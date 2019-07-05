Cpp_makecsv
===

### Linux make csv

```c
#include <iostream>
#include <fstream>

int main()
{
    std::ofstream myfile;
    myfile.open("test.csv");

    myfile << "테스트, 데이터, 인풋, \n";
    myfile << "1, 2, 3, \n";

    myfile.close();
    return 0;
}
```

### Windows make csv

> 빌드안될 시 전처리기에 _CRT_SECURE_NO_WARNINGS 추가

```c
#include <stdio.h>

int main()
{
    std::cout << "Hello World!\n"; 

	FILE* fp = fopen("test.csv", "w+");

	fprintf(fp, "테스트, 데이터, 인풋, \n");
	fprintf(fp, "1, 2, 3.0, \n");

	fclose(fp);
}
```

---

### 참고사이트

* [리눅스 csv](https://stackoverflow.com/questions/25201131/writing-csv-files-from-c)