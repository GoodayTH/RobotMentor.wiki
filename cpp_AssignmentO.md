AssignmentOperator
===

```c

class collar;
class dog {
    collar* pCollar;
    dog& operator= (const dog& rhs) {
        if(this == &rhs)
            return *this;

        collar* pOrigCollar = pCollar;
        pCollar = new collar(*rhs.pCollar);
        delete pOrigCollar;

        return *this;
    }
}

```


```c

class dog {
    collar* pCollar;
    dog& operator=(const dog& rhs) {
        *pCollar = rhs.pCollar;
        return *this;
    }
}

```