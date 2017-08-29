## proxyが内部で保持するもの
- (login srv) map[WorldServerId]ActualAddr
- (world srv) map[ChannelServerId]ActualAddr

## managerが保つデータ

- 各サーバーの listen port
- ↑にある acutual addr へのmap（取得は login serverだけど、使うのは world serverなど）

## managing data の受け渡しの流れ
managing dataは大規模なメンテナンスでもない限り、変更されることはないので、一度取得したら終了までreadonlyとして保持する

- (login srv) acutualからaddr一覧をうけとる
- (login srv) manager へのchannelをつかって、そのデータを送る
