## 👤 User Accounts
* Users can create an account, which will have some default attributes upon creation that may or may not be used in the game.
* Users progress data (i.e., event logs, items, notes) are saved in the account database.
* Users can log out to end the session.

## 🚪Rooms
* Rooms are created automatically upon account creation, and associated with the session user.
* As the user advances in the game and interacts with the app, room data is created, read.
* Room data is deleted and re-created upon clicking the "Reset Game Data" button.

## 🗝️Items
* As the user advances in the game and interacts with the app, item data is created, read, updated, and deleted.
* Users can create, read, update, and delete items.
* User items are deleted upon clicking the "Reset Game Data" button.

## 🪵Event Logs
* As the user advances in the game and interacts with the app, event log data is created, updated, and read.
* User event log history data is deleted upon clicking the "Reset Game Data" button.

## 📝Notes
* Users can create, read, update, and delete notes.
* User notes are deleted upon clicking the "Reset Game Data" button.

## 🔮Future Implementations / Bonus Features:
* The following are a list of potential future updates:
  * Timer
  * Room "Scenes" (A carousel of room images per room)
  * Other "Games" (a collection of related rooms) that users can choose to play
  * Color themes (light/dark mode)
  * Multi-player mode

<br/>
<br/>

<i>**Note: All CRUD functionality is available in the backend api routes for most of the following features. However, due to the nature of the app, some CRUD features are intentionally limited in the frontend and/or automated for the user.</i>