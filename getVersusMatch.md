returns an array of match(es) between players

## Function

```js
const api = new MCSR();
await api.getVersusMatch(user1, user2, { match_type, page, count });
```
## Parameters

| Parameter | Type | Description
| --------- | ---- | -----------
| user1 | ``string/number`` | id/username of the first user
| user2 | ``string/number`` | id/username of the second user
| match_type | ``number`` | type of match (optional), ```1``` for casual, ```2``` for ranked, ```3``` for private
| page | ``number`` | pagination of match list (optional), should be integer with ``0`` from ``99``
| count | ``number`` | count for matches each page (optional), should be integer with ``1`` from ``50``

## Response

```typescript
export interface response {
  match_type: 2,
  match_seed: '12158524580855493',
  match_date: 1680342091,
  winner: '9a8e24df4c8549d696a6951da84fa5c4',
  final_time: 794150,
  members: [
    {
      nickname: '7rowl',
      uuid: '70eb9286e3e24153a8b37c8f884f1292',
      badge: 0,
      elo_rate: 1626,
      elo_rank: 2
    },
    {
      nickname: 'Feinberg',
      uuid: '9a8e24df4c8549d696a6951da84fa5c4',
      badge: 3,
      elo_rate: 1624,
      elo_rank: 3
    }
  ],
  score_changes: [
    {
      uuid: '9a8e24df4c8549d696a6951da84fa5c4',
      change: 23,
      score: 1601
    },
    {
      uuid: '70eb9286e3e24153a8b37c8f884f1292',
      change: -23,
      score: 1684
    }
  ],
  forfeit: false
}
```