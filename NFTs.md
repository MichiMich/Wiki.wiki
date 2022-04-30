# tokenURI - metadata


# looksrare testnet (rinkeby)
it appeared that all didnt work on opensea, so I switched to looksrare.org and it worked as expected:
```
https://rinkeby.looksrare.org/
```
![grafik](https://user-images.githubusercontent.com/31065571/166117532-933b22b8-af57-4856-904e-5e4240ed00f3.png)


# opensea testnet (rinkeby)
https://testnets.opensea.io/

# opensea metadata
## format:
```
https://docs.opensea.io/docs/4-debugging-your-metadata
```
If things dont work out on opensea, data validation can be done in 2 steps.
## refresh metadata
![grafik](https://user-images.githubusercontent.com/31065571/166116584-fbbd3fac-f46e-4caa-93d0-ad4ef21709b0.png)

## data validation via etherscan
query data via contract on etherscan:
![grafik](https://user-images.githubusercontent.com/31065571/166116452-53f32211-8952-4b9b-888d-c4bd758214d8.png)
can be checked here:
```
https://rinkeby.etherscan.io/address/0x7260619467E66f50d6bA42bf7ed9D3415e0dB057#readContract
```
pasted in the browser it should give an output like this:
```
{"description": "Fully onchain generated AsciiFaces", "image": "data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTUwIiBoZWlnaHQ9IjE1MCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48cmVjdCBoZWlnaHQ9IjE1MCIgd2lkdGg9IjE1MCIgZmlsbD0iYmxhY2siLz48dGV4dCB5PSI1JSIgZmlsbD0id2hpdGUiIHRleHQtYW5jaG9yPSJzdGFydCIgZm9udC1zaXplPSIxOCIgeG1sOnNwYWNlPSJwcmVzZXJ2ZSIgZm9udC1mYW1pbHk9Im1vbm9zcGFjZSI+PHRzcGFuIHg9IjI2JSIgZHk9IjIuNGVtIj4oTyBPKTwvdHNwYW4+PHRzcGFuIHg9IjQwJSIgZHk9IjEuMmVtIj5ePC90c3Bhbj48dHNwYW4geD0iMzIlIiBkeT0iMS4yZW0iPl9fXzwvdHNwYW4+PC90ZXh0Pjwvc3ZnPg==", "name": "AsciiFaces(X X)", "attributes": [{"trait_type": "Facesymmetry", "value":"100"},{"trait_type": "EyeLeft", "value":"O"},{"trait_type": "EyeRight", "value":"O"}]}
```

## validate asset data opensea with query

```
https://testnets-api.opensea.io/api/v1/assets?owner=WALLETOWNERADDRESS&order_direction=desc&offset=0&limit=LIMIT
```
where WALLETOWNERADDRESS is the address of the owner and LIMIT is the limit i.e. a command could look like this:
```
https://testnets-api.opensea.io/api/v1/assets?owner=0xc94335Bd274EA15705F90581315E34B334EE78E9&order_direction=desc&offset=0&limit=4
```
output:
![grafik](https://user-images.githubusercontent.com/31065571/166117162-7abb0699-59d2-4584-a28e-beb1327ab3ec.png)

## validate asset data opensea with api
```
https://rinkeby-api.opensea.io/asset/contract_address/tokenId/validate/
```
can give the following output which says you need an api for this.
![grafik](https://user-images.githubusercontent.com/31065571/166117162-7abb0699-59d2-4584-a28e-beb1327ab3ec.png)
In my case the query from contract worked, but on etherscan not - I switched to looksrare and everything worked as expected
**etherscan can have problems getting the tokenURI after you once created a invalid metadat format**


