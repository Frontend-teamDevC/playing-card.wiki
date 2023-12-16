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
[ポーカーシーケンス図](https://mermaid.live/edit#pako:eNpNkstu00AUhl8lmnXq-JLYsRdIbZ22G1awwu5iak8SC18iZwKENBLxSCihQgUkUgFCsEBUUFFEukBCqDzMkUG8BeOJkzCrmf985zuydUbIS3yCLNQOk_teF6e0ctt24wo_2w5kC2A_gb3_Oz_Jz08OK1tbNyo7jk1wSFLIXvz-9iO_fH24xHdE9RjYHNgnyD4AuwI2A_YKGAM2Pd51gL0RugvILsRllp-eweR5fjqH7Emp2V1pXgL7IlrPNg7b-T8vO-yyI_slpFcbvOWsw5JtreyfRfxsw-4567Bk9wS7zx3fgZ2L0hTYI8g-bnz7gjngvW-XHphc_nm6yK_5d13D5B1MvubTx_lsUfIHgt9GVRSRNMKBz__8qCi5iHZJRFxk8auP07sucuMx5_CAJreGsYcsmg5IFQ16PqbEDnAnxRGy2jjs87SHY2SN0ANkqVpT0hpyXW9oclOW64ZSRUNkKYoh1fW6bqqmZhimKRvjKnqYJFwhSw0huCNeyynED2iS3lyuhtiQ1eSWqKwHhwn2SVrMpsNeAXeCPuWwl8TtoFPkgzTkcZfSXt-q1Yqy1Alod3AkeUlU6wd-sXTde6Ze01W9iVWN6IaGG5rme0eK2WyrdaXtG7KiYjQej_8BOa8exQ)<br>
[ポーカーアクションシーケンス図](https://mermaid.live/edit#pako:eNrFVV1v0mAU_ivkvUagUAr0YjfOS42Jd4abjhZohBZLWcSFhPZ1EyzLpgngvtVNcV9Mh4lm6vwxJ4XtX_i-LeCysY9sSyS9aM_X85znhHOmUEIVJcSjvPS0ICkJaVwWUpqQjSse8ssJmi4n5Jyg6J6HGaEoaWft45KQGWW_q2azBUXWi3HFdboF7oyNuRm8B3AD8CaYG4A7gKtgvjmenu39brvhD1Rd8qiTkuY5Lx4vAMaAK2DU3EQw6mDWwLQugFwC_AvwNpjbzgtFteeaYLy25xpO5mhse_4F4CbgHQd-g-Ya28Hu6iIY5NkYUdchBWb1UkZOVVwHvOu00xz2db4Op4js_ZOibAA2wGzRT3OPfpqdPjPqcrLMA-edaLXZd1G6bTA_0BTzO-AWVZiMw_jRfbUKxsKoBobzpYT-sT9N-kRYd7lsV1YIUsjRre1QWwP8EbAFeAbM9ZPqHb3_TCS2Xx5cZao3Us-emQWjc4P2zT8O684FvbO9-lZvqX2rXQ9g_0fLeAvwPKl1ybgPa7c75z7qNTo-web6c3ZzCHwZzE8XD7zbtsBYB2PtDJVat2p1l3fp4pneOW6QsCb5P9rWylF5mnq_HtjtxauIseJq0Jvdtw_JBjukYGS0lRm7un_uHhvADNMJj0EFh8c8Eeltn6LRtt99s-crw7KX0-o2vtBCBlmXc_09bbRJl3bLuupeN2q91k_bqruERhWskWq0YdNCXpSVtKwgi-SGTVGEONLTUlaKI568ioL2JI7iSonECQVdfVRUEojXtYLkRYWcKOiDe4f4pJDJEyu5XYifQs8QH435wizHRCPRMBOIcuGYFxURH-J8kQAb41hiD7HEUfKi56pKCgR80XCQjYQjXJAJMyzDOMUeOz4XURJlXdXuuwfXubsDFvccz5BERhVESaM89GKOBqfkvE6CE6qSlFPUXtAyxJzW9Vye9_up25eS9XRhwpdQs_68LKbJKU5Pxjg_F-SiQjAkcZGQEA6FxMQEE4smgyyTFCMBJiigUqn0F-YK-fY)


## Speed
[Speed](https://mermaid.live/edit#pako:eNptUm1r01AU_iuX-7ktbdJlST4Itt2Lgn7RL5r0Q0huXbHJHWmCzljYTTa2kQ5lYIeiTKlMh65sCqIy_TOHZPRfeJvUjorhcjic8zzPeckJsEktglXc6tBH5prheuhuQ3cQ_65r6V6cvj4db-8n36MmKhavoZp2-WsEbD8Pc7-ZY2tZtq5B-AnCY4i-QrQL0WbuI56C8AtEFxC9HQ_i5EM8pdUzWiOYiQIbpS_OktNDYB_Hm8PLb6-AvYQw_hscTQpMdPYgPEj7DNgQ2DGwLY4BFvdy2dw2MvGn6B7pcrukzajps-fJzk8ukPzeTk-Opr0sZfBlDaJDiD5D-B4i_i6oC9EOhMOMejKxrP-P0lRgOR_mfy3cptysBMn5OZ8x2eV6_blWV-ZaXZ0unldKR_HViOwoHfzgO0jiN8DeNeepWYkbWjo4A8YXtXW10vBg9qtyympGuRnUqeO1HZ8g6qKaYT5EHkU2vwbUJR1iej1cwDZxbaNt8fsIJlwde2vEJjpWuWuRluF3PB3rzgRq-B69s-GYWPVcnxSwv24ZHmm0jQeuYWO1ZXS6PLpuOFgN8GOsVspiSRFkWZAkQamIolwt4A2sFhWlVBUrC9VydaEsyJIi9Qr4CaVcolxSJEmU5UWpoiiLgiAomd79LJkXJVbbo-6t_KSzy-79AS9cQSQ)