# Cranberries.Interval

区間演算ライブラリ

実数区間クラスと区間演算  
区間拡張関数群.

# 区間について
区間 X = [a,b] を  
a と b を含めた a と b の間にある実数全体の成す区間 **[a,b]** と定義する.  
内包記法で記述すると.

[a,b] := { x∈**R** | a ≦ x ≦ b}

となる.  
**以降区間をX,Yなどと書き, X=[a,b],Y=[c,d]であるとする.**

# 区間演算

## 演算子

演算子●に対して  

X●Y := { x●y | x∈X, y∈Y }

と定義する.

## 区間拡張された関数

任意の空間 D ⊂ **R** 上に定義された連続な関数 f を区間拡張した関数 F を

F(X) := { f(x) | x∈X } ⊂ **R**

と定義する.

## 区間包囲と包含単調性

fを区間拡張した関数はFに関して

F(X) = [a,b]

とすると

∀x∈X, a ≦ f(x) ≦ b

という性質を持つ.

この区間演算が関数の最大値と最小値を包み込む性質を **区間包囲** と呼ぶ.

区間演算を繰り返したとき, 区間包囲が成り立ち続けることを **包含単調性** と呼ぶ.


# 区間演算は実区間のみサポート

区間クラスはT型の上限と下限を保持する区間型クラス.

T型は全順序を満たす体でなければならない.

**だがしかし, 今の段階では `float`, `double`, `long double` 以外の型でいかなる計算が行われるのかは不明.**

実用的に, 区間演算を使って何やら計算をするときは実数型を使うのでそれしか書いてない.

包含単調性を実現するためには, 機械精度実数の演算による丸め誤差が立ちはだかる.  
機械精度の実区間演算では, 下端を計算するときは下向き丸め, 上端を計算をするときは上向き丸めで計算することによって, 包含単調性を実現する.  
これには, IEEE754に備わっている方向付き丸めの機能を用いる.

IEEE754に備わっている方向付き丸めの機能をいじれる言語はC/C++とFortranくらいしか思い当たらない.

というわけで, 組み込みの浮動小数点型以外は包含単調性が担保されず意味をなさない.

# Intervalクラス

宣言：

```cpp
template < typename T = double >
class interval;
```

コンストラクタ：

```cpp
    constexpr interval() noexcept : interval{ T{}, T{} } {};
    constexpr interval( T const&, T const& );
    constexpr interval( T const& v ) noexcept : interval{ v, v } {};
    constexpr interval( std::pair<T, T> p ) : interval{ p.first, p.second } {}

    /*  copy ctor  */
    constexpr interval( interval const& ) noexcept;
    /*  move ctor  */
    constexpr interval( interval&& ) noexcept;
    /*  Copy Assignment Op  */
    constexpr interval& operator=( interval const& ) noexcept;
    /*  Move assignment Op  */
    constexpr interval& operator=( interval&& ) noexcept;
```

メンバ関数：

```cpp
    /*  increment/decrement Op  */
    constexpr auto& operator ++() noexcept;
    constexpr auto operator ++( int ) noexcept;
    constexpr auto& operator --() noexcept;
    constexpr auto operator --( int ) noexcept;

    constexpr interval operator-() const noexcept;

    /*  numeric functions  */
    constexpr auto inverse() const;

    /*  interval functions  */
    constexpr T mid() const noexcept;
    constexpr T wid() const noexcept;
    constexpr T width() const noexcept;
    constexpr T rad() const noexcept;
    constexpr T middle() const noexcept;
    constexpr T norm() const noexcept;
    constexpr T mig() const noexcept;
    constexpr T mag() const noexcept;
    constexpr bool is_singleton() const noexcept;

    /*  accessors  */
    // getter
    constexpr T lower() const& noexcept;
    constexpr T upper() const& noexcept;
    constexpr T& lower() & noexcept;
    constexpr T& upper() & noexcept;
    constexpr T lower() const&& = delete;
    constexpr T upper() const&& = delete;
    constexpr T&& lower() && noexcept;
    constexpr T&& upper() && noexcept;

    constexpr void swap( interval& x ) noexcept;

```

**++X**

作用：
X=[a,b]の上下限をインクリメントしXを返す.


**X++**

作用：
X=[a,b]の上下限をインクリメントしインクリメントする前の区間を返す.

*--*X**

作用：
X=[a,b]の上下限をデクリメントしXを返す.


**X--**

作用：
X=[a,b]の上下限をデクリメントしデクリメントする前の区間を返す.

**-X**

作用：
[-b,-a]を返す.

**X.inverse()**

作用：
[1/b,1/a]を返す.

**X.wid(), X.width()**

作用：
b-aを返す.

**X.mid(), X.middle()**

作用：
(a+b)/2を返す.

**X.rad()**

作用：
b - a/2を返す.

**X.norm(), X.mag()**

作用：
max(|a|, |b|)を返す.

**X.mig()**

作用：
min(|a|, |b|)を返す.

**X.is_singleton()**

作用：
a==bを返す.

**X.lower()**

作用：
aを返す.

**X.upper()**

作用：
bを返す.

**X.swap(Y)**

作用：
X, Yを入れ替える.




フレンド関数：

```cpp
    friend std::ostream& operator<< (std::ostream& os, interval const& v) {
      return os << "[" << v.lower_ << ", " << v.upper_ << "]";
    }
```

**ostream << X**

作用：
ostreamに"[a, b]"を出力する.


# 演算子

+, -, *, / が使える.

区間 + 区間  
区間 + 実数  
実数 + 区間

ができる, 型が異なってもcommon_typeですり合わせが行われる.

X / Y
とした時, Yが0を含む区間の場合は例外が発生する.

複合代入演算子+=, -=, *=, /= も使える.

# 区間の比較

## interval ordering

弱順序

interval_less(X,Y)  
interval_greater(X,Y)  
interval_less_or_equal(X,Y)  
interval_greater_or_equal(X,Y)  
interval_unordered(X,Y)  


X < Y は  
a < c かつ b < d  
のときtrueになる

X > Y は  
a > c かつ b > d  
のときtrueになる

これは推移律を満たさない

interval_unordered(X,Y)は  
interval_less(X,Y)  
interval_greater(X,Y) 
が共にfalseとなる場合にtrueを返す.