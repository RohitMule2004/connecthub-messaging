# connecthub-messaging
A lightweight real-time web chat application built with **Spring MVC**, **JSP**, **JDBC (`JdbcTemplate`)**, **MySQL**, and **Vanilla JavaScript (AJAX)**. It allows two users (**Rohit** and **Amit**) to exchange messages without page reloads using 2-second AJAX polling.

## Features

- **Real-Time Messaging (AJAX Polling):** Automatically fetches new messages every 2 seconds using `fetch()` and `setInterval()`.
- **Incremental Loading:** Tracks `lastMessageId` on the client so only new messages (`message_id > ?`) are queried and rendered.
- **User Switcher:** Switch between **Rohit** (ID `1`) and **Amit** (ID `2`) from the UI dropdown to test both sides of the conversation.
- **Distinct Chat Bubbles:** Right-aligned green bubbles for sent messages and left-aligned gray bubbles for received messages, with automatic scroll-to-bottom.
- **Safe Text Rendering:** Uses `textContent` when rendering messages in the DOM to prevent HTML/XSS injection.

## Tech Stack

- **Backend:** Java, Spring MVC (`@Controller`), Spring JDBC (`JdbcTemplate`)
- **Frontend:** JSP, HTML5, CSS3, JavaScript (ES6 `fetch` API)
- **Database:** MySQL (`messages` table)

## Project Structure

- `Chatcontroller.java` — Handles page routing (`/`), message submission (`POST /send-message`), and message retrieval (`GET /load-messages`).
- `Chatservice.java` — Service layer bridging the controller and DAO.
- `Chatdao.java` — Executes SQL `INSERT` and `SELECT` queries via `JdbcTemplate`.
- `chat.jsp` — Renders the chat interface and user selector.
- `chat.js` — Manages AJAX requests, DOM updates, 2-second polling, and user switching.

## How It Works

1. **Sending a Message:** Clicking **Send** or pressing **Enter** triggers `sendMessage()` in `chat.js`, which sends a `POST` request to `/send-message`. `Chatcontroller` passes the data through `Chatservice` to `Chatdao`, which inserts the row into the `messages` table and triggers an immediate message reload.
2. **Receiving Messages:** Every 2 seconds, `loadMessages()` sends a `GET` request to `/load-messages` with `senderId`, `receiverId`, and `lastMessageId`. `Chatdao` queries only newer messages between the two users in ascending order and returns them as JSON to be rendered on screen.

## Database Table (`messages`)

```sql
CREATE TABLE messages (
    message_id INT AUTO_INCREMENT PRIMARY KEY,
    sender_id INT NOT NULL,
    receiver_id INT NOT NULL,
    message TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
