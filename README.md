# Pocket Ledger

A simple personal finance app for iPhone, laid out for the iPhone 13 Pro screen (390 x 844).

- Log expenses and income with a category, date and note
- Add by voice (tap the mic, or use the mic on the iPhone keyboard) or a quick sentence: "spent 25 on groceries yesterday"
- Smart voice: paste a free Google Gemini key or a Claude key and the AI understands any sentence, in any language, with several entries at once
- See income, spending and what's left for each month
- Charts: spending by category and the last 6 months of income vs spending
- Edit or delete any entry
- Track debts: what you owe and what people owe you, with partial payments
- Savings goals with progress bars

- Filter entries by spending, income or category
- Home screen with a summary card, your accounts (Cash, RT, Qi or your own) and round category buttons; tabs for Entries, Ask (type or speak), Plans (debts and savings goals) and Charts
- Pick which account paid for each entry, and move money between accounts (like taking cash out of a card)
- Save a backup file and restore it later
- Currency: US dollar or Iraqi dinar
- Savings category to track money you put aside

Your data is saved in your browser on this device (nothing is sent anywhere).

## Use it

Open https://khedhr.github.io/finance-app/ in Safari on your iPhone, tap the Share button, then **Add to Home Screen**.

## Making changes

Edit `index.src.html`, then run `./build.sh` to update `index.html`. Every update to `main` publishes the app.
