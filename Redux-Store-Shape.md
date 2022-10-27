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
  logs: {
    [logId]: {
      logData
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