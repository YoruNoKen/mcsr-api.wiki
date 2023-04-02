returns a users array that contains of stats of players

## Function

```js
const api = new MCSR();
await api.getUserVersus(user1, user2);
```
## Parameters

| Parameter | Type | Description
| --------- | ---- | -----------
| user1 | ``string/number`` | id/username of the first user
| user2 | ``string/number`` | id/username of the second user

## Response

```typescript
export interface response {
  users: [
    {
      uuid: '2e6c1f6acd144b96a8502c019a68d6d4',
      nickname: 'YoruNoKen',
      badge: 0,
      elo_rate: 819,
      elo_rank: 671
    },
    {
      uuid: '9a8e24df4c8549d696a6951da84fa5c4',
      nickname: 'Feinberg',
      badge: 3,
      elo_rate: 1624,
      elo_rank: 3
    }
  ],
  win_count: {
    '1': {
      total: 0,
      '2e6c1f6acd144b96a8502c019a68d6d4': 0,
      '9a8e24df4c8549d696a6951da84fa5c4': 0
    },
    '2': {
      total: 0,
      '2e6c1f6acd144b96a8502c019a68d6d4': 0,
      '9a8e24df4c8549d696a6951da84fa5c4': 0
    }
  }
}
```