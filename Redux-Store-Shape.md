```js
store = {
  session: {
    userData
  },
  items: {
    [itemId]: {
      itemData
    },
  },
  notes: {
    [noteId]: {
      noteData
    },
  },
  rooms: {
    [roomId]: {
      roomData,
      EventLogs: [
        {logsData},
      ],
      Items: [
        {itemData},
      ],
    }
  },
};
```