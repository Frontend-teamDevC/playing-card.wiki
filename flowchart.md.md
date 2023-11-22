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

[War シーケンス図]
(https://mermaid.live/edit#pako:eNqlU8tu00AU_ZVo1mlDEkhbL5Bokr4kVrCLvZj6EVskduRMiCrbEmNXaoKzKSKtQC2tRAVCoSmqQEgof3Nlq6z6C4ztPIEFqJZtzZx7zpm5M_daSDQkGXFIqRltUcUmST0t8XqKPY8q4F6DNwLvHOgw6JyGJ2dB70hILS09TK3Pgj-P_OCjLySi9TharIRdPzy5BOqD2w3OvwIdgDuI-V1wX2XDd2-Dgx9A34xlxVhWsqakYPQdaJ9Rw6vXNyPPSWilmGa3Nd0uV8A7Bu8zuBfgXUQi2ptfIt6eB15HWJDWjKZsb1TC_rd_40smbtubCVSOofFkY36yaYF3EMndy4VM6VU49IG-B_oB6D64bOzfjs6cxJuFGWpv3c1jP3479nZis1WZs4lOfz7J29EhO_nJ3QyCl-xmO8wyudOxw7Y1JfxnJsU7GEzS2GHiF2GPAj2eUScu0eb7X36vip1ZVbDvz7oYBv5p0PkkLLDjQoh-f-HfXLNzORRQGtVls441ifWHFal5RFS5LvOIY0MJm894xOsO4-EWMZ7s6SLiiNmS06jVkDCRSxqumriOOAXXmlO0LGnEMKdgzcCSzKYWInuNqBOrWpMwS9HQFa0a4S2zxmCVkEaTy2Si8HJVI2prd1k06pmmJkVtqz5fK2QKucIqzuXlwkoeP8jnJXE3u7aq5O5nFWnlXjaHkeOkkRyv_zhp-7j7nV9m3PVZ)

## Poker
```mermaid
```

## Speed
```mermaid
```