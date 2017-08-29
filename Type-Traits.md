# Cranberries.TypeTraits

型特性ライブラリ

# クラス群

* endian

enum class  
システムのエンディアンがリトルエンディアンのときnative==little,  
システムのエンディアンがビッグエンディアンのときnative==big,  
となる.

```cpp
  enum class endian
  {
#ifdef _WIN32
    little = 0,
    big = 1,
    native = little
#else
    little = __ORDER_LITTLE_ENDIAN__,
    big = __ORDER_BIG_ENDIAN__,
    native = __BYTE_ORDER__,
#endif
  };
```

* nested_type_class

type型メンバを持つメタ関数を作るときに継承してつかう.  

```cpp
  template < class T >
  struct nested_type_class {
    using type = T;
  };

```

例：

```cpp
template < class T >
struct hoge : nested_type_class<T> {};

// hoge<T>::type => T
```

* get_type

ネストされたtype型メンバを取得するエイリアステンプレート.

```cpp
  template < class T >
  using get_type = typename T::type;
```

* bool_constant

std::integral_constant<bool, B>のエイリアステンプレート.

```cpp
  template < bool B >
  using bool_constant = std::integral_constant<bool, B>;
```

* size_constant

std::integral_constant<size_t, B>のエイリアステンプレート.

```cpp
  template < size_t S >
  using size_constant = std::integral_constant<size_t, S>;
```