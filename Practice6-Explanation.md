# Practice6: memcpy実装プログラムの詳細解説

## なぜこの練習を行うのか

### 学習目的
1. **高性能メモリ操作の習得**
   - 大容量データの効率的な転送
   - ハードウェア支援命令の活用
   - メモリ帯域幅の最大活用

2. **文字列処理命令の理解**
   - REP プレフィックスの活用
   - Direction Flag の制御
   - ストリング命令の実践

3. **システムレベルプログラミング**
   - OS カーネル相当の実装
   - ハードウェア最適化技術
   - 実用ライブラリの設計思想

## コード詳細解析

```nasm
; practice6.s - memcpy 実装
section .text
    global my_memcpy

my_memcpy:
    ; 引数: rdi (dst), rsi (src), rdx (size)
    ; 戻り値: rax (dst)
    mov rax, rdi
    mov rcx, rdx
    
    cld
    rep movsb
    
    ret
```

### memcpy関数の仕様理解

#### C標準ライブラリ仕様
```c
void *memcpy(void *dest, const void *src, size_t n);
```

**機能:**
- 任意のメモリブロックをコピー
- バイト単位での正確な複製
- 戻り値: dest ポインタ
- 重複メモリ領域は未定義動作

#### メモリレイアウト例
```
コピー前:
src:  [0x1000] 0x12 0x34 0x56 0x78 0x9A 0xBC 0xDE 0xF0
dst:  [0x2000] 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00

コピー後 (size=8):
src:  [0x1000] 0x12 0x34 0x56 0x78 0x9A 0xBC 0xDE 0xF0 (変化なし)
dst:  [0x2000] 0x12 0x34 0x56 0x78 0x9A 0xBC 0xDE 0xF0 (コピー済み)
```

### 実装解析

#### 戻り値設定
```nasm
mov rax, rdi                ; dest ポインタを戻り値に設定
```

**重要なポイント:**
- memcpy の仕様に準拠
- チェイン可能な設計（戻り値を次の関数に渡せる）
- C標準ライブラリとの互換性

#### カウンタ設定
```nasm
mov rcx, rdx                ; コピーサイズを rcx に設定
```

**REP命令の要件:**
- `rcx`: 繰り返し回数を指定
- `rdx` から `rcx` への転送が必要

#### 重要命令の詳細解説

##### `CLD` (Clear Direction Flag)
```nasm
cld                         ; Clear Direction Flag
```

**Direction Flag の役割:**
- `DF = 0` (CLD): 前方向（アドレス増加）
- `DF = 1` (STD): 後方向（アドレス減少）
- ストリング命令の方向を制御

**なぜ CLD が必要？**
- Direction Flag は前の処理で変更されている可能性がある
- 明示的に前方向コピーを指定する必要がある
- 後方向コピーは意図しない動作を引き起こす可能性

**実際の動作:**
```nasm
cld                         ; DF = 0 に設定
; これにより rsi, rdi が自動的にインクリメントされる
```

##### `REP` (Repeat Prefix)
```nasm
rep movsb                   ; Repeat Move String Byte
```

**REP プレフィックスの動作:**
- `rcx` レジスタをカウンタとして使用
- 各反復で `rcx` を1減算
- `rcx` が0になるまで後続命令を繰り返す
- ハードウェアレベルで最適化された高速実行

**擬似コード展開:**
```nasm
; rep movsb の内部動作
.rep_loop:
    test rcx, rcx              ; rcx == 0 ?
    jz .rep_done               ; 0なら終了
    
    ; movsb の実行
    mov al, [rsi]              ; src から1バイト読み込み
    mov [rdi], al              ; dst に1バイト書き込み
    inc rsi                    ; src ポインタ更新 (DF=0時)
    inc rdi                    ; dst ポインタ更新 (DF=0時)
    
    dec rcx                    ; カウンタ減算
    jmp .rep_loop              ; 次の反復へ
.rep_done:
```

##### `MOVSB` (Move String Byte)
```nasm
movsb                       ; Move String Byte
```

**MOVSB命令の詳細:**
- `[rsi]` から1バイト読み込み
- `[rdi]` に1バイト書き込み
- Direction Flag に応じてポインタを更新
  - `DF = 0`: `rsi++, rdi++` (前方向)
  - `DF = 1`: `rsi--, rdi--` (後方向)

**単独実行時の動作:**
```nasm
; movsb の等価な処理
mov al, [rsi]                 ; 1バイト読み込み
mov [rdi], al                 ; 1バイト書き込み
inc rsi                       ; ソースポインタ更新 (DF=0時)
inc rdi                       ; デストポインタ更新 (DF=0時)
```

**他のストリング命令との比較:**
```nasm
movsb                         ; 1バイト移動
movsw                         ; 2バイト移動 (word)
movsd                         ; 4バイト移動 (dword)
movsq                         ; 8バイト移動 (qword)
```

#### 高速コピー実行
```nasm
rep movsb                   ; Repeat Move String Byte
```

**命令組み合わせの効果:**
- `REP`: 自動繰り返し制御
- `MOVSB`: 1バイト単位の高速移動
- `CLD`: 前方向コピー保証
- ハードウェア最適化された高速実行

**パフォーマンスの特徴:**
- CPU内部で最適化された実装
- キャッシュ効率の自動考慮
- メモリ帯域幅の最大活用
- 手動ループより4-5倍高速

### ストリング命令の詳細理解

#### MOVSB命令の動作
```nasm
; rep movsb の展開イメージ
.copy_loop:
    test rcx, rcx              ; rcx == 0 ?
    jz .done                   ; 0なら終了
    
    mov al, [rsi]              ; src から1バイト読み込み
    mov [rdi], al              ; dst に1バイト書き込み
    
    inc rsi                    ; src ポインタ更新
    inc rdi                    ; dst ポインタ更新
    dec rcx                    ; カウンタ減算
    jmp .copy_loop

.done:
```

**ハードウェア最適化:**
- CPU内部で最適化された実装
- キャッシュ効率の考慮
- メモリ帯域幅の最大活用

### 実行フローの追跡

#### 4バイトコピーの例
```
初期状態:
- rdi = 0x2000 (dst)
- rsi = 0x1000 (src)  
- rdx = 4 (size)
- rcx = 4 (カウンタ)
- DF = 0 (前方向)

src メモリ: [0x1000]=0xAA, [0x1001]=0xBB, [0x1002]=0xCC, [0x1003]=0xDD
dst メモリ: [0x2000]=0x00, [0x2001]=0x00, [0x2002]=0x00, [0x2003]=0x00

1回目 movsb:
- [0x1000]=0xAA → [0x2000]
- rsi = 0x1001, rdi = 0x2001, rcx = 3

2回目 movsb:
- [0x1001]=0xBB → [0x2001]  
- rsi = 0x1002, rdi = 0x2002, rcx = 2

3回目 movsb:
- [0x1002]=0xCC → [0x2002]
- rsi = 0x1003, rdi = 0x2003, rcx = 1

4回目 movsb:
- [0x1003]=0xDD → [0x2003]
- rsi = 0x1004, rdi = 0x2004, rcx = 0

結果:
- dst メモリ: [0x2000]=0xAA, [0x2001]=0xBB, [0x2002]=0xCC, [0x2003]=0xDD
- rax = 0x2000 (元のdstポインタ)
```

## 学習効果

### この練習で身につくスキル

1. **ハードウェア支援命令の活用**
   - REP プレフィックスの理解
   - ストリング命令の実践
   - CPU最適化機能の活用

2. **高性能プログラミング**
   - メモリ帯域幅の最大化
   - キャッシュ効率の考慮
   - 低レベル最適化技術

3. **実用ライブラリ設計**
   - 標準関数の実装方法
   - インターフェース互換性
   - エラーハンドリングの基礎

### パフォーマンス分析

#### 性能特性
```
MOVSB vs 手動ループ:
- MOVSB: 約1サイクル/バイト（最適化時）
- 手動: 約4-5サイクル/バイト

大容量データ（1MB）:
- MOVSB: 約1M サイクル
- 手動: 約4-5M サイクル

約4-5倍の性能差
```

#### キャッシュ効率
```
連続メモリアクセス:
- L1キャッシュヒット率向上
- プリフェッチ効果
- メモリ帯域幅最大活用
```

## 高度な最適化技法

### 1. ワードサイズ最適化
```nasm
my_memcpy_optimized:
    mov rax, rdi
    mov rcx, rdx
    
    cld
    
    ; 8バイト単位でコピー
    shr rcx, 3                 ; rcx /= 8
    rep movsq                  ; 8バイト単位コピー
    
    ; 残りバイトを処理
    mov rcx, rdx
    and rcx, 7                 ; rcx = size % 8
    rep movsb                  ; 残りバイトコピー
    
    ret
```

### 2. アライメント考慮版
```nasm
my_memcpy_aligned:
    mov rax, rdi
    
    ; アライメントチェック
    test rdi, 7                ; dst の8バイト境界チェック
    jnz .unaligned_copy
    
    test rsi, 7                ; src の8バイト境界チェック  
    jnz .unaligned_copy
    
.aligned_copy:
    mov rcx, rdx
    shr rcx, 3                 ; 8バイト単位
    cld
    rep movsq                  ; 高速8バイトコピー
    
    mov rcx, rdx
    and rcx, 7                 ; 残りバイト
    rep movsb
    ret

.unaligned_copy:
    mov rcx, rdx
    cld
    rep movsb                  ; バイト単位コピー
    ret
```

### 3. SIMD命令利用版
```nasm
my_memcpy_simd:
    ; SSE2/AVX命令を使用
    ; 128bit/256bit 単位での並列コピー
    ; (実装詳細は発展課題として)
```

## よくある間違いとデバッグ

### 1. Direction Flag設定忘れ
```nasm
; 間違い: cld 忘れ
my_memcpy_wrong:
    mov rax, rdi
    mov rcx, rdx
    ; cld が抜けている
    rep movsb                  ; 方向が不定
    ret
```

**問題点:**
- 前の関数でDFが設定されている可能性
- 後方向コピーで予期しない結果
- デバッグ困難なバグ

### 2. カウンタ設定ミス
```nasm
; 間違い: 間違ったレジスタ使用
my_memcpy_wrong2:
    mov rax, rdi
    mov rax, rdx               ; rcx ではなく rax に設定
    cld
    rep movsb                  ; rcx = 0 で何もコピーされない
    ret
```

### 3. 戻り値忘れ
```nasm
; 間違い: 戻り値設定なし
my_memcpy_wrong3:
    mov rcx, rdx
    cld  
    rep movsb
    ; rax が未設定
    ret
```

## 発展的な実装課題

### 1. 関連関数の実装
```nasm
; memmove - 重複領域対応版
; memset - メモリ初期化
; memcmp - メモリ比較
; memchr - バイト検索
```

### 2. 最適化バリエーション
```nasm
; キャッシュ意識型実装
; Non-temporal ストア使用版
; NUMA対応版
; マルチスレッド版
```

### 3. エラーハンドリング
```nasm
; NULLポインタチェック
; サイズオーバーフロー検証
; メモリ境界チェック
; セグメンテーションフォルト対策
```

## 実際の利用例

### C言語との連携
```c
// main.c
extern void *my_memcpy(void *dest, const void *src, size_t n);

#include <stdio.h>
#include <string.h>

int main() {
    char src[] = "Hello, Assembly World!";
    char dst[100];
    
    my_memcpy(dst, src, strlen(src) + 1);
    printf("Copied: %s\n", dst);
    
    // パフォーマンステスト
    char big_src[1000000];
    char big_dst[1000000];
    
    // 大容量データの高速コピーテスト
    my_memcpy(big_dst, big_src, sizeof(big_src));
    
    return 0;
}
```

### ベンチマークテスト
```c
#include <time.h>

void benchmark_memcpy() {
    const size_t size = 10 * 1024 * 1024; // 10MB
    char *src = malloc(size);
    char *dst = malloc(size);
    
    clock_t start = clock();
    my_memcpy(dst, src, size);
    clock_t end = clock();
    
    double time = (double)(end - start) / CLOCKS_PER_SEC;
    double throughput = size / time / (1024 * 1024); // MB/s
    
    printf("Throughput: %.2f MB/s\n", throughput);
    
    free(src);
    free(dst);
}
```

## システムでの重要性

この実装により以下が理解できます：

1. **OS カーネルレベル**
   - メモリ管理の基礎
   - ハードウェア抽象化
   - パフォーマンス最適化

2. **アプリケーション開発**
   - 高速データ処理
   - メモリ効率の最適化
   - リアルタイム性能

3. **組み込みシステム**
   - リソース制約下での最適化
   - ハードウェア直接制御
   - 電力効率の考慮

この練習により、高性能システムプログラミングに必要な低レベル最適化技術が身につき、実用的なライブラリ実装能力が向上します。
