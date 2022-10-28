```js
store = {
  session: {
    userData
  },
  notes: {
    [noteId]: {
      noteData
    },
  },
  items: {
    [itemId]: {
      itemData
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
      Images: [
        {roomImagesData},
      ],
    }
  },
};
```