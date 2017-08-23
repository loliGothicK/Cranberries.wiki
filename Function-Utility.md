# Cranberries.FuncUtil

* 関数の合成
* 関数のカリー化
* 関数に引数を渡す演算子と補助クラス群

の3つが含まれるライブラリ.
個別にインクルードすることもできるが,
cranberries/func_util.hppをインクルードすればすべて含まれる.

## 関数の合成

cranberries/func_util/composition.hpp

### クラス

* **composition_t<F,G>**

宣言：

```cpp
  template < class F, class G >
  class composition_t;
```

コンストラクタ：

```
    constexpr composition_t(const F& f, const G& g) noexcept
    constexpr composition_t(F&& f, const G& g) noexcept
    constexpr composition_t(const F& f, G&& g) noexcept
    constexpr composition_t(F&& f, G&& g) noexcept
    constexpr composition_t() noexcept
```

メンバ関数：

**decltype(auto) operator()(Args...)**

Function Call.  
合成関数に引数を渡して評価した結果を返す.  
( F(G(Args...))を実行する ).

```cpp
    template < class... Args >
    constexpr decltype(auto) operator()(Args&&... args) &
    template < class... Args >
    constexpr decltype(auto) operator()(Args&&... args) const &
    template < class... Args >
    constexpr decltype(auto) operator()(Args&&... args) &&
    template < class... Args >
    constexpr decltype(auto) operator()(Args&&... args) const &&
```

### 関数

* `composition(関数1, 関数2, 関数3, ... , 関数N)`

宣言：

```cpp
template < class F, class G >
constexpr
composition_t<std::decay_t<F>, std::decay_t<G>>
composition(F&& f, G&& g) noexcept;

template < class F, class G, class... Rest >
constexpr
auto
composition(F&& f, G&& g, Rest&&... rest) noexcept;
```

作用：

関数1(関数2(関数3(...)))のような合成関数をつくる.

例：

```cpp
int f(int a) { return a + 1; }
int g(int a) { return a * a; }
auto h = cranberries::composition(g, f);

h(2); // g(f(2)) と同じ
```

## 関数のカリー化

cranberries/func_util/curry.hpp

### クラス

* **curried<Fn>**

定義：

```cpp
  template<typename Fn>
  class curried
```

コンストラクタ：

```cpp
    constexpr curried(const Fn& fn) noexcept;
    constexpr curried(Fn&& fn) noexcept;
    constexpr curried() noexcept;
```

メンバ関数：

**decltype(auto) operator()(Args...)**

カリー化された関数に引数を部分適用をした関数を返す.  
引数なしで呼ばれたときに関数を評価する.

```cpp
    template<typename ...Args>
    constexpr decltype(auto) operator()(Args&& ...args) & noexcept;
    template<typename ...Args>
    constexpr decltype(auto) operator()(Args&& ...args) && noexcept;
    template<typename ...Args>
    constexpr decltype(auto) operator()(Args&& ...args) const& noexcept;
    template<typename ...Args>
    constexpr decltype(auto) operator()(Args&& ...args) const&& noexcept;
```

* **curried_<N, Fn>**

定義：

```cpp
  template<size_t N, typename Fn>
  class curried_
```

コンストラクタ：

```cpp
    constexpr curried(const Fn& fn) noexcept;
    constexpr curried(Fn&& fn) noexcept;
    constexpr curried() noexcept;
```

メンバ関数：

**decltype(auto) operator()(Args...)**

カリー化された関数に引数を部分適用をした関数を返す.  
N個目の部分適用されたときに関数を評価する.

```cpp
    template<typename ...Args>
    constexpr decltype(auto) operator()(Args&& ...args) & noexcept;
    template<typename ...Args>
    constexpr decltype(auto) operator()(Args&& ...args) && noexcept;
    template<typename ...Args>
    constexpr decltype(auto) operator()(Args&& ...args) const& noexcept;
    template<typename ...Args>
    constexpr decltype(auto) operator()(Args&& ...args) const&& noexcept;
```


* `curry(関数)`

宣言：

```cpp
  template < class F >
  inline constexpr
  curried<std::decay_t<F>>
  curry(F&& f) noexcept;

```


作用：  
カリー化された関数を得る.  
クラスcurriedは遅延評価戦略なので, 引数を適用したあとに引数なしでoperator()を呼ぶことで評価される.

例：

```cpp
struct Sum 
{
    template < class Head, class... Tail >
    constexpr auto operator()(Head&& head, Tail&&... tail) const{
        auto result = head;
        (void)std::initializer_list<int>{ (void( result += tail),0)... };
        return result;
    }
};
    constexpr auto sum = Sum{};
  
    // 可変長引数関数のカリー化
    constexpr auto curried_sum = cranberries::curry(sum);
    
    // 最後に引数なしでoperator()を呼ばないと評価されない
    static_assert(curried_sum(1)(2)(3)(4)(5)() == 15, "");
    // 一度に複数の引数を渡せるようにもした(カリー化とはいったい...)
    static_assert(curried_sum(1, 2, 3)(4)(5)() == 15, "");
```

*  `curry_<N>( 関数 )` 

作用：  
渡せる引数の上限が決まっているカリー化された関数を得る.  
N個の引数を渡すと評価される.

例：

```cpp
struct Sum 
{
    template < class Head, class... Tail >
    constexpr auto operator()(Head&& head, Tail&&... tail) const{
        auto result = head;
        (void)std::initializer_list<int>{ (void( result += tail),0)... };
        return result;
    }
};

constexpr int test(int,int,int) { return 5; }


    // 引数を固定したカリー化, N個目の引数が適用されると自動で戻り値が返ってくる
    constexpr int value = cranberries::curry_<4>(sum)(1)(2)(3)(4);
    static_assert(value==10, "");
    // 関数ポインタから自動で引数の数を推論できる
    static_assert(cranberries::curry_(test)(0)(0)(0)==5, "");
```