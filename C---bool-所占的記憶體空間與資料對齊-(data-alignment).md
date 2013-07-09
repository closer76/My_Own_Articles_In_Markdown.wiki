## 前言 ##

這篇文章的內容，緣起於「程式人雜誌」討論區的這個討論串：
https://www.facebook.com/groups/programmerMagazine/672193329464053/?notif_t=group_comment_reply
這個討論串到最後已經失焦了，不過有幾個重點是值得提出來討論的，於是順手整理出幾個重點。

## bool 所占的記憶體空間 ##

C++ 內建的標準的型別中，有一個叫 `bool` 的型別，用來儲存邏輯運算的 `true`（真）與 `false`（假）。由於這種型別的變數就只會有 `true` 或 `false` 這兩種可能的值，因此，若是我們要儲存這樣的變數的話，理論上來說其實只要 1 個位元就夠用了。然而在實作上，由於不是所有的 CPU 都能夠很有效率地處理單一位元的運算，因此通常編譯器會用其他更有效率方式的處理。



### 參考資料 ###

- [布林](https://zh.wikipedia.org/wiki/%E5%B8%83%E6%9E%97%E5%80%BC) (Wikipedia)
- [Is sizeof(bool) defined?](http://stackoverflow.com/questions/4897844/is-sizeofbool-defined) (StackOverflow)
- [bool (C++)](http://msdn.microsoft.com/en-us/library/tf4dy80a.aspx) (MSDN)

