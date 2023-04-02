returns an object of stats of a player

## Function

```js
const api = new MCSR();
await api.getUserStats(user);
```
## Parameters

| Parameter | Type | Description
| --------- | ---- | -----------
| user | ``string/number`` | id/username of the user

## Response

```typescript
export interface response {
  uuid: '2e6c1f6acd144b96a8502c019a68d6d4',
  nickname: 'YoruNoKen',
  badge: 0,
  elo_rate: 819,
  elo_rank: 671,
  created_time: 1678565056,
  latest_time: 1680382507,
  total_played: 36,
  season_played: 17,
  highest_winstreak: 2,
  current_winstreak: 0,
  prev_elo_rate: 897,
  best_elo_rate: 928,
  best_record_time: 1288748,
  records: {
    '1': { win: 0, lose: 0, draw: 0 },
    '2': { win: 5, lose: 10, draw: 2 }
  },
  achievements: [],
  linked_patreon: false
}
```