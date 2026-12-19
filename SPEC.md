# 制作課題3 電卓 calc 仕様書（ファイル分割版）

2026-12-19 更新：字句解析・構文解析・main を別のファイルに分ける形に変えた。13節に、ファイルを分けるときの考え方を詳しく書いてある。

## 1. 作るもの
式を1行ずつ読んで計算し、結果を表示する対話型の電卓 `calc`。

## 2. 使い方
```
$ ./calc
> 3 + 4 * (2 - 1)
7
> 10 / 4
2.5
> 1 / 0
error: division by zero
> quit
$
```
- 行の先頭に `> ` を表示してから、1行読む。
- 結果は `cout << 値 << '\n'` の標準の表示で出す（7 は `7`、2.5 は `2.5`）。

## 3. 文法
```
式   = 項 { ("+" | "-") 項 }
項   = 因子 { ("*" | "/") 因子 }
因子 = 数 | "(" 式 ")" | "-" 因子
数   = 数字が1つ以上並んだもの。途中に小数点 "." を1つだけ含んでよい
```
- `{ ... }` は「0回以上くり返す」という意味。
- 空白（スペースとタブ）は、どこにあっても無視する。
- `*` と `/` は `+` と `-` より先に計算する。同じ強さの演算子は左から順に計算する（`8 - 3 - 2` は 3）。
- `-` は「引き算」と「符号の反転」の2つの意味がある。因子の先頭に来たときは符号の反転（`-(2+3)` は -5、`2*-3` は -6）。字句解析ではどちらも同じ `Minus` のトークンで、どちらの意味かは構文解析が決める。

## 4. 終わり方
- `quit` と入力するか、空行を入力すると終わる。
- 入力の終わり（Ctrl+D）でも終わる。

## 5. エラー
誤った式でもプログラムは落ちずに、エラー文を出して次の行へ進む。エラー文は標準出力に出す。

| 場合 | 出すエラー文 |
|---|---|
| 0 で割った | `error: division by zero` |
| 文法に合わない字句が来た（`2 3` の `3`、閉じかっこの余分など） | `error: unexpected ` ＋ その字句（例：`error: unexpected 3`） |
| 知らない文字が来た（`2 $ 3` の `$` など） | `error: unexpected ` ＋ その文字 |
| 式の途中で行が終わった（`(1+2`、`1 +` など） | `error: unexpected end of input` |

## 6. ファイルの構成
```
03_calc/
├── SPEC.md
├── .gitignore
├── src/
│   ├── lexer.h      字句解析の「約束」（型と関数の宣言）
│   ├── lexer.cpp    字句解析の「中身」（tokenize の定義）
│   ├── parser.h     構文解析の「約束」（Parser クラスの宣言）
│   ├── parser.cpp   構文解析の「中身」（メンバ関数の定義）
│   └── main.cpp     1行読む → tokenize → Parser → 表示、をくり返すだけ
└── tests/
    └── basic.txt    9節の入力を1行1式で
```

ファイルどうしの関係（矢印は「#include して使う」）：
```
main.cpp ──→ lexer.h
main.cpp ──→ parser.h ──→ lexer.h
lexer.cpp ─→ lexer.h
parser.cpp → parser.h
```
- 構文解析は Token を使うので、`parser.h` は `lexer.h` を include する。
- `lexer.h` は `parser.h` を知らない。字句解析は構文解析がなくても単独で動く（1日目はこれだけで確かめる）。

### ビルドのしかた
```
g++ -std=c++20 -Wall -Wextra -g src/main.cpp src/lexer.cpp src/parser.cpp -o calc
```
- `.cpp` を全部並べて渡す。`.h` は渡さない（`.cpp` の中から include されるので）。
- 1日目は parser がまだないので、`src/main.cpp src/lexer.cpp` の2つでビルドする。

## 7. 字句解析（1日目）：lexer.h と lexer.cpp
入力の文字列を、意味のある単位（トークン）の列に分ける。

### lexer.h に書くもの（この形にする）
```cpp
#pragma once
#include <string>
#include <vector>

enum class Kind { Number, Plus, Minus, Mul, Div, LParen, RParen, End };

struct Token {
    Kind kind;
    double value;      // kind が Number のときだけ使う
    std::string text;  // 元の文字列。エラー文で使う（"3"、"+"、"(" など）
};

std::vector<Token> tokenize(const std::string& line);
```
- ヘッダでは `using namespace std;` を書かず、`std::` を付ける（13節）。

### lexer.cpp に書くもの
- `#include "lexer.h"` で始め、`tokenize` の中身を書く。
- 先頭から1文字ずつ見て、次のように分ける。
  - 空白：読み飛ばす。
  - 数字：数字と小数点が続く限り読み、その部分の文字列を `std::stod` で double にして、`Number` のトークンにする。
  - `+ - * / ( )`：それぞれ1文字で1つのトークンにする。
  - それ以外の文字：エラー（5節。3日目に例外にするまでは、ひとまず表示して終わってよい）。
- 列の最後には、必ず `End` のトークンを1つ付ける。
- かっこが閉じているかなどは確かめない。それは構文解析の仕事（字句解析は「分けるだけ」）。

### 1日目の main.cpp（仮）
1行読んで `tokenize` し、返ってきたトークンを1行に1つずつ表示する。例：
```
> 3.5*(2
Number 3.5
Mul *
LParen (
Number 2
End
```
表示の形は自由。2日目に、本来の main（計算して結果を出す）に書き換える。

## 8. 構文解析と計算（2日目）：parser.h と parser.cpp
3節の文法の3つの規則を、それぞれメンバ関数にする。関数どうしが呼び合う再帰になる。

### parser.h に書くもの（この形にする）
```cpp
#pragma once
#include <cstddef>
#include <vector>
#include "lexer.h"

class Parser {
public:
    explicit Parser(const std::vector<Token>& tokens);
    double parse();          // 式を1つ読み、最後が End であることを確かめる
private:
    double parse_expr();     // 式
    double parse_term();     // 項
    double parse_factor();   // 因子
    const Token& peek() const;   // 今見ているトークン（読み進めない）
    Token next();                // 今のトークンを返して、1つ読み進める
    std::vector<Token> tokens_;
    std::size_t pos_ = 0;        // 次に見るトークンの位置
};
```

### parser.cpp に書くもの
- `#include "parser.h"` で始め、上の関数の中身を書く。クラスの外で定義するので、名前の前に `Parser::` を付ける（例：`double Parser::parse_expr() { ... }`）。
- 構文を読みながら、その場で計算して値を返す（構文木は作らなくてよい）。
- 考え方：各関数は「自分の担当の範囲のトークンを読み進め、その範囲の値を返す」。
  - `parse_expr`：項を1つ読み、その後 `+` か `-` が続く限り、もう1つ項を読んで足す・引く。
  - `parse_term`：因子を1つ読み、その後 `*` か `/` が続く限り、もう1つ因子を読んで掛ける・割る。
  - `parse_factor`：今のトークンが数ならそれを返す。`(` なら式を読んで `)` を確かめる。`-` なら因子を読んで符号を反転する。

## 9. エラーの伝え方（3日目）
- エラーは `std::runtime_error` を `throw` する（`<stdexcept>`）。字句解析でも構文解析でも同じ。
- `main` の1行ごとの処理を `try` / `catch` で囲み、`e.what()` の前に `error: ` を付けて表示する。
- `throw` した場所がどれだけ深い再帰の中でも、main の `catch` まで一気に戻ってくる。

## 10. 確かめ方
実行する前に、期待される結果を自分で書いておく。

| 入力 | 期待される結果 |
|---|---|
| `1+2*3` | `7` |
| `(1+2)*3` | `9` |
| `-(2+3)` | `-5` |
| `10/4` | `2.5` |
| `2*-3` | `-6` |
| `1/0` | `error: division by zero` |
| `(1+2` | `error: unexpected end of input` |
| `2 3` | `error: unexpected 3` |

`tests/basic.txt` に1行1式でまとめておき、`./calc < tests/basic.txt` で一度に流せるようにする。

## 11. 進め方
- **1日目：** 6節のファイルを作り、7節の字句解析。仮の main でトークンを表示して確かめる。
- **2日目：** 8節の構文解析と計算。main を本来の形にする。10節の上の5つを確かめる。
- **3日目：** 5節と9節のエラー。10節の下の3つを確かめる。

## 12. 完成の条件
10節の8つがすべて合う。6節のとおりにファイルが分かれていて、警告なしでビルドできる。Git に3回以上に分けてコミットする。

## 13. ファイルを分けるときの考え方
今回初めてファイルを分けるので、何をどこに書くかを詳しく書く。

### ヘッダ（.h）と実装（.cpp）の違い
- **ヘッダ（.h）は「約束」：** 「こういう型があります」「こういう関数があります、引数と戻り値はこうです」という宣言だけを書く。使う側（main.cpp など）は、ヘッダを見れば使い方が分かる。
- **実装（.cpp）は「中身」：** 関数が実際に何をするかを書く。使う側は中身を知らなくてよい。
- 型（`enum class`、`struct`、`class` の形）はヘッダに書く。使う側が中身の形を知る必要があるから。
- 関数の中身は .cpp に書く。ヘッダに中身を書いて、2つの .cpp から include すると、同じ関数が2回定義されてリンクのときにエラーになる（例外：クラスの中に直接書いた関数や inline 関数）。

### #include の動き
- `#include "lexer.h"` は、その場所に lexer.h の中身をそのまま貼り付けるのと同じ。
- 自分で作ったヘッダは `"..."`、標準のヘッダは `<...>` で書く。
- `#pragma once` は「同じヘッダを1回のビルドで2回貼り付けない」ための印。main.cpp は lexer.h を直接と、parser.h 経由の2回 include するが、これがあるので1回だけになる。

### ヘッダに using namespace std; を書かない理由
ヘッダの中身は、include した全部のファイルに貼り付けられる。ヘッダに書くと、include した側でも勝手に std の名前が全部見えるようになり、名前のぶつかりの原因になる。.cpp の中で書くのは構わない。

### ビルドは2段階
1. **コンパイル：** .cpp を1つずつ機械語の部品（オブジェクトファイル）にする。このとき、他のファイルにある関数は「どこかにあるはず」という約束（ヘッダの宣言）だけで進む。
2. **リンク：** 部品を全部つなげて、約束した関数の本体を探して結びつける。

よく出るエラーと原因：
| エラー | 原因 |
|---|---|
| `undefined reference to tokenize(...)`（Mac では `Undefined symbols`） | 宣言はあるが定義が見つからない。lexer.cpp をビルドのコマンドに入れ忘れた、または .h と .cpp で引数の形が違う |
| `multiple definition of ...`（Mac では `duplicate symbol`） | 同じ関数の定義が2つある。ヘッダに関数の中身を書いた |
| `'Token' was not declared` など | 使う側で必要なヘッダを include していない |

## 14. やらないこと
変数、関数（sin など）、べき乗、構文木を作って表示すること、Makefile や CMake（6週目でやる）。
