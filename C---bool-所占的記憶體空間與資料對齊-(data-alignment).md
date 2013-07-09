## 前言 ##

這篇文章的內容，緣起於「程式人雜誌」討論區的這個討論串：
https://www.facebook.com/groups/programmerMagazine/672193329464053/?notif_t=group_comment_reply
這個討論串到最後已經失焦了，不過有幾個重點是值得提出來討論的，於是順手整理出幾個重點。

## bool 所占的記憶體空間 ##

C++ 內建的標準的型別中，有一個叫 `bool` 的型別，用來儲存邏輯運算的 `true`（真）與 `false`（假）。由於這種型別的變數就只會有 `true` 或 `false` 這兩種可能的值，因此，若是我們要儲存這樣的變數的話，理論上來說其實只要 1 個 bit 就夠用了。然而在實作上，由於不是所有的 CPU 都能夠很有效率地處理單一 bit 的運算，因此通常編譯器會用其他更有效率方式的處理。

C++ 語言標準並沒有硬性規定 `bool` 要用多大的記憶體空間實作，把這件事留給編譯器自行決定。以 Visual C++ 來說，Visual C++ 4.2 是利用 `typedef` 將 `bool` 定義成 `int`，因此 1 個 `bool` 變數會占用 4 個 byte 的空間；但在 Visual C++ 5.0 以後的版本，`bool` 則實作為占用 1 個 byte 的內建型別。在目前 x86 版的 GCC 中，`bool` 占用的空間也是 1 個 byte；但依據 CPU 架構的不同，可能會有不同的做法。

想要測試系統/編譯器如何實作，可以試著編譯並執行下面這個小程式：

```cpp
#include <iostream>

using namespace std;

int main(void)
{
    cout << "Size of bool = " << sizeof(bool) << endl;
    return 0;
}
```

## 資料對齊 (Data Alignment) ##

首先我們先來看一個小程式：（以下程式均在 x86-64 版的 Ubuntu Linux 上，使用 GCC 編譯執行）

```cpp
// File: data_align_1.C

#include <iostream>

using namespace std;

struct STRUCT_A {
    bool b;
    int  i;
};

int main(void)
{
    STRUCT_A myVar;

    cout << "Size of myVar.b = " << sizeof(myVar.b) << endl;
    cout << "Size of myVar.i = " << sizeof(myVar.i) << endl;
    cout << "Size of myVar   = " << sizeof(myVar) << endl;

    return 0;
}
```

編譯與執行結果如下：

```
cclo@kennethlo-ubuntu:~/projects$ g++ data_align_1.C
cclo@kennethlo-ubuntu:~/projects$ ./a.out
Size of myVar.b = 1
Size of myVar.i = 4
Size of myVar   = 8
cclo@kennethlo-ubuntu:~/projects$ 
```

「等一下！明明 STRUCT_A 中的兩個資料成員 b 和 i 的體積分別是 1 和 4 個 byte，為什麼合起來變成 STRUCT_A 之後，就變成 8 個 byte 了呢？」

是啊！為什麼呢？我們來把 `myVar.b` 和 `myVar.i` 的記憶體位置印出來看看好了：

```cpp
// File: data_align_2.C

#include <iostream>

using namespace std;

struct STRUCT_A {
    bool b;
    int  i;
};

int main(void)
{
    STRUCT_A myVar;

    cout << "Size of myVar.b = " << sizeof(myVar.b) << endl;
    cout << "Size of myVar.i = " << sizeof(myVar.i) << endl;
    cout << "Size of myVar   = " << sizeof(myVar) << endl;

    // 印出 myVar 中所有成員的記憶體位置
    cout << endl;
    cout << "Addr of myVar.b = " << &myVar.b << endl;
    cout << "Addr of myVar.i = " << &myVar.i << endl;

    return 0;
}
```

執行結果如下：

```
cclo@kennethlo-ubuntu:~/projects$ ./a.out
Size of myVar.b = 1
Size of myVar.i = 4
Size of myVar   = 8

Addr of myVar.b = 0x7fff41fe3e00
Addr of myVar.i = 0x7fff41fe3e04
cclo@kennethlo-ubuntu:~/projects$ 
```

你可以試著多跑幾次，

### 參考資料 ###

- [布林](https://zh.wikipedia.org/wiki/%E5%B8%83%E6%9E%97%E5%80%BC) (Wikipedia)
- [Is sizeof(bool) defined?](http://stackoverflow.com/questions/4897844/is-sizeofbool-defined) (StackOverflow)
- [bool (C++)](http://msdn.microsoft.com/en-us/library/tf4dy80a.aspx) (MSDN)
