# Loginless Authentication

Loginless Authentication is a zero-knowledge authentication system, which relies on ECDSA. The scheme involves arriving at a shared secret using your private key and the public key of the peer. Every request is HMAC authenticated using this shared secret.

### Benefits
Zero knowledge Authentication avoids setting session cookies and eliminates the following classes of attacks: Session Hijacking, Some kinds of replay attacks, Cookie sniffing and some XSS and XSRF attacks. Not having the password or session id on the server mitigates some kinds of attacks due to server breach. Zero knowledge systems never send passwords or cookies and are also safer in case of information leak from TLS issues such as Heartbleed bug

## Scheme

### Overview

Loginless requires you to set the Authorization header in HTTP:

#### Authorization \<user_id\>

```
Authorization HMAC mvuQJYbLDDMKsNtr2KLV6fqeYj5Zis1Xdk
nonce 1478041315653
```

For protected resources, you also need an HMAC

#### Authorization \<user_id\>:\<hmac\>

```
Authorization HMAC mvuQJYbLDDMKsNtr2KLV6fqeYj5Zis1Xdk:0a9448430e631022ca75425805072ce7bad9d1f8229373fe64a479ab98a50ab3
nonce 1478041315653
```

### Setup ECDH

Getting the corresponding public address of the server for your personal public address:

GET /auth/\<my_public_key\>

```
GET /auth/038657d14c91aef4c7b2b117cfd1ee18fb7a9e0b248f8168f16b1bad63f9e7df37

{
"serverPublicKey": "03133b6286431a0a5251a464ced4a5dbf156e8631a01cdadda9e6fd448bfc7eda7"
"userid": "mvuQJYbLDDMKsNtr2KLV6fqeYj5Zis1Xdk",
// other fields
}
```

You also get the server clock in the request-received header. If your client does not have an accurate clock or you are on an unusually slow network connection, you can compute the skew and apply it to all future requests.

```
request-received 1478041315780
```

### Compute Shared Secret

```
// Programming language specific
sharedSecret = ECDH(myPrivateKey, serverPublicKey)
```

### Use HMAC authorization for all subsequent requests and generate Authorization

```javascript
 function getAuthorization(userId, secret, method, uri, body, nonce) {
    if (!secret) return 'HMAC ' + userId
    var message = JSON.stringify({ method: method, uri: uri, body: body, nonce: nonce })
    var hmac    = crypto.createHmac('sha256', new Buffer(secret, 'hex'))
    hmac.update(message)
    return 'HMAC ' + userId + ":" + hmac.digest('hex')
  }
```

### Send request using Authorization and nonce headers

```
curl -H 'Authorization: HMAC mvuQJYbLDDMKsNtr2KLV6fqeYj5Zis1Xdk:0a9448430e631022ca75425805072ce7bad9d1f8229373fe64a479ab98a50ab3' -H 'nonce 1478041315653' https://live.coinpit.me/api/order
```

## API endpoints

In the examples below parameters are preceded by colon(:) For example, GET /order/:uuid would be accessed as
```
GET /order/123e4567-e89b-12d3-a456-426655440000
```
### Unprotected REST API endpoints

|Method|Rest Endpoint|Description|
|---|---|---|
|GET|[/info](https://github.com/coinpit/coinpit.io/wiki/Coinpit-API-Spec#info)|Get Exchange information|
|GET|[/api](https://github.com/coinpit/coinpit.io/wiki/Coinpit-API-Spec)|Get programmatically generated api endpoints|
|GET|[/config](https://github.com/coinpit/coinpit.io/wiki/Coinpit-API-Spec#config)|General Exchange configuration|
|GET|[/chart/5?instrument=BTC1](https://github.com/coinpit/coinpit.io/wiki/Coinpit-API-Spec#chart)| Get chart info for instrument BTC1|
|GET|[/spec](https://github.com/coinpit/coinpit.io/wiki/Coinpit-API-Spec#spec)|Get contract specs for all exchange traded instruments|

### Protected REST API endpoints

#### Open Orders

|Method|Rest Endpoint|Description|
|---|---|---|
|GET|[/order](https://github.com/coinpit/coinpit.io/wiki/Coinpit-API-Spec#order)|Get all my open orders|
|GET|/order/:uuid|Get a specific order|
|POST|[/order](https://github.com/coinpit/coinpit.io/wiki/Coinpit-API-Spec#createorder)|Create order|
|PUT|[/order](https://github.com/coinpit/coinpit.io/wiki/Coinpit-API-Spec#updateorder)|Update Order|
|DELETE|[/order/:uuid](https://github.com/coinpit/coinpit.io/wiki/Coinpit-API-Spec#deleteorder)|Delete a specific order|
|DELETE|[/order](https://github.com/coinpit/coinpit.io/wiki/Coinpit-API-Spec#cancelallorders)|Cancel all orders|

#### Closed Orders

|Method|Rest Endpoint|Description|
|---|---|---|
|GET|[/closedorder](https://github.com/coinpit/coinpit.io/wiki/Coinpit-API-Spec#closedorder)|Get all my closed orders|
|GET|/closedorder/:uuid|Get specific closed order|

#### Cancelled Orders

|Method|Rest Endpoint|Description|
|---|---|---|
|GET|[/cancelledorder](https://github.com/coinpit/coinpit.io/wiki/Coinpit-API-Spec#cancelledorder)|Get all my cancelled orders|
|GET|/cancelledorder/:uuid|Get specific cancelled order|

#### Order Book

|Method|Rest Endpoint|Description|
|---|---|---|
|GET|[/orderbook?instrument=BTC1](https://github.com/coinpit/coinpit.io/wiki/Coinpit-API-Spec#orderbook) |Get order book|

#### Recent Trades

|Method|Rest Endpoint|Description|
|---|---|---|
|GET|[/trade?instrument=BTC1](https://github.com/coinpit/coinpit.io/wiki/Coinpit-API-Spec#trade)|Get recent trades|

#### Margin, Position, P&L, open orders
|Method|Rest Endpoint|Description|
|---|---|---|
|GET|[/userdetails](https://github.com/coinpit/coinpit.io/wiki/Coinpit-API-Spec#userdetails)|

#### Margin

|Method|Rest Endpoint|Description|
|---|---|---|
|GET|[/margin](https://github.com/coinpit/coinpit.io/wiki/Coinpit-API-Spec#margin)|Get balance in margin account|
|POST|/margin|Move coins from multisig to Margin account|
|DELETE|/margin/:amount|Move specified amount of coins from margin account to multisig account|

#### Position
|Method|Rest Endpoint|Description|
|---|---|---|
|GET|[/position](https://github.com/coinpit/coinpit.io/wiki/Coinpit-API-Spec#position)|Get all open positions|

#### P&L
|Method|Rest Endpoint|Description|
|---|---|---|
|GET|[/pnl](https://github.com/coinpit/coinpit.io/wiki/Coinpit-API-Spec#pnl)|Get My P&L info|

#### Multisig Account functions
|Method|Rest Endpoint|Description|
|---|---|---|
|GET|[/withdrawtx](https://github.com/coinpit/coinpit.io/wiki/Coinpit-API-Spec#withdrawtx)||
|GET|[/recoverytx](https://github.com/coinpit/coinpit.io/wiki/Coinpit-API-Spec#recoverytx)|Get Server signed Multisig account Recovery TX|

#### Error details

|Method|Rest Endpoint|Description|
|---|---|---|
|GET|/error/:uuid|Get Error info|

