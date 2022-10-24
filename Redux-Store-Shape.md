```js
store = {
  session: {
    userData,
    EventLogs: [
      {eventLogData},
    ],
    Items: [
      {itemsData},
    ],
    Notes: [
      {notesData},
    ]
  },
  rooms: {
    [roomId]: {
      roomData,
      EventLogs: [
        {logsData},
      ],
      Items: [
        {itemsData},
      ],
    }
  },
};
```