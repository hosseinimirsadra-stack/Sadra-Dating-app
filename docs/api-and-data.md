# How the app talks and what it stores

## The waiter's menu (API)
Each line is one thing the phone can ask the server.

| Request | What it means |
|---|---|
| `POST /signup` | Create my account |
| `GET /profiles/next` | Show me someone to swipe on |
| `POST /likes` | I liked this person |
| `GET /matches` | Who have I matched with? |
| `POST /messages` | Send a message to a match |

## The pantry shelves (database tables)
Each table is like a spreadsheet tab.

- **users**: one row per person (name, age, bio, photos)
- **likes**: one row each time someone likes someone ("Sadra liked Alex")
- **matches**: one row when two people like each other
- **messages**: one row per chat message
