# 懐かしいもの（仮）

コンセプト。懐かしいという感情を最大限に引き出すことができるプラットフォームを作る。

# ドメインモデル

```mermaid
---
title: Domain Diagram
---
classDiagram
  User "1" -- "n" Content
  User "1" -- "1" Vote
  Vote "1" -- "1" Content
  User "1" -- "1" Role
  class Content {
    <<Entity>>
    name
    description
    totalScore()
  }
  class User {
    <<Entity>>
  }
  class Vote {
    <<Value>>
  }
  class Role {
    <<Value>>
  }
```

# 技術的情報
## API

[API一覧](https://github.com/nooneMona/natsukasiimono/wiki/API%E4%B8%80%E8%A6%A7)