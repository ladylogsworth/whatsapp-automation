# 💬 WhatsApp Automation

> WhatsApp automation tools, chatbot utilities, and message workflow scripts.

Built by **Abdul Moez** · [github.com/ladylogsworth](https://github.com/ladylogsworth)

---

## ✨ Features

- 🤖 **Chatbot framework** — keyword and NLP-based auto-reply system
- 📅 **Scheduled messages** — send messages or reminders at a specific time
- 📢 **Broadcast lists** — send bulk messages to contact groups
- 🔗 **Webhook integration** — trigger WhatsApp messages from external events
- 📊 **Stats tracking** — message counts, response rates, conversation history
- 🔄 **Multi-session support** — manage multiple WhatsApp accounts
- 🌐 **REST API** — expose a simple HTTP API to send messages programmatically

---

## ⚠️ Usage Policy

> Use this toolkit only with accounts you own and in compliance with WhatsApp's Terms of Service. Do not use for spam, unsolicited messaging, or any activity that violates WhatsApp's policies. Automated messaging for commercial purposes may require WhatsApp Business API.

---

## 🚀 Installation

```bash
git clone https://github.com/ladylogsworth/whatsapp-automation.git
cd whatsapp-automation
npm install
```

---

## ⚙️ Setup

1. Start the session manager:
   ```bash
   npm start
   ```
2. Scan the QR code with your WhatsApp app (**Linked Devices → Link a Device**)
3. Session is saved — no need to scan again until it expires

---

## 🎮 Usage Examples

### Send a message programmatically

```javascript
const { sendMessage } = require('./src/client');

await sendMessage('1234567890@c.us', 'Hello from WhatsApp Automation!');
```

### Set up an auto-reply bot

```javascript
// config/replies.json
{
  "hello": "Hi there! How can I help you today?",
  "hours": "We're available 9am–6pm UTC, Monday to Friday.",
  "website": "Check out https://abdulmoez.com for more info."
}
```

```bash
node src/bot.js --config config/replies.json
```

### Schedule a message

```bash
node src/scheduler.js \
  --to "1234567890@c.us" \
  --message "Daily standup reminder!" \
  --cron "0 9 * * 1-5"   # 9am weekdays
```

### REST API

```bash
node src/api.js --port 3000
```

```bash
# Send via HTTP
curl -X POST http://localhost:3000/send \
  -H "Content-Type: application/json" \
  -d '{"to": "1234567890@c.us", "message": "Hello!"}'
```

### Broadcast to a list

```bash
node src/broadcast.js \
  --contacts contacts.txt \
  --message "Announcement: New blog post published!"
```

---

## 📁 Structure

```
whatsapp-automation/
├── src/
│   ├── client.js       # Core WhatsApp client (whatsapp-web.js)
│   ├── bot.js          # Auto-reply chatbot
│   ├── scheduler.js    # Cron-based message scheduler
│   ├── broadcast.js    # Bulk message sender
│   └── api.js          # REST API server
├── config/
│   ├── replies.json    # Bot keyword→reply map
│   └── contacts.txt    # Broadcast contact list
└── sessions/           # Saved auth sessions (git-ignored)
```

---

## 🛠️ Development

```bash
npm run dev       # Start with nodemon (hot reload)
npm test          # Run tests
npm run lint      # ESLint check
```

---

## 📄 License

MIT · © Abdul Moez · [github.com/ladylogsworth](https://github.com/ladylogsworth)

*Built responsibly. Respect privacy and platform terms.*
