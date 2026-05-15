# Hebrew Keyboard Fix

Convert text mistyped on the English keyboard layout into Hebrew.

- 🌐 **Web app:** https://liamonaaa.github.io/hebrew-keyboard-fix/
- 🤖 **Telegram bot:** see `bot.py`

## Telegram bot — local run

### 1. Create a bot

1. Open Telegram, message [@BotFather](https://t.me/BotFather)
2. Send `/newbot`, pick a name and username
3. Copy the token (looks like `123456:ABC-DEF...`)

### 2. Install dependencies

```bash
python -m venv .venv
.venv\Scripts\activate     # Windows
# source .venv/bin/activate  # macOS/Linux
pip install -r requirements.txt
```

### 3. Run

**Windows PowerShell:**
```powershell
$env:TELEGRAM_BOT_TOKEN="paste-your-token-here"
python bot.py
```

**Windows cmd:**
```cmd
set TELEGRAM_BOT_TOKEN=paste-your-token-here
python bot.py
```

**macOS/Linux:**
```bash
export TELEGRAM_BOT_TOKEN="paste-your-token-here"
python bot.py
```

Open Telegram, find your bot, send `/start`, then send any mistyped English-layout text — it replies with the Hebrew conversion.
