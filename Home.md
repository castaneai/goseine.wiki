## proxyが内部で保持するもの

### LoginProxyServer が内部で保持する
- map[WorldServerId]ActualAddr

### WorldProxyServer が内部で保持する
- map[ChannelServerId]ActualAddr

### ChannelProxyServer が内部で保持する

## 異なるサーバー間でやりとりする必要のあるデータ（managerが保つデータ）

- 各サーバーの listen port
- ↑にある acutual addr へのmap（取得は login serverだけど、使うのは world serverなど）