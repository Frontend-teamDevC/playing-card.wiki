## 全体フローチャート
* Subがついているものはサブアクティビティ

```mermaid
flowchart TD
    A(メインページ) -->|ユーザー名入力| B(モードセレクトページ)
    B --> C{ゲームモードを選択}
    C -->D[Sub:Blackjack]
    C --> E[Sub:War]
    C --> F[Sub:Poker]
    C --> G[Sub:Speed]    
    D --> H[ゲームのリザルト表示]
    E --> H
    F --> H
    G --> H
    H --> I{Continue?}
    I --> |Yes| J[同じゲームモード]
    I --> |No| B
    J --> ...
```

## Blackjack
```mermaid
flowchart TD
    A[所持金を初期化] --> B[掛け金の選択]
    B --> C[カードが配られる]
    C --> D{Playerのターン}
    D --> | Hit | E[カードを１枚引く]
    D --> | Stand | F[Dealerのターン]
    D --> | Double | G[掛け金2倍 & カードを１枚引く]    
    D --> | Surrender | H[掛け金1/2倍]
    E --> I{スコアは21より多い？}
    I --> | Yes | J[Playerの負け]
    I --> | No | D
    I --> |No| B
    F --> | Hit | K[カードを１枚引く]
    F --> | Stand | L{勝敗判定}
    F --> | Double | M[掛け金2倍 & カードを１枚引く]
    K --> N{スコアは21より大きい？}
    N --> | Yes | O[Playerの勝ち]
    N --> | No | F
    L --> | Playerスコア < Dealerスコア | J
    L --> | Playerスコア == Dealerスコア | P[引き分け]
    L --> | Playerスコア > Dealerスコア | O
    G --> F
    H --> J
    P --> B
    J --> Q[Playerの所持金を計算]
    O --> Q
    Q --> R{最低掛け金が払えるか？}
    R --> | Yes | S{Continue?}
    R --> | No | T(モードセレクトページ)
    S --> | Yes | B
    S --> | No | T
```

## War
```mermaid
```

## Poker
```mermaid
```

## Speed
```mermaid
```