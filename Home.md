## proxyが内部で保持するもの
- (login srv) map[WorldServerId]ActualAddr
- (world srv) map[ChannelServerId]ActualAddr

## managerが保つデータ
- 各サーバーの listen port
- ↑にある acutual addr へのmap（取得は login serverだけど、使うのは world serverなど）

## managing data の受け渡しの流れ
（仕様）managing dataは大規模なメンテナンスでもない限り、変更されることはない

- (login srv) acutualからaddr一覧をうけとる
- (login srv) manager へのchannelをつかって、そのデータを送る
- (manager) 保存する

## client が接続を切り替える流れ
- (login srv) create (select world id) => (actual addr) map
- (client) send select world packet
- (login srv) start listen world server for (client)
- (login srv) create (listen addr) => (select world id) map
- (client) connect to (listen addr)

```go
func (s *Server) ResolveActualAddr() (*net.TCPAddr, error) {
    // ここで actual の接続先を決める
}
```