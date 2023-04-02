returns a object that consists of an array of top 150 users, season number, season end time

## Function

```js
const api = new MCSR();
await api.getGlobalLeaderboard();
```
## Parameters
```no parameters```

## Response

```typescript
export interface response {
  users: [
    {
      uuid: 'e4808bc3e1e347988cbb59b55d723e0f',
      nickname: 'dandannyboy',
      badge: 0,
      elo_rate: 1665,
      elo_rank: '1'
    },
    {
      uuid: '70eb9286e3e24153a8b37c8f884f1292',
      nickname: '7rowl',
      badge: 0,
      elo_rate: 1626,
      elo_rank: '2'
    },
    {
      uuid: '9a8e24df4c8549d696a6951da84fa5c4',
      nickname: 'Feinberg',
      badge: 3,
      elo_rate: 1624,
      elo_rank: '3'
    },
    {
      uuid: '92b63a39b36a445fa94c77ae212dcea3',
      nickname: 'big_big_mongey',
      badge: 0,
      elo_rate: 1615,
      elo_rank: '4'
    },
    {
      uuid: '17e787d1d6374f818b294f2319db370d',
      nickname: 'silverrruns',
      badge: 0,
      elo_rate: 1603,
      elo_rank: '5'
    }, ...,
  seasonNumber: 1,
  seasonEndTime: 1685577600000
}
```