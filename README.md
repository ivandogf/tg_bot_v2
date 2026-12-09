# Telegram Bot for Learning C#

An educational Telegram bot for learning the fundamentals of C#. The project offers interactive learning that combines theory lessons and practical quizzes with a level and points system.

## Key Features

- **Theory Lessons:** Text-based lessons with support for Telegram HTML formatting.
- **Interactive Quizzes:** Multiple-choice quizzes with inline buttons. Each correct answer earns points (10 points by default).
- **Progression System:** Users automatically advance to the next difficulty level when they reach a points threshold configured individually for each level.
- **Admin Panel:** A built-in FSM (Finite State Machine) admin panel for adding, editing, and deleting questions directly through the bot interface, without modifying code or editing data files manually.
- **Data Storage:** A JSON-based architecture for storing content and user progress.

## Technologies and Libraries

- **Language:** Python 3.11.9
- **Framework:** [aiogram 3.x](https://docs.aiogram.dev/) (an asynchronous framework for the Telegram API)
- **Architecture:** FSM (Finite State Machine), Routers
- **Environment Variable Management:** `python-dotenv`

## Project Structure

```text
tg_bot_v2/
├── main.py                 # Entry point
├── requirements.txt        # Dependencies
├── .env.example            # Example environment variables
├── .gitignore              # Git ignore rules
├── handlers/               # Event handlers
│   ├── base_handlers.py    # Basic commands
│   ├── quiz_handlers.py    # Quiz logic
│   └── admin_handlers.py   # Admin commands
├── keyboards/              # Keyboards and buttons
│   └── builder.py          # Interface builder
├── utils/                  # Utility functions
│   └── json_manager.py     # Data management
└── data/                   # Data (not included in the repository)
    ├── content.json        # Questions and levels
    ├── users.json          # User progress
    └── lessons/            # HTML lesson files
```

## Quick Start

### Requirements

- Python 3.8+
- A Telegram Bot Token (from [@BotFather](https://t.me/botfather))

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/ivandogf/tg_bot_v2.git
   cd tg_bot_v2
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Create a `.env` file based on `.env.example`:

   ```bash
   cp .env.example .env
   ```

5. Edit `.env` and add your credentials:

   ```dotenv
   BOT_TOKEN=your_bot_token
   ADMIN_IDS=your_telegram_id
   ```

6. Start the bot:

   ```bash
   python main.py
   ```
