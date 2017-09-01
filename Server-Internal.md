## goroutines
- main (signal handling)
- accept clients

## proxy goroutines
- pipe (local conn -> actual conn)
- pipe (actual conn -> local conn)

## channel
- signal chan (OS -> server): sigterm などのシグナル受信用
- recv chan (client -> server)
- send chan (server -> client)
