##header

```
#include<map>
```


# 基本

map には key と value がある。 map は key から value を検索をする。mapを利用する理由のほとんどはこの高速な検索の機能にある。

```c++
std::map<int, int> m;
m[1] = 2;
m[2] = 5;
int a = m[1];
std::cout << "a =" << a << std::endl;
// result a = 2;
```
- std::map<keyの型, valueの型>
- operator map[key] で対応するvalueを返す。

## std::at() : key を用いた value へのアクセス方法

変更をせずにアクセスをしたい場合は、std::at(key)を使う。 keyの値が存在しない場合は std::out_of_range になる。

```c++
  std::map<int, int> m;
  m[1] = 2;
  //  m.at(2) = 5; // abort int a = m.at(1);
  std::cout << "a = " << a << std::endl;
  // result a = 2;
```

## iterator

iterator は key が昇順になるようにソートされている。 また、*itr の型は std::pair<const key, value> である。

```c++
  std::map<int, int> m;
  m[1] = 2;
  auto itr = std::begin(m);
  std::cout << "key = " << itr->first << ", val = " << itr->second << std::endl;
  // result : key = 1, val = 2;
```
注意：これは双方向イテレータ。ランダムアクセスできない。つまり次のようにしないと！

```c++
auto itr std::begin(map);
// itr = itr + 3; // error !!
itr = std::next(it, 3);
```

## map::find

map.find(key) で key に対応する itrator を返す。 もし対応する key がない場合、std::end(map)を返す。

```c++
  std::map<int, int> m;
  m.insert(std::make_pair(10, 20)); // <-> m[10] = 20;auto itr = m.find(10);
  if (itr != std::end(m)) {
　  std::cout << itr->second << std::endl;
 } else {
　  std::cout << "no key" << std::endl;
 }
```
もちろん、今回は 10 という key はあるので、20 が標準出力される。
ちなみに key に対応する数を数えるmap.count(key)というのもある。なので、if (itr != std::end(m))をif (m.count(10))としても良い。

## iteration

もちろん iterator を使った for も使える。 ここで、keyの順番に注目。昇順になっている。 ちなみに emplace を使っていることにも着目。

```c++
  std::map<int, int> m;
  m.emplace(12, 20); // m[12] = 20;
  m.emplace(11, 30); // m[11] = 30;
  m.emplace(13, 40); // m[12] = 40;for (constauto& M : m ) {
    std::cout << "key = " << M.first << ", val = " << M.second << std::endl;              
  }
  // key = 11, val = 30// key = 12, val = 20// key = 13, val = 40
```

## erase

削除の方法は二つ。keyで指定かイテレータで指定か。後者は範囲指定が可能。

```c++
map.erase(key);
map.erase(std::begin(map));
map.erase(std::begin(map), std::next(std::begin(map), 3)); //begin - begin+3
```