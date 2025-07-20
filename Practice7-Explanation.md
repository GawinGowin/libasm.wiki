# Practice7: エラーハンドリング実装プログラムの詳細解説

## なぜこの練習を行うのか

### 学習目的
1. **堅牢なプログラミングの習得**
   - エラー状況の適切な検出
   - エラー情報の正確な報告
   - 予期しない入力への対応

2. **システムプログラミングの理解**
   - errno機構の実装
   - ライブラリ関数の標準的なエラー処理
   - C標準ライブラリとの互換性

3. **条件分岐とラベルの実践**
   - `.error:` ラベルの活用
   - 条件ジャンプ命令の使い分け
   - プログラムフローの制御

## コード詳細解析

```nasm
; practice7.s - 安全な除算関数の実装
section .text
    global safe_divide
    extern __errno_location

safe_divide:
    push rbp
    mov rbp, rsp
    
    cmp rsi, 0                  ; check if divisor is zero
    je .error                   ; if zero, jump to error handler
    
    mov rax, rdi                ; dividend to rax
    cqo                         ; sign extend rax to rdx:rax
    idiv rsi                    ; signed division: rax = rax / rsi
    
    leave
    ret

.error:
    push rax                    ; preserve registers
    call __errno_location wrt ..plt
    mov qword [rax], 22         ; set errno to EINVAL (22)
    pop rax
    mov rax, -1                 ; return error value
    leave
    ret
```

### 関数仕様の理解

#### 安全な除算関数の仕様
```c
long safe_divide(long dividend, long divisor);
```

**機能:**
- 整数除算を安全に実行
- ゼロ除算エラーを検出・報告
- 戻り値: 除算結果 (エラー時は -1)
- エラー時: errno に EINVAL (22) を設定

#### エラーハンドリングの重要性
```
正常な除算: 20 / 4 = 5
エラー条件: 10 / 0 = ??? (undefined behavior)

→ エラー検出により安全な実行を保証
```

### 実装解析

#### 1. 関数初期化 - スタックフレームの設定
```nasm
push rbp
mov rbp, rsp
```

**スタックフレーム設定の詳細:**

**関数プロローグ (Function Prologue):**
- 標準的な関数開始処理
- 呼び出し元の状態を保存
- 現在の関数用のスタック領域を確保

**push rbp命令の役割:**
```nasm
push rbp                    ; 呼び出し元のベースポインタを保存
```
- 呼び出し元関数の`rbp`（ベースポインタ）をスタックに退避
- スタックポインタ`rsp`が8バイト減少
- 関数終了時に復元するための準備

**mov rbp, rsp命令の役割:**
```nasm
mov rbp, rsp                ; 現在のスタックポインタを新しいベースポインタに
```
- 現在のスタックポインタ`rsp`の値を`rbp`にコピー
- 新しいスタックフレームのベースアドレスを設定
- これにより現在の関数専用の参照点が確立

**スタックフレームの構造:**
```
高位アドレス
┌─────────────┐
│ 呼び出し元  │
│ のデータ    │
├─────────────┤ ← 元のrbp
│ 保存されたrbp│ ← push rbpで保存
├─────────────┤ ← 新しいrbp (現在のrsp)
│ ローカル変数│
│ (あれば)    │
├─────────────┤ ← 現在のrsp
│ 成長方向    │
│ ↓          │
低位アドレス
```

**leave命令との対応関係:**
```nasm
leave                       ; 関数エピローグ
```

**leave命令の動作詳細:**
```nasm
; leave は以下の2つの命令と等価:
mov rsp, rbp               ; スタックポインタをベースポインタに戻す
pop rbp                    ; 保存されていたベースポインタを復元
```

**スタックフレーム復元の流れ:**
1. `mov rsp, rbp`: スタックポインタを関数開始時の位置に戻す
2. `pop rbp`: プッシュされた呼び出し元のベースポインタを復元
3. スタックが関数呼び出し前の状態に完全復元

**プロローグ・エピローグの完全なパターン:**
```nasm
function_start:
    ; === プロローグ ===
    push rbp                ; 1. 呼び出し元rbp保存
    mov rbp, rsp            ; 2. 新しいスタックフレーム設定
    
    ; === 関数本体 ===
    ; 実際の処理...
    
    ; === エピローグ ===
    leave                   ; 3. スタックフレーム復元
    ret                     ; 4. 呼び出し元に復帰
```

**なぜスタックフレームが必要？**

1. **関数間の独立性**
   - 各関数が独自のスタック領域を持つ
   - 他の関数の変数と干渉しない
   - 安全な関数呼び出しが可能

2. **ローカル変数の管理**
   ```nasm
   push rbp
   mov rbp, rsp
   sub rsp, 32             ; 32バイトのローカル領域確保
   
   ; ローカル変数アクセス例:
   mov qword [rbp-8], rax  ; 1つ目のローカル変数
   mov qword [rbp-16], rbx ; 2つ目のローカル変数
   ```

3. **デバッガサポート**
   - GDBなどのデバッガがスタックトレースを正確に表示
   - 関数呼び出し階層の把握が容易
   - ブレークポイントでの変数検査が可能

**実行時のメモリ変化例:**
```
関数呼び出し前:
rsp: 0x7fff12345678  rbp: 0x7fff12345698

push rbp 実行後:
rsp: 0x7fff12345670  rbp: 0x7fff12345698
スタック: [0x7fff12345698] ← 保存されたrbp

mov rbp, rsp 実行後:
rsp: 0x7fff12345670  rbp: 0x7fff12345670
新しいスタックフレーム確立完了
```

#### 2. エラー条件の検査
```nasm
cmp rsi, 0                  ; check if divisor is zero
je .error                   ; if zero, jump to error handler
```

**ゼロ除算検出:**
- `cmp rsi, 0`: 除数(divisor)をゼロと比較
- `je .error`: ゼロの場合、エラーハンドラへジャンプ
- CPU フラグレジスタのZF(Zero Flag)を利用

**条件ジャンプの詳細:**
```nasm
; cmp命令の動作
cmp rsi, 0
; 内部的には: rsi - 0 を計算し、フラグを設定
; ZF = 1 (rsi == 0の場合)
; ZF = 0 (rsi != 0の場合)

je .error
; Jump if Equal: ZF == 1の場合ジャンプ
; ゼロ除算を確実に検出
```

#### 3. 正常な除算処理
```nasm
mov rax, rdi                ; dividend to rax
cqo                         ; sign extend rax to rdx:rax
idiv rsi                    ; signed division: rax = rax / rsi
```

**除算の準備:**
```nasm
mov rax, rdi                ; 被除数をraxに設定
```
- `rdi`: 第1引数 (被除数/dividend)
- `rax`: 除算命令用のレジスタ

**符号拡張処理:**
```nasm
cqo                         ; Convert Quad to Oct
```

**CQO命令の詳細解説:**

**CQO (Convert Quad to Oct) の基本動作:**
- `rax` レジスタ（64ビット）の符号ビットを `rdx` に拡張
- 64ビット → 128ビット符号拡張を実行
- `rdx:rax` レジスタペアで128ビット値を構成
- 符号付き除算（`idiv`）に必要な前処理

**なぜCQOが必要なのか:**
```nasm
idiv rsi                    ; 128ビット ÷ 64ビット = 64ビット
```
- `idiv` 命令は128ビット被除数を期待
- 被除数は `rdx:rax` レジスタペアで表現
- `rdx` に適切な符号拡張値が必要
- `cqo` により正しい128ビット値を準備

**符号拡張の動作例:**
```
正数の場合:
rax = 0x000000000000000F (15)
cqo実行後:
rdx = 0x0000000000000000
rax = 0x000000000000000F

負数の場合:
rax = 0xFFFFFFFFFFFFFFF1 (-15)
cqo実行後:
rdx = 0xFFFFFFFFFFFFFFFF
rax = 0xFFFFFFFFFFFFFFF1
```

**符号付き除算実行:**
```nasm
idiv rsi                    ; Integer Division (signed)
```

**IDIV命令の動作:**
- 入力: `rdx:rax` (128ビット被除数), `rsi` (64ビット除数)
- 出力: `rax` (商), `rdx` (余り)
- 符号付き整数除算を実行
- ハードウェアレベルで高速実行

**除算結果の格納:**
```
例: safe_divide(17, 3)
rdx:rax = 0x0000000000000000:0x0000000000000011 (17)
rsi = 0x0000000000000003 (3)

idiv実行後:
rax = 0x0000000000000005 (商: 5)
rdx = 0x0000000000000002 (余り: 2)
```

#### 4. 正常終了 - leave命令による自動復元
```nasm
leave
ret
```

**関数エピローグの詳細解説:**

**leave命令の内部動作:**
```nasm
leave                       ; この1命令は以下と完全に等価:
; mov rsp, rbp             ; 1. スタックポインタ復元
; pop rbp                  ; 2. ベースポインタ復元
```

**leave命令が実行する処理:**

1. **スタックポインタの復元 (mov rsp, rbp)**
   ```
   実行前: rsp = 現在位置, rbp = フレーム開始位置
   実行後: rsp = rbp (フレーム開始位置に戻る)
   ```
   - 関数内で使用したスタック領域を一気に解放
   - ローカル変数や一時的なデータがクリアされる
   - スタックポインタが関数開始時の位置に戻る

2. **ベースポインタの復元 (pop rbp)**
   ```
   実行前: スタック先頭に保存された呼び出し元のrbp
   実行後: rbp = 呼び出し元の元のrbp値
   ```
   - 関数開始時に`push rbp`で保存した値を復元
   - 呼び出し元関数のスタックフレームを復活
   - ネストした関数呼び出しでも正確に復元

**メモリ状態の変化:**
```
leave実行前:
┌─────────────┐ ← 高位アドレス
│ 呼び出し元  │
├─────────────┤
│ 保存されたrbp│ ← この値をrbpに復元
├─────────────┤ ← 現在のrbp
│ 関数内で    │
│ 使用した    │
│ データ      │ ← この領域が解放される
├─────────────┤ ← 現在のrsp
│             │
└─────────────┘ ← 低位アドレス

leave実行後:
┌─────────────┐ ← 高位アドレス
│ 呼び出し元  │
├─────────────┤ ← 復元されたrbp (呼び出し元)
│             │ ← rsp位置 (関数呼び出し前に戻る)
└─────────────┘ ← 低位アドレス
```

**ret命令の動作:**
```nasm
ret                         ; 呼び出し元への復帰
```
- スタックから戻りアドレスを`pop`
- そのアドレスに`jmp`
- 関数呼び出し元の次の命令から実行継続

**完全な関数呼び出し・復帰サイクル:**
```
1. 関数呼び出し (call):
   - 戻りアドレスをスタックにpush
   - 関数の開始アドレスにjump

2. 関数開始 (プロローグ):
   - push rbp    ; 呼び出し元rbp保存
   - mov rbp, rsp ; 新フレーム設定

3. 関数処理:
   - 実際のタスク実行

4. 関数終了 (エピローグ):
   - leave       ; スタックフレーム完全復元
   - ret         ; 呼び出し元に復帰
```

**leave使用の利点:**

1. **コードの簡潔性**
   ```nasm
   ; leave使用 (1命令)
   leave
   
   ; 手動復元 (2命令)
   mov rsp, rbp
   pop rbp
   ```

2. **エラー防止**
   - 復元処理の順序間違いを防ぐ
   - 手動実装での`mov`と`pop`の順序ミスを回避
   - 標準的なパターンなので可読性が高い

3. **デバッガ互換性**
   - 標準的な関数フレーム構造
   - GDBなどのデバッガが正確にスタックトレース表示
   - プロファイラツールとの互換性

**最適化との関係:**
```nasm
; フレームポインタ不要な場合 (-fomit-frame-pointer)
simple_function:
    ; push rbp, mov rbp, rsp は省略
    ; 直接処理
    ret           ; leave不要

; フレームポインタ必要な場合
complex_function:
    push rbp      ; 必須
    mov rbp, rsp  ; 必須
    ; 処理...
    leave         ; 必須
    ret
```

このように`leave`命令は、関数のスタックフレーム管理を効率的かつ安全に行うための重要な命令です。

### 5. エラーハンドリング実装

#### `.error:` ラベルの詳細解析
```nasm
.error:
    push rax                    ; preserve registers
    call __errno_location wrt ..plt
    mov qword [rax], 22         ; set errno to EINVAL (22)
    pop rax
    mov rax, -1                 ; return error value
    leave
    ret
```

#### レジスタ保存
```nasm
push rax                    ; preserve registers
```

**なぜレジスタ保存が必要？**
- `__errno_location` 呼び出しで `rax` が破壊される
- 元の値を保持する必要がある（今回は実際には使用しないが、良い実践）
- 関数呼び出し規約の遵守

#### errno設定の仕組み
```nasm
call __errno_location wrt ..plt
mov qword [rax], 22         ; set errno to EINVAL (22)
```

**__errno_location関数:**
- glibc提供のシステム関数
- 現在のスレッドのerrno変数のアドレスを返す
- マルチスレッド対応のerrno実装

**PLT (Procedure Linkage Table):**
```nasm
wrt ..plt                   ; Position-independent code
```

**PLTの詳細メカニズム:**

PLT (Procedure Linkage Table) は動的リンクにおける重要な仕組みです：

1. **動的リンクの必要性**
   ```nasm
   call __errno_location    ; 直接呼び出し（不可能）
   call __errno_location wrt ..plt  ; PLT経由（正しい方法）
   ```
   - `__errno_location`は共有ライブラリ(glibc)内の関数
   - 実行時までアドレスが確定しない
   - PLTが実行時アドレス解決を担当

2. **PLTの動作原理**
   ```
   コンパイル時:
   アプリケーション → PLT エントリ → (未解決)
   
   実行時初回呼び出し:
   アプリケーション → PLT → 動的リンカ → 実際の関数
                              ↓
                         GOTにアドレス記録
   
   2回目以降:
   アプリケーション → PLT → GOT → 実際の関数
   ```

3. **wrt ..pltディレクティブ**
   ```nasm
   ; NASMの位置独立コード指定
   wrt ..plt    ; "with respect to PLT"
   ```
   - NASMに対してPLT経由でのアドレス解決を指示
   - Position Independent Code (PIC) を生成
   - 共有ライブラリとして利用可能なコードを作成

4. **GOT (Global Offset Table) との連携**
   ```
   PLTエントリの構造:
   ┌─────────────────┐
   │ jmp [GOT+offset]│ ← 初回は動的リンカへ
   │ push index      │    2回目以降は直接関数へ
   │ jmp resolver    │
   └─────────────────┘
   ```

5. **遅延バインディング (Lazy Binding)**
   ```c
   // 初回呼び出し時のみ解決
   call __errno_location wrt ..plt
   // ↓ 動的リンカが実際のアドレスを解決
   // ↓ GOTにアドレスを保存
   // ↓ 以降の呼び出しは高速化
   ```

6. **セキュリティと最適化**
   ```nasm
   ; PLT使用の利点:
   ; - ASLR (Address Space Layout Randomization) 対応
   ; - 共有ライブラリの効率的な利用
   ; - メモリ使用量の削減
   ```

**実際のメモリレイアウト:**
```
実行時メモリ配置:
┌──────────────┐ ← 低位アドレス
│ .text section│   (実行コード)
├──────────────┤
│ .plt section │   (PLTエントリ群)
├──────────────┤
│ .got section │   (GOTテーブル)
├──────────────┤
│ 共有ライブラリ │   (glibc等、高位アドレス)
└──────────────┘
```

- 動的リンク用のアドレス解決
- 共有ライブラリとの適切な連携  
- アドレス独立コード(PIC)の実現

**エラーコードの設定:**
```nasm
mov qword [rax], 22         ; EINVAL = 22
```

**EINVAL (Invalid argument):**
- エラーコード22の意味
- 無効な引数が渡された場合
- ゼロ除算は「無効な除数」として適切

**標準エラーコード一覧:**
```c
#define EINVAL    22    /* Invalid argument */
#define EDOM      33    /* Math argument out of domain */
#define ERANGE    34    /* Math result not representable */
#define EFAULT    14    /* Bad address */
```

#### レジスタ復元と戻り値設定
```nasm
pop rax
mov rax, -1                 ; return error value
```

**エラー時の戻り値:**
- `-1`: 標準的なエラー戻り値
- C標準ライブラリの慣例に従う
- 正常な除算結果と明確に区別可能

### エラーハンドリングパターンの比較

#### ft_write.sのエラーハンドリング
```nasm
.error:
    neg rax             ; make error code positive
    push rax            ; save error code
    call __errno_location wrt ..plt
    pop rdx             ; restore error code
    mov [rax], rdx      ; set errno
    mov rax, -1         ; return -1
```

#### practice7.sのエラーハンドリング
```nasm
.error:
    push rax                    ; preserve registers
    call __errno_location wrt ..plt
    mov qword [rax], 22         ; set errno to EINVAL (22)
    pop rax
    mov rax, -1                 ; return error value
```

**相違点の分析:**

1. **エラーコードの扱い**
   - ft_write: システムコールからのエラーコードを使用
   - practice7: 固定のエラーコード(EINVAL)を設定

2. **エラー情報の取得方法**
   - ft_write: syscallの戻り値からエラー情報を取得
   - practice7: 事前にエラー条件を検出して対応

3. **共通パターン**
   - `__errno_location` の呼び出し
   - PLTを通じた動的リンク
   - 戻り値 -1 の設定

### 実行フローの追跡

#### 正常実行の例 (17 / 3)
```
初期状態:
- rdi = 17 (被除数)
- rsi = 3 (除数)

実行フロー:
1. cmp rsi, 0        ; 3 != 0, ZF = 0
2. je .error         ; ジャンプしない
3. mov rax, rdi      ; rax = 17
4. cqo               ; rdx = 0, rax = 17
5. idiv rsi          ; rax = 5, rdx = 2
6. leave/ret         ; 戻り値 rax = 5
```

#### エラー実行の例 (10 / 0)
```
初期状態:
- rdi = 10 (被除数)
- rsi = 0 (除数)

実行フロー:
1. cmp rsi, 0        ; 0 == 0, ZF = 1
2. je .error         ; .error にジャンプ
3. push rax          ; レジスタ保存
4. call __errno_location ; errno アドレス取得
5. mov [rax], 22     ; errno = EINVAL
6. pop rax           ; レジスタ復元
7. mov rax, -1       ; 戻り値 = -1
8. leave/ret         ; エラー戻り値 -1
```

## 学習効果

### この練習で身につくスキル

1. **エラーハンドリング設計**
   - 事前条件の検証
   - エラー状態の適切な報告
   - 標準的なエラー処理パターン

2. **条件分岐プログラミング**
   - 比較命令の活用
   - 条件ジャンプの適切な使用
   - プログラムフローの制御

3. **システムインターフェース**
   - errno機構の理解
   - 標準ライブラリとの連携
   - API設計の原則

### 堅牢性の向上

#### Before (エラーチェックなし)
```nasm
unsafe_divide:
    mov rax, rdi
    cqo
    idiv rsi                ; ゼロ除算で実行時エラー
    ret
```

**問題点:**
- ゼロ除算でプログラムクラッシュ
- 予期しない動作
- デバッグ困難

#### After (エラーチェック付き)
```nasm
safe_divide:
    cmp rsi, 0
    je .error               ; 安全なエラー処理
    mov rax, rdi
    cqo
    idiv rsi
    ret
.error:
    ; 適切なエラー処理
```

**改善点:**
- 確実なエラー検出
- 適切なエラー報告
- プログラムの安定性向上

## 発展的な実装

### 1. より包括的なエラーチェック
```nasm
advanced_divide:
    ; NULLポインタチェック
    test rdi, rdi
    jz .null_error
    
    ; オーバーフローチェック
    cmp rdi, 0x8000000000000000  ; LONG_MIN
    jne .normal_check
    cmp rsi, -1
    je .overflow_error
    
.normal_check:
    cmp rsi, 0
    je .zero_div_error
    
    ; 正常な除算処理
    mov rax, rdi
    cqo
    idiv rsi
    ret

.null_error:
    call __errno_location wrt ..plt
    mov qword [rax], 14         ; EFAULT
    mov rax, -1
    ret

.zero_div_error:
    call __errno_location wrt ..plt
    mov qword [rax], 22         ; EINVAL
    mov rax, -1
    ret

.overflow_error:
    call __errno_location wrt ..plt
    mov qword [rax], 34         ; ERANGE
    mov rax, -1
    ret
```

### 2. 浮動小数点対応版
```nasm
safe_float_divide:
    ; 浮動小数点ゼロ除算チェック
    ucomisd xmm1, [zero_double]
    je .float_error
    
    divsd xmm0, xmm1
    ret

.float_error:
    call __errno_location wrt ..plt
    mov qword [rax], 33         ; EDOM
    ; NaN を返す
    movsd xmm0, [nan_value]
    ret

section .data
zero_double: dq 0.0
nan_value: dq 0x7FF8000000000000  ; quiet NaN
```

### 3. デバッグ情報付き版
```nasm
debug_divide:
    push rbp
    mov rbp, rsp
    sub rsp, 16                 ; ローカル変数用
    
    ; 引数をローカル変数に保存
    mov [rbp-8], rdi            ; dividend
    mov [rbp-16], rsi           ; divisor
    
    ; デバッグ出力
    lea rdi, [debug_msg]
    mov rsi, [rbp-8]
    mov rdx, [rbp-16]
    call printf
    
    ; エラーチェック
    cmp qword [rbp-16], 0
    je .error
    
    ; 除算実行
    mov rax, [rbp-8]
    cqo
    idiv qword [rbp-16]
    
    add rsp, 16
    leave
    ret

.error:
    lea rdi, [error_msg]
    call printf
    ; エラー処理...

section .data
debug_msg: db "Dividing %ld by %ld", 10, 0
error_msg: db "Error: Division by zero!", 10, 0
```

## よくある間違いとデバッグ

### 1. エラーチェック漏れ
```nasm
; 間違い: エラーチェック忘れ
unsafe_divide:
    mov rax, rdi
    cqo
    idiv rsi                    ; ゼロ除算でクラッシュ
    ret
```

### 2. 符号拡張忘れ
```nasm
; 間違い: cqo なし
wrong_divide:
    cmp rsi, 0
    je .error
    mov rax, rdi
    ; cqo が抜けている
    idiv rsi                    ; 不正な結果
    ret
```

### 3. レジスタ破壊
```nasm
; 間違い: レジスタ保存なし
.error:
    ; push rax が抜けている
    call __errno_location wrt ..plt
    mov qword [rax], 22
    ; raxの元の値が失われる
    ret
```

## 実際の利用例

### C言語との連携
```c
// main.c
extern long safe_divide(long dividend, long divisor);

#include <stdio.h>
#include <errno.h>

int main() {
    long result;
    
    // 正常なケース
    result = safe_divide(20, 4);
    printf("20 / 4 = %ld\n", result);
    
    // エラーケース
    errno = 0;
    result = safe_divide(10, 0);
    if (result == -1 && errno == 22) {
        printf("Error: Division by zero detected\n");
    }
    
    return 0;
}
```

### エラー処理の統一
```c
#define CHECK_DIVIDE(dividend, divisor, result) do { \
    errno = 0; \
    result = safe_divide(dividend, divisor); \
    if (result == -1 && errno != 0) { \
        fprintf(stderr, "Division error: %s\n", strerror(errno)); \
        return -1; \
    } \
} while(0)

int calculator() {
    long result;
    CHECK_DIVIDE(100, 5, result);
    printf("Result: %ld\n", result);
    return 0;
}
```

## システムでの重要性

この実装により以下が理解できます：

1. **信頼性の高いソフトウェア開発**
   - 予期しない入力への対応
   - 適切なエラー報告機構
   - プログラムクラッシュの防止

2. **標準的なエラーハンドリング**
   - errno機構の実装方法
   - C標準ライブラリとの互換性
   - クロスプラットフォーム対応

3. **デバッグとメンテナンス**
   - エラー原因の特定支援
   - 問題の早期発見
   - 運用時の安定性向上

この練習により、実用的なシステムプログラミングに必要なエラーハンドリング技術が身につき、堅牢なアプリケーション開発能力が向上します。