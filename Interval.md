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

fを区間拡張した関数Fに関して

∀x∈X, f(x) ∈ F(X)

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

コンストラクタと特殊メンバ関数：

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
    
    ~interval() = default;
```

デフォルトコンストラクタ, コピーコンストラクタ, ムーブコンストラクタ, デフォルトデスタラクタ, コピー代入, ムーブ代入がすべて定義されている.

ユーザー定義コンストラクタとして  
interval(const T& a, const T& b)  
という上下限を引数に取るコンストラクタがあるが  
b < a である場合例外が発生する.

また  
interval(const T& v)  
というコンストラクタがあるので, T型が暗黙にinterval<T>に変換される可能性あることに注意されたい.
このコンストラクタにより, `intervl<double>` を引数に取る関数には `1.0` のような数値を渡すことができ,  
[1.0, 1.0] のような点区間に暗黙に変換される.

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

区間 (比較演算子) 区間  
区間 (比較演算子) 実数  
実数 (比較演算子) 区間  

が行える  
実数xは点区間 [x,x] として扱われる

## Equivalent

X == Y は  
a==c かつ c==d  
のときtrueになる

X != Y は  
!(X == Y)になる

## weak ordering

厳密で弱い順序  
区間のソートに使える比較演算子はこれだけ  
演算子の実装はこれ

weak_less(X,Y)  
weak_greater(X,Y)  
weak_less_or_equal(X,Y)  
weak_greater_or_equal(X,Y)  

weak orderingでは

weak_less(X,Y) は  
a < c  
のときtrueになる  
a == c のとき かつ c < d  
のときtrueになる  
それ以外の場合はfalseになる

weak_greater(X,Y) は  
a > c  
のときtrueになる  
a == c のとき かつ c > d  
のときtrueになる  
それ以外の場合はfalseになる

weak_less_or_equal, weak_greater_or_equal も同様

これは推移律を満たす.  
推移律を満たすのでこの関数は演算子の実装として使われている.  
`X < Y` は `weak_less(X,Y)` と等しい.

## interval ordering

半順序

interval_less(X,Y)  
interval_greater(X,Y)  
interval_less_or_equal(X,Y)  
interval_greater_or_equal(X,Y)  
interval_unordered(X,Y)  

interval orderingでは

interval_less(X,Y) は  
b < c  
のときtrueになる

interval_greater(X,Y) は  
a > d  
のときtrueになる

interval_less_or_equal, interval_greater_or_equal も同様

これは推移律を満たさない.  
推移律を満たさないので関数としてのみサポートされている.  

interval_unordered(X,Y)は  
interval_less(X,Y)  
interval_greater(X,Y) 
が共にfalseとなる場合にtrueを返す.

## partial ordering

半順序

partial_less(X,Y)  
partial_greater(X,Y)  
partial_less_or_equal(X,Y)  
partial_greater_or_equal(X,Y)  
partial_unordered(X,Y)  

partial orderingでは

partial_less(X,Y) は  
a < c かつ b < d  
のときtrueになる

partial_greater(X,Y) は  
a > c かつ b > d  
のときtrueになる

partial_less_or_equal, partial_greater_or_equal も同様

これは推移律を満たさない.  
推移律を満たさないので関数としてのみサポートされている.  

partial_unordered(X,Y)は  
partial_less(X,Y)  
partial_greater(X,Y) 
が共にfalseとなる場合にtrueを返す.

## 関数群

不連続点を含む場合は例外が発生する.  
また, 浮動小数点で表せる限界を超える場合にも例外が発生する.  
計算結果が複素数になる場合にも例外が発生する.


fused multiply add

fma( X, Y, Z )

torigonometric functions

sin( X )  
cos( X )  
tan( X )  
sec( X )  
csc( X )  
cot( X )  
asec( X )  
acsc( X )  
acot( X )  
sech( X )  
csch( X )  
coth( X )  
asech( X )  
acsch( X )  
acoth( X )  
asin( X )  
acos( X )  
atan( X )  

hyperbolic functions

sinh( X )  
cosh( X )  
tanh( X )  
asinh( X )  
acosh( X )  
atanh( X )  

exponential & logarithmic functions

log( X )  
log10( X )  
log2( X )  
log1p( X )  
exp( X )  
exp2( X )  
expm1( X )  

power math & absolute function

pow( X, n )  
sqrt( X )  
abs( X )  

error functions

erf( x )  
erfc( x )  

others

in( X, Y )  
XがYに含まれる場合trueを返す.


subset( X, Y )  
XがYの部分集合である場合trueを返す.

proper_subset( X, Y )  
XがYの新部分集合である場合trueを返す.

overlap( X, Y )  
XとYが共通部分を持つ場合trueを返す.

intersect( X, X )  
XとYが共通部分の区間を返す.

max( X, Y, ... )  
最大の区間を返す.

min( X, Y, ... )  
最小の区間を返す.