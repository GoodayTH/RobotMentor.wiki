### 예시로 설명

> 파일 시스템을 구성해보자.

```c
int main() {
    Folder * 
    root = new Folder("root"),
    home = new Folder("home"),
    garam = new Folder("garam"),
    picture = new Folder("picture"),
    doc = new Folder("doc"),
    usr = new Folder("usr");

    File *
    track1 = new File("track1"),
    track2 = new File("track2"),
    pic1 = new File("pic1"),
    doc1 = new File("doc1"),
    java = new File("java");

    // 폴더안에 폴더, 파일 넣을 수 있도록 생서하고 싶다.

    root->addComponent(home);
        home->addComponent(garam);
        //이런식으로


}
```

```c
class Component {
public:
    Component(string name) {
        this->name = name;
    }
    string getName() {
        return name;
    }
    void setName(string name) {
        this=>name = name;
    }

private:
    string name;
};
```

```c
class Folder : public Component {
public:
    Folder(string name) : Component(name){}

    List<Component> children;

    bool addComponent(Component component) {
        return children.add(component);
    }

    bool removeComponent(Component component) {
        return children.remove(component);
    }

    List<Component> getChildren() {
        return children;
    }
};
```

```c
class File : public Component {
public:
    File(string name) : Component(name) {}

    Object getData() {
        return data;
    }

    void setData(Object data) {
        this->data = data;
    }

private:
    Object data;
}
```

---

### 참고사이트

* [유투부](https://www.youtube.com/watch?v=78uNgDSHw-k&index=14&t=0s&list=PLGgiK7igwYTtmZo9jOLp6kIQ9W-YiznII)
* [참고사이트](https://jdm.kr/blog/228)