returns an array of match(es) of a player

## Function

```js
const api = new MCSR();
await api.getRecentMatch(user, { match_type, page, count });
```
## Parameters

| Parameter | Type | Description
| --------- | ---- | -----------
| user | ``string/number`` | id/username of the user
| match_type | ``number`` | type of match (optional), ```1``` for casual, ```2``` for ranked, ```3``` for private
| page | ``number`` | pagination of match list (optional), should be integer with ``0`` from ``99``
| count | ``number`` | count for matches each page (optional), should be integer with ``1`` from ``50``

## Response

```typescript
export interface response {
  match_type: 2,
  match_seed: '341748502100404378',
  match_date: 1680386658,
  winner: '553b3a9d17d245f0b694e32ae6585c4b',
  final_time: 336144,
  members: [
    {
      nickname: 'YoruNoKen',
      uuid: '2e6c1f6acd144b96a8502c019a68d6d4',
      badge: 0,
      elo_rate: 819,
      elo_rank: 671
    },
    {
      nickname: 'RubixBeaver1',
      uuid: '553b3a9d17d245f0b694e32ae6585c4b',
      badge: 0,
      elo_rate: 743,
      elo_rank: 753
    }
  ],
  score_changes: [
    {
      uuid: '553b3a9d17d245f0b694e32ae6585c4b',
      change: 25,
      score: 712
    },
    {
      uuid: '2e6c1f6acd144b96a8502c019a68d6d4',
      change: -25,
      score: 844
    }
  ],
  forfeit: true
}
```