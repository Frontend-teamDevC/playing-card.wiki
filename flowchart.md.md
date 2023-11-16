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

https://mermaid.live/edit#pako:eNqNlF1r01AYx79KyIUobMh2WdzENutebbd1N5L0IjanrpAmkiXIyArNiS_p2k46mIO6Fx0DBaUDdzOx4od5TFyv9hU8OcmapqzTXCR5nvN__uc5v5MTky2oEmITbFFWXxTWRU1n1jhBYcj1iPdqVa9h9d60AO-6zqF3cOw23uWZ8fFpJsl7O-_BavmDVqdnXXjbR_mgLkkFKR7wF7C7YNfAavReNQHXADcA10NZiso4c1kWN5FGTAD_ovrzSiDgqGCLmSvp5D4z4Id3r7ot76jtdvfAepuPy3O6qEjkmeY5JMpx5yEppxpPZUReZqPVTLrVJnOHGTmZXz80oaFpSJGQ5vcaGU3c963CGWeodt4E_B3wOeATsM4mJwA7gLfd0zZYL6-6x-G650PfJ2iD3Bf4PqDLbx-IdT6uyqj-QmK5jLrFJINMOsZw8V8M00MMl0y3fujt7bvOqdtpV-KiPr3H_08vcFikDpkRND6B1YwBycSAZCMgpDmwPubjKgokHeSWwlxYcT0d84AJv41-hoC-vWRq6oaaZZ6uq-k6r6OdGeUwfYNBNiiZpSVh03M0CNtZDk5bECzQYCUCMHhALz87fzr7YQ_ZQBkEKzRYNb2D6u-fOwPntuHVSPeEeh2sesR7NcY7Z6ZURS8pBno4NE5Jr90F--R6s3-A_RXwGdgO2G0_iS_uBTW5mGcyngyMBIUdY8tIK4slifyQTF8jsPo6KiOBTZBXCRVFQ9YFVlAqRCoauprbVApsQtcMNMYazyVRR1xJfKaJZTZRFOUNVPkLaakPjw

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