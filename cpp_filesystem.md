cpp_filesystem
===

> 사용법이니 필요하다면 검색해서 사용하자!

* C++17의 새로운 라이브러리
* C++14나 그 전에는 파일 시스템과 다음과 같은 구성요소에 대해 연산을 할 방법이 없었음
    * 경로
    * 일반 파일
    * 디렉터리
* 파일 읽기와 쓰기에 관한 라이브러리가 아님
* 파일 속성 변경, 디렉터리 순회, 파일 복사 등에 관한 라이브러리
* 이 모든 걸 std::fs로 할 수 있음.

#### 파일 시스템 기능?

* 플랫폼 공통적인 방법으로 경로 합치기
* 파일과 디렉터리 복사, 이름 바꾸기, 삭제
* 디렉터리에서 파일, 디렉터리 목록 가져오기
* 파일 권한 읽기 및 설정
* 파일 상태 읽기 및 설정

---

### Example

```c
#include <filesystem>

namespace fs = std::experimental::filesystem::v1;
// 컴파일러에 따라 std::filesystem일 수 있음.

int main() {
    fs::path path1 = "D:\\Lecture";
    fs::path path2 = "examples";
    path /= path2;
    // D:\\Lecture\\examples

    fs::path path3 = "D:\\Lecture";
    fs::path path4 = "exampels";
    path3 += path4;
    // D:\\Lectureexamples

    fs::path path5 = "D:\\Lecture";
    fs::path path6 = "\exampels";
    path5 /= path6;
    // D:\\exampels

    return 0;
}
```

[cppreference](https://en.cppreference.com/w/cpp/filesystem/path/append)에서 다른 예제 참고

---

### 파일 또는 디렉터리 복사

```c
#include <filesystem>

namespace fs = std::experimental::filesystem::v1;

int main() {
    fs::path originalTextPath = "C:\\exampels\\myRank.txt";
    fs::path copiedTextPath = "C:\\exampels\\copiedMyRank.txt";

    fs::path originalDirPath = "C:\\examples\\folder1";
    fs::path copiedDirPath1 = "C:\\examples\\copiedfolder1";
    fs::path copiedDirPath2 = "C:\\examples\\copiedfolder2";

    fs::copy(originalTextPath, copiedTextPath);     
    // 파일 복사
    fs::copy(originalDirPath, copiedDirPath1);     
    // 디렉터리 복사 (비재귀)
    fs::copy(originalDirPath, copiedDirPath2, fs::copy_option::recursive);     
    // 디렉터리 복사 (재귀)

    return 0;
}
```

---

### 이름 바꾸기 및 이동

```c
#include <experimental/filesystem>

namespace fs = std::experimental::filesystem::v1;

int main() {
    fs::path filePath = "C:\\exampels\\myRank.txt";
    fs::path renamedPath = "C:\\exampels\\folder1\\rank.txt";

    fs::rename(filePath, renamedPath);

    return 0;
}
```

* 파일 또는 디렉터리의 이름을 바꾸거나 이동시킨다.

---

### 파일 또는 디렉터리 삭제

```c
#include <experimental/filesystem>

namespace fs = std::experimental::filesystem::v1;

int main() {
    fs::path currentPath = fs::current_path();
    fs::create_directories(currentPath / "data");
    // 프로젝트 폴더에 새 폴더를 만듦
    fs::remove(currentPath / "data");

    return 0;
}
```

---

### 디렉터리 파일 목록 가져오기

```c
#include <experimental/filesystem>

namespace fs = std::experimental::filesystem::v1;

int main() {
    for(auto& path : fs::recursive_directory_iterator("C:\\Lecture\\FilesysystemExample"))
    {
        std::cout << path << std::endl;
    }

    return 0;
}
```

---

### 파일 속성(권한) 읽기

```c
#include <experimental/filesystem>

namespace fs = std::experimental::filesystem::v1;

void PrintPermission(fs::perms permission)
{
    std::cout << ((permission & fs::perms::owner_read) != fs::perms::none ? "r" : "-")
    // ...
    // 많으니 검색해 볼 것
}

int main() {
    fs::path filePath = "C:\\examples\\file.txt";
    PrintPermission(fs::status(filePath).permissions());
}
```