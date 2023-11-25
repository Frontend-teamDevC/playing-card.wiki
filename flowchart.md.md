## 全体のシーケンス図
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

[Blackjack シーケンス図](https://mermaid.live/edit#pako:eNqNlF1r01AYx79KyIUobMh2WdzENutebbd1N5L0IjanrpAmkiXIyArNiS_p2k46mIO6Fx0DBaUDdzOx4od5TFyv9hU8OcmapqzTXCR5nvN__uc5v5MTky2oEmITbFFWXxTWRU1n1jhBYcj1iPdqVa9h9d60AO-6zqF3cOw23uWZ8fFpJsl7O-_BavmDVqdnXXjbR_mgLkkFKR7wF7C7YNfAavReNQHXADcA10NZiso4c1kWN5FGTAD_ovrzSiDgqGCLmSvp5D4z4Id3r7ot76jtdvfAepuPy3O6qEjkmeY5JMpx5yEppxpPZUReZqPVTLrVJnOHGTmZXz80oaFpSJGQ5vcaGU3c963CGWeodt4E_B3wOeATsM4mJwA7gLfd0zZYL6-6x-G650PfJ2iD3Bf4PqDLbx-IdT6uyqj-QmK5jLrFJINMOsZw8V8M00MMl0y3fujt7bvOqdtpV-KiPr3H_08vcFikDpkRND6B1YwBycSAZCMgpDmwPubjKgokHeSWwlxYcT0d84AJv41-hoC-vWRq6oaaZZ6uq-k6r6OdGeUwfYNBNiiZpSVh03M0CNtZDk5bECzQYCUCMHhALz87fzr7YQ_ZQBkEKzRYNb2D6u-fOwPntuHVSPeEeh2sesR7NcY7Z6ZURS8pBno4NE5Jr90F--R6s3-A_RXwGdgO2G0_iS_uBTW5mGcyngyMBIUdY8tIK4slifyQTF8jsPo6KiOBTZBXCRVFQ9YFVlAqRCoauprbVApsQtcMNMYazyVRR1xJfKaJZTZRFOUNVPkLaakPjw)

## War

```mermaid
flowchart TD
    A[ゲームの初期化] --> B[ゲーム開始]
    B --> C[手札から場にカードを1枚出す]
    C --> D{カードスコアの比較}
    D --> |win|E[プレイヤーがカードをゲット]
    D --> |lose|F[CPUがカードをゲット]
    D --> |draw|G
    E --> G
    F --> G
    G{山札のカード枚数 > 0} --> |true|H
    G --> |false|I
    H[山札から手札にカード1枚を加える] --> I
    I{手札のカード枚数 > 0} --> |true|C
    I --> |false|J{プレイヤーの所持枚数 > CPUの所持枚数}
    J --> |true|K[プレイヤーの勝利]
    J --> |false|L[プレイヤーの敗北]
```

## Poker
[ポーカーシーケンス図] (https://mermaid.live/edit#pako:eNpNkstu00AUhl8lmnXq-JLYsRdIbZ22G1awwu5iak8SC18iZwKENBLxSCihQgUkUgFCsEBUUFFEukBCqDzMkUG8BeOJkzCrmf985zuydUbIS3yCLNQOk_teF6e0ctt24wo_2w5kC2A_gb3_Oz_Jz08OK1tbNyo7jk1wSFLIXvz-9iO_fH24xHdE9RjYHNgnyD4AuwI2A_YKGAM2Pd51gL0RugvILsRllp-eweR5fjqH7Emp2V1pXgL7IlrPNg7b-T8vO-yyI_slpFcbvOWsw5JtreyfRfxsw-4567Bk9wS7zx3fgZ2L0hTYI8g-bnz7gjngvW-XHphc_nm6yK_5d13D5B1MvubTx_lsUfIHgt9GVRSRNMKBz__8qCi5iHZJRFxk8auP07sucuMx5_CAJreGsYcsmg5IFQ16PqbEDnAnxRGy2jjs87SHY2SN0ANkqVpT0hpyXW9oclOW64ZSRUNkKYoh1fW6bqqmZhimKRvjKnqYJFwhSw0huCNeyynED2iS3lyuhtiQ1eSWqKwHhwn2SVrMpsNeAXeCPuWwl8TtoFPkgzTkcZfSXt-q1Yqy1Alod3AkeUlU6wd-sXTde6Ze01W9iVWN6IaGG5rme0eK2WyrdaXtG7KiYjQej_8BOa8exQ)
```mermaid
```

## Speed
```mermaid
```