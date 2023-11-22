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
    initilize[ゲームの初期化] 
    --> Start[ゲーム開始]
    --> putField[手札から場にカードを1枚出す]
    --> compareCard{カード強さを比較}
    compareCard --> |win|addPlayerBox[プレイヤーがカードをゲット]
    compareCard --> |lose|addEnemyBox[敵がカードをゲット]
    compareCard --> |draw|checkEmptyDeck
    addPlayerBox --> checkEmptyDeck
    addEnemyBox --> checkEmptyDeck
    checkEmptyDeck{デッキにカードは残っているか？} --> |はい|drawOne
    checkEmptyDeck{デッキにカードは残っているか？} --> |いいえ|checkEmptyHand

    drawOne[デッキからカードを１枚手札に加える] --> checkEmptyHand

    checkEmptyHand{手札にカードは残っているか？} --> |はい|putField
    checkEmptyHand{手札にカードは残っているか？} --> |いいえ|compareResult{所持しているカード枚数を比較}

    compareResult --> |win|win[プレイヤーの勝利]
    compareResult --> |lose|lose[プレイヤーの負け]
```

## Poker
```mermaid
```

## Speed
```mermaid
```