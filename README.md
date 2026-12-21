# Project 27

A whole-year life planner that feels like an app. Everything sits around one calendar, where coloured dots show each part of life.

- **Today:** a living garden scene where the sky follows the clock, each habit you tick blooms and trees grow as you level up. Then a mood check-in, an energy slider that trims the day when you're tired, today's plan by morning, afternoon and evening, water, habits, movement and the countdown to your next milestone.
- **Calendar:** a month view and a week view in time blocks, a month view with a dot for each life area, the day's plan underneath, a filter for each area and the whole year with Q1 to Q4.
- **Goals:** the year drawn as a mountain. Every goal has targets for each quarter, and you move up the trail as you meet them.
- **Body:** 15 kinds of workout and 13 sports to log with a tap, a 9-week jogging plan from zero to 5K, sleep and water.
- **Life:** fifteen areas (fitness, sports, health, food, career, projects, money, life admin, learning, content, family, love, mind and faith, home, fun and travel), with room to add more. It also has a project board, a monthly budget, the book you're reading, the people you want to keep close, a posting streak, trips, health check-ups with next-due dates, bills and renewals, and a weekly meal plan with a shopping list.
- **You:** a vision board with words or photos, a wins jar that fills with a marble for each win, a journal where each entry grows a flower, and a Wrapped view for each quarter with a story you can play.

Six looks: Midnight, Dusk, Forest, Ember, Ocean and Daylight. It works for anyone.

Everything a person enters is saved on their own phone or computer. There are no accounts and no server.

## Two ways to get it

- **Use it straight away:** open the link you were sent and tap Add to Home Screen. Nothing to install and no account. Your plan stays on your own phone.
- **Make your own with Claude:** open `prompt.html` (the "Or build your own with Claude" link on the first setup screen, or in Settings) and copy the full prompt into a new Claude chat.

The steps below are only for hosting your own copy.

## Put it online with GitHub Pages

1. On github.com, create a new repository, for example `project27`. Make it Public.
2. Choose **Add file > Upload files** and drag in every file from this folder, including the `moves` folder. Choose **Commit changes**.
3. Open **Settings > Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick **main** and **/ (root)**, then **Save**.
4. After about a minute, the link shows at the top of that page. It looks like `https://YOUR-USERNAME.github.io/project27/`.

## Install it on a phone

- **Android (Chrome):** open the link, tap the menu, then **Install app**.
- **iPhone (Safari):** open the link, tap **Share**, then **Add to Home Screen**.

It opens full screen and works offline after the first visit.

## What a new person sees

Four short setup steps: their name and a look, what would make the year great (each pick becomes a goal with four quarterly targets), the habits they want to repeat, and how they like to move (those go into the calendar each week). Then the planner is ready.

In Settings (the gear) they can edit their name, line for the year, currency, plan year, water and sleep goals and habits. They can also run setup again, load the example plan, start empty, copy their data to keep it safe, or paste it back on a new phone.

## Keeping your data safe

Everything stays in the browser on your device. In Settings, **Save a backup file** saves your whole plan as one file. Keep it somewhere safe, like iCloud Drive or Google Drive. **Restore from file** brings it back on any phone or computer. If you haven't backed up for a week, Today shows a small reminder. The planner also asks the browser to keep its data and not clear it when space runs low.

## Reminders

**Add to my calendar**, on the Calendar screen or in Settings, makes a calendar file with your plans, repeats included, and a reminder before each one. Open it on your phone and your calendar app adds the events and reminds you.

## Targets you can measure

A quarterly target can be done-or-not, in 25% steps, or a number with a start and a goal, like 96 to 75 kg or 2,000 to 10,000 followers. Type in where you are now, and the bar and the trend line update. Going down counts as progress when the goal is lower than the start.

## Your planner's name and new years

Each person can name their planner during setup or in Settings. If they leave it empty, the name follows the plan year: Project 27 in 2027, Project 28 in 2028. The name shows in the header, Wrapped, backup files and calendar reminders.

From December 1, Today offers to start the next year, and Settings always has a Start button for it. Starting a new year keeps the parts of life, goals, habits, routines, projects, people, vision board, wins jar and journal. Habit ticks, water, sleep and mood start empty, and the old days stay in the history. Unfinished quarterly targets can come along, or the year can start with none. Last year's Wrapped stays under You, and Settings offers a way back if it was started by mistake.

The name under the Home Screen icon comes from `manifest.json`. Change `name` and `short_name` there if you want your own.

## Body goal

Picking "Lose weight" during setup asks for a starting number and a goal. Both are optional. People can track weight in kg or lb, or waist size in cm or in. The gap is split into four quarterly targets under Fitness in Goals. The Body tab has a card with where they started, where they are now, a trend line and a button to log a new number. A weekly reminder goes on the calendar on Mondays, and it can be turned off. Anyone who skips this in setup can add it later from the Body tab, or stop tracking at any time.

## Exercise demos

Tap any workout in Body to see its moves with a short how-to. Each move shows a picture from the `moves` folder, and moves that have a start and an end position fade between the two. The list of moves and the picture each one uses is in the `DEMOS` list in `index.html`.

Exercise data by [RepDB](https://repdb.co)

The pictures come from RepDB's free tier, which allows use inside apps as long as a visible credit links to repdb.co. The planner shows that credit under the demos and in Settings, so keep it there. Their licence doesn't allow sharing the pictures as a dataset of their own or using them to train or prompt image generators. The full terms are at repdb.co.

## Changing the starting content

It's all in the `SEEDS` block near the top of the script in `index.html`. `example` is the sample plan and `blank` is an empty one. The setup choices are in `OB_GOALS` and `OB_HAB`, and the workouts and sports are in `MOVES` and `SPORTS`.

## After you change anything

Open `service-worker.js` and raise the number in `project27-v7` (to `project27-v8`, and so on), then upload both files again. Phones pick up the new version the next time they open it.
