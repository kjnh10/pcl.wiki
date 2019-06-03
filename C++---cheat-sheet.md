# Merit and Demerit of C++
- Almost fastest.
- Many people and books use C++.

# How to set up your environment with VSCode for competitive programming.
## What can I do with VSCode?
- Edit
- Test
- Debug

## Let's set up.
- [Basic](https://qiita.com/AokabiC/items/e9312856f588dd9303ed)  
- [Advance](https://qiita.com/AokabiC/items/af685bfd205dda44ec45)  
- [Reference: Document of VScode](https://code.visualstudio.com/docs/cpp/config-wsl)  

Alos I recommended that 
- Use g++ instead of other compilers like clang which is default of MacOS.
- Use c++14 version. (You can't use c++17 in AtCoder. Maybe You will be able to int 2 or 3 month..)

## Optionnal Tool
- [online-judge-tool](https://github.com/kmyk/online-judge-tools)
```
pip install online-judge-tools
```

- [pcm](https://github.com/kjnh10/pcm)
```
cd Desktop  # anywhere you like
git clone https://github.com/kjnh10/pcm
cd pcm
pip install --editable ./
```

# Language Basics

## Syntax

Large differences with python are

- Entry point 'main()' must exist.
- You must decrare type like int, string....
- You must compile a soucre file to execute.
- You can use Macro

```cpp
#include <iostream>
using namespace std;

int main() {
  cout << "Hello, World" << endl;
  return 0;
}
```

## Macro

## STL

- string
- vector
- set
- map
- pair
- tuple
- multiset
- queue
- priority_que
- stack

## Reference

[C++初心者がC++を使って競技プログラミングするための備忘録のようなもの](https://gist.github.com/rigibun/7905920)  
[競プロ向けSTL標準ライブラリ](https://qiita.com/kawa-Kotaro/items/782bc31b64e4ee13649a)  
[Macro for Competitive programming](http://ehafib.hatenablog.com/entry/2015/12/23/164517)

# Others
