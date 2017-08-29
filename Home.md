## proxyが内部で保持するもの

### LoginProxyServer が内部で保持する
- map[WorldServerId]ActualAddr

### WorldProxyServer が内部で保持する
- map[ChannelServerId]ActualAddr

### ChannelProxyServer が内部で保持する

## 異なるサーバー間でやりとりする必要のあるデータ（managerが保つデータ）

- 各サーバーの listen port
- ↑にある acutual addr へのmap（取得は login serverだけど、使うのは world serverなど）

## managing data の受け渡しの流れ
managing dataは大規模なメンテナンスでもない限り、変更されることはないので、一度取得したら終了までreadonlyとして保持する

- (login srv) acutualからaddr一覧をうけとる
- (login srv) manager へのchannelをつかって、そのデータを送る
