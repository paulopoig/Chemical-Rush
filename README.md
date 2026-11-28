# My Chemroom - Mapecon Pest Control (Christmas edition)

Two files:
- index.html = the game (hosted on GitHub Pages)
- Code.gs = the leaderboard, daily plays and shop server (Google Apps Script)

This game uses its OWN Apps Script project and Google Sheet, so its 5 plays a day and its leaderboard are separate from Squeak or Leap.

## Part 1 - The server (Google Apps Script)
1. Go to script.google.com and click New project. Name it "My Chemroom".
2. Delete the default code. Paste ALL of Code.gs. Click Save.
3. In the function dropdown pick `setup` and click Run. Approve the permissions (Advanced > Go to project > Allow). This creates the Google Sheet.
4. Click Deploy > New deployment > type Web app.
   - Execute as: Me
   - Who has access: Anyone
5. Click Deploy and copy the Web app URL (ends in /exec).

## Part 2 - The game page (GitHub Pages)
1. Open index.html in a text editor. Find `var API_URL='';` and paste your /exec URL between the quotes.
2. Find `var GAME_URL='';` and paste the final game link (for example https://YOURNAME.github.io/my-chemroom/).
3. In GitHub create a new repository (for example my-chemroom). Upload the file named exactly `index.html` (lowercase).
4. Settings > Pages > Source: Deploy from a branch > main > / (root) > Save.
5. Wait about a minute, then open the link.

Every time you change Code.gs: Deploy > Manage deployments > pencil icon > Version: New version > Deploy. The /exec link stays the same.

## Changing things
- Departments list: `DEPARTMENTS` in index.html.
- Shop prices and max levels: `ITEMS` at the top of Code.gs (base price, growth, max level). Item effects and descriptions are in `SHOP` in index.html.
- Plays per day: `TOKENS_PER_DAY` in Code.gs (resets every day, Manila time, unused plays do not add up).
- Admin helpers (run from the Apps Script editor): `resetLeaderboard` wipes all players. `refillTodaysPlays` gives everyone their plays back for today.

## How scoring works
- Every served order gives MAPECON points. Harder orders, faster service and tougher technicians give more.
- Points go to two places: Total (leaderboard, never goes down) and Wallet (spent in the shop).
- Each play = 3 hearts. A heart is lost when a technician leaves without their order.

## Known limits
- Plays are tied to the browser. Clearing browser data or tapping New Player gives a fresh 5 plays (there is no login).
- If the server link is blank or unreachable, the game still opens but points are not saved.
- Sound was built with the browser's audio and could not be checked by ear here.
