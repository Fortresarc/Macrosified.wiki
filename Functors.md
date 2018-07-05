# Functors

References
* https://www.experts-exchange.com/articles/849/Function-pointers-vs-Functors.html

# Function pointers
* Taken from http://www.cplusplus.com/forum/beginner/196638/

### Function pointers (C style)
```
#include <iostream>
#include <string>

class A
{
public:
  A() = default;
  ~A() = default;

  void BindOtherCallback(int(*fn)(int, int)) {
    callback = fn;
  }

  void MakeOtherCallback(int i, int j) {
    std::cout << "Ouput from callback: " << callback(i, j) << std::endl;
  }

private:

  int(*callback)(int, int);
};

int f(int a, int b) {
  return (a + b);
}

int f2(int a, int b) {
  return (a - b);
}

int main()
{
  A obj;

  obj.BindOtherCallback(f2);
  obj.MakeOtherCallback(7, 2);
  obj.MakeOtherCallback(9, -13);

  obj.BindOtherCallback(f);
  obj.MakeOtherCallback(7, 2);
  obj.MakeOtherCallback(9, -13);
}
```

### Function pointers (std::function)
```
#include <iostream>
#include <string>
#include <functional>

class A
{
public:
  A() = default;
  ~A() = default;

  void BindCallback(std::function<int(int, int)> fn) {
    privateCallback = std::bind(fn, std::placeholders::_1, std::placeholders::_2);
  }

  void MakeCallback(int i, int j) {
    if (privateCallback)
      std::cout << "Output from callback: " << privateCallback(i, j) << std::endl;
  }

private:
  std::function<int(int, int)> privateCallback; //Could do a vector of them, or whatever
};

int f(int a, int b) {
  return (a + b);
}

int main()
{
  A obj;

  obj.BindCallback(f);

  obj.MakeCallback(3, 4);
  obj.MakeCallback(7, 8);

  return 0;
}

// Produces the following output
// Output from callback: 7
// Output from callback: 15
```