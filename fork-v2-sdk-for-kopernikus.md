## git clone Uniswap v2-sdk
```
git clone https://github.com/Uniswap/v2-sdk.git
git checkout 00a1eca9456d37c3d467f56e57a0496d1bf28e40
```

## update src/constants.ts
```
export enum ChainId {
  MAINNET = 1,
  ROPSTEN = 3,
  RINKEBY = 4,
  GÖRLI = 5,
  KOVAN = 42,
  KOPERNIKUS = 502,
}

export const FACTORY_ADDRESS = '0x4CCdB441667a123F2f028c1F9Ef97Af663557d00'

export const INIT_CODE_HASH = '0xe5a230defdb76823c087df060b499c76e815d5c9a38ab0ff2e484886de8585d5'

```
## update src/entities/token.ts
```
export const WETH = {

  [ChainId.KOPERNIKUS]: new Token(ChainId.KOPERNIKUS, '0x349126A1534AB5733a6cE6cd08DA887fa241fCcA', 18, 'WETH', 'Wrapped Ether')

```

## update package.json
```
  "name": "kopernikusswap-sdk",
  "license": "MIT",
  "version": "1.0.0",
```

## publish package
```
npm login
npm publish
```
