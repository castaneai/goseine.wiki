## managerが保つデータ
- (listen addr) => (select world id) map
- (select world id) => (actual addr) map
  - map[WorldServerId]ActualAddr
  - map[ChannelServerId]ActualAddr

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
- (world srv) resolve actual addr using (listen addr) => (select world id) => (actual addr)
- done.

```go
func (s *Server) ResolveActualAddr() (*net.TCPAddr, error) {
    // ここで actual の接続先を決める
}
```