# New RPC methods useful for controlling P2P node restrictions

## Banning methods
Need to be enabled with --allow-ip-ban flag. These methods are meant to be used via localhost only not to be released on public IP as you risk serious problems.

**/banip**

Allows to _ban_ specific IP

Sample:

`curl -s -X POST http://127.0.0.1:19201/banip -d '{"jsonrpc":"2.0","id":"0","method":"banip", "ip":"8.7.6.5"}' -H 'Content-Type: application/json'`

**/unbanip**

Allows to _unban_ specific IP

Sample:

`curl -s -X POST http://127.0.0.1:19201/unbanip -d '{"jsonrpc":"2.0","ip":"8.7.6.5"}' -H 'Content-Type: application/json'`

**/getbannedips**

Returns list of banned hosts

Sample:

`curl -s -X POST http://127.0.0.1:1921/getbannedips -d '{"jsonrpc":"2.0"}' -H 'Content-Type: application/json'`