## Get Reactors of a Message
**`GET`**`https://canary.discordapp.com/api/v6/channels/:id/messages/:id/reactions/%F0%9F%91%8C%F0%9F%8F%BD?limit=100`

```js
[
  {
    "username": "David",
    "discriminator": "1234",
    "id": "123123123123123",
    "avatar": "123123123123123"
  },
  {
    "username": "hydrabolt",
    "discriminator": "1234",
    "id": "123123123123123",
    "avatar": "123123123123123"
  }
]
```

## Add Reaction to Message
**`PUT`**`https://canary.discordapp.com/api/v6/channels/:id/messages/:message/reactions/%F0%9F%8D%B4/@me` Responds 204

**`PUT`**`https://canary.discordapp.com/api/v6/channels/:id/messages/:message/reactions/WaitWhat:218381977496190987/@me` Responds 204

## Remove Reaction from Message
**`DELETE`**`https://canary.discordapp.com/api/v6/channels/:id/messages/:message/reactions/%F0%9F%8D%B4/@me` Responds 204

**`DELETE`**`https://canary.discordapp.com/api/v6/channels/:id/messages/:message/reactions/WaitWhat:218381977496190987/@me` Responds 204

## Reaction Add Event
```js
{ t: 'MESSAGE_REACTION_ADD',
  s: 82,
  op: 0,
  d:
   { user_id: '66564529781380192',
     message_id: '241032136962795520',
     emoji: { name: '��', id: null },
     channel_id: '345345345345' } }
```

## Reaction Remove Event
```js
{ t: 'MESSAGE_REACTION_REMOVE',
  s: 58,
  op: 0,
  d:
   { user_id: '66564529781380192',
     message_id: '241032136962795520',
     emoji: { name: '��', id: null },
     channel_id: '345345345345' } }
```

## Reactions as part of Message objects
```js
"reactions": [
    {
      "count": 1,
      "me": false,
      "emoji": {
        "id": 218381977496190980,
        "name": "WaitWhat"
      }
    }
  ]
```