# Cranberries Library Wiki

## コンパイラサポート

C++14がサポートされたのが
gccだと5から, clangだと3.5からである.  
よって, それ以上のみのバージョンのみサポートとする（std=c++1yとか知らん）.

なおVisual Studioはサポートする意欲がないので**たまたま使えるだけだ**扱い.  
すでにpack_slicerがサポートされてません.  
基本的にVisual Studioで動かない機能があれば, テストから除外されるだけで修正されることはない.

| ライブラリ        | GCC       | Clang      | Visual Studio|
| ---------------- |:---------:| :--------: | :-----------:|
| type_traits      | 5以上     | 3.5以上     | 2017以上     |
| pack_operations  | 5以上     | 3.5以上     | 2017以上*1   |
| interval         | 5以上     | 3.5以上     | 2017以上     |
| meta_bind        | 5以上     | 3.5以上     | 2017以上     |
| interpolation    | 5以上     | 3.5以上     | 2017以上     |
| dual_number      | 5以上     | 3.5以上     | 2017以上     |
| math             | 5以上     | 3.5以上     | 2017以上     |
| algorithm        | 5以上     | 3.5以上     | 2017以上     |
| utility          | 5以上     | 3.5以上     | 2017以上     |
| RKF45            | 5以上     | **3.6以上** | 2017以上     |
| stream           | **6以上** | **3.8以上** | 2017以上     |
| function utility | **6以上** | **4.0以上** | 2017以上     |

*1 Partial Support: pack_slicerにvalue packを渡すと実体化に失敗する.
