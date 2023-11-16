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