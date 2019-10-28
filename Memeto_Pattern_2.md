### 목차

> * Keep a memento of an object's state to return to that state.
> * A token/handle representing the system state.
> * Lets us roll back to the state when the token was generated. May or may not directly expose state information

* [Memento](#Memento)
* [Undo and Redo](#Undo-and-Redo)
> * [Memento 전체코드](#Memento-전체코드)
* [](#)
* [](#)

---

### Memento

```cpp
class Memento
{
    int balance;
public:
    Memento(int balance) : balance(balance) {}

    friend class BankAccount;
};

class BankAccount
{
    int balance{0};
public:
    BankAccount(int balance) : balance(balance) {}

    Memento deposit(int amount)
    {
        balance += amount;
        return {balance};
    }

    void restore(const Memento& m)
    {
        balance = m.balance;
    }

    friend ostream &operator<<(ostream& os, const BankAccount& account) {
        os << "balance: " << acount.balance;
        return os;
    }
};

int main()
{
    BankAccount ba{100};
    auto m1 = ba.deposit(50);   // 150
    auto m2 = ba.deposit(25);   // 175

    cout << ba << "\n";

    ba.restore(m1);
    cout << back to m1 << ba << "\n";

    ba.restore(m2);
    cout << back to m2 << ba << "\n";

    return 0;
}
```

---

### Undo and Redo

```cpp
class BankAccount2
{
    int balance{0};
    vector<shared_ptr<Memento>> changes;
    int current;
public:
    BankAccount2(int balance) : balance(balance) {
        changes.emplace_back(make_shared<Memento>(balance));
        current = 0;
    }

    shared_ptr<Memento> deposit(int amount)
    {
        balance += amount;
        auto m = make_shared<Memento>(balance);
        changes.push_back(m);
        ++current;
        return m;
    }

    void restore(const shared_ptr<Memento>& m)
    {
        if(m)
        {
            balance = m->balance;
            changes.push_back(m);
            current = changes.size() - 1;
        }
    }

    shared_ptr<Memento> undo()
    {
        if(current > 0)
        {
            --current;
            auto m = changes[current];
            balance = m->balance;
            return m;
        }
        return {};
    }

    shared_ptr<Memento> redo()
    {
        if(current + 1 < changes.size()>)
        {
            ++current;
            auto m = changes[current];
            return m;
        }
        return {};
    }

    friend ostream& operator <<(ostream& os, const BankAccount2 &account2) {
        os << "balance: " << account2.balance;
        return os;
    }
};

int main()
{
    BankAccount2 ba{100};
    ba.deposit(50);
    ba.deposit(25);

    ba.undo();
    cout << "undo 1: " << ba << endl;
    ba.undo();
    cout << "undo 2: " << ba << endl;
    ba.redo();
    cout << "redo : " << ba << endl;



    return 0;
}
```

---

### Memento 전체코드

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <memory>
using namespace std;

class Memento
{
  int balance;
public:
  Memento(int balance)
    : balance(balance)
  {
  }
  friend class BankAccount;
  friend class BankAccount2;
};

class BankAccount
{
  int balance = 0;
public:
  explicit BankAccount(const int balance)
    : balance(balance)
  {
  }

  Memento deposit(int amount)
  {
    balance += amount;
    return { balance };
  }

  void restore(const Memento& m)
  {
    balance = m.balance;
  }

  friend ostream& operator<<(ostream& os, const BankAccount& obj)
  {
    return os << "balance: " << obj.balance;
  }
};

class BankAccount2 // supports undo/redo
{
  int balance = 0;
  vector<shared_ptr<Memento>> changes;
  int current;
public:
  explicit BankAccount2(const int balance)
  : balance(balance)
  {
    changes.emplace_back(make_shared<Memento>(balance));
    current = 0;
  }

  shared_ptr<Memento> deposit(int amount)
  {
    balance += amount;
    auto m = make_shared<Memento>(balance);
    changes.push_back(m);
    ++current;
    return m;
  }

  void restore(const shared_ptr<Memento>& m)
  {
    if (m)
    {
      balance = m->balance;
      changes.push_back(m);
      current = changes.size() - 1;
    }
  }

  shared_ptr<Memento> undo()
  {
    if (current > 0)
    {
      --current;
      auto m = changes[current];
      balance = m->balance;
      return m;
    }
    return{};
  }

  shared_ptr<Memento> redo()
  {
    if (current + 1 < changes.size())
    {
      ++current;
      auto m = changes[current];
      balance = m->balance;
      return m;
    }
    return{};
  }

  friend ostream& operator<<(ostream& os, const BankAccount2& obj)
  {
    return os << "balance: " << obj.balance;
  }
};

void memento()
{
  BankAccount ba{ 100 };
  auto m1 = ba.deposit(50); // 150
  auto m2 = ba.deposit(25); // 175
  cout << ba << "\n";

  // undo to m1
  ba.restore(m1);
  cout << ba << "\n";

  // redo
  ba.restore(m2);
  cout << ba << "\n";
}

void undo_redo()
{
  BankAccount2 ba{ 100 };
  ba.deposit(50);
  ba.deposit(25); // 125
  cout << ba << "\n";

  ba.undo();
  cout << "Undo 1: " << ba << "\n";
  ba.undo();
  cout << "Undo 2: " << ba << "\n";
  ba.redo();
  cout << "Redo 2: " << ba << "\n";

  ba.undo();
}

int main()
{
  // memento()
  undo_redo();

  getchar();
  return 0;
}
```

---

