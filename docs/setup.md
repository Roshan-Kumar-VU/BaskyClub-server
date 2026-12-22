# Setup: run BaskyCLub on your computer

You get the API (http://localhost:3000), the website (http://localhost:3001) and the app (iOS Simulator,
Android emulator or a real phone with Expo Go).

| Needed | Version | Why |
|---|---|---|
| Git | any | Download the code |
| Node.js | 22.13 or newer | Runs everything |
| pnpm | 11 (the repo picks the exact version) | Installs packages |
| PostgreSQL | 17 | The database |
| GitHub access to `Roshan-Kumar-VU/BaskyClub-server` | — | The repo is private; ask Roshan to add you |
| Xcode (Mac only) | latest | iOS Simulator (optional) |
| Android Studio | latest | Android emulator (optional) |

> iOS Simulator needs a Mac. On Windows, use the Android emulator, a real phone with Expo Go, or the website.

---

## Mac

### 1. Install the tools

Install Homebrew first if you don't have it (https://brew.sh). Then in Terminal:

```bash
brew install git node postgresql@17
npm install -g pnpm
echo 'export PATH="/opt/homebrew/opt/postgresql@17/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
node -v          # must be 22.13 or newer
```

(Intel Mac: the Postgres path is `/usr/local/opt/postgresql@17/bin`.)

### 2. Get the code

```bash
git clone https://github.com/Roshan-Kumar-VU/BaskyClub-server.git
cd BaskyClub-server
git checkout main        # or the branch you were told to use, e.g. v-001/arch until PR #1 is merged
pnpm install
```

GitHub asks for a password → use a Personal Access Token (GitHub → Settings → Developer settings), not your password.

### 3. Start Postgres and create the databases

```bash
brew services run postgresql@17     # runs now only; does not start at login
createdb baskyclub_local
createdb baskyclub_test             # only needed for the automated tests
```

### 4. Create the `.env` files

```bash
cp apps/api/.env.example apps/api/.env
sed -i '' "s/YOUR_MAC_USERNAME/$(whoami)/g; s|change-me-to-a-long-random-string|$(openssl rand -base64 48)|" apps/api/.env
cp apps/web/.env.example apps/web/.env
cp apps/mobile/.env.example apps/mobile/.env.local
```

### 5. Build the tables and add test data

```bash
pnpm api db:migrate
pnpm api db:seed
```

Then continue with [Run it](#run-it).

---

## Windows (10 / 11)

Use **PowerShell**. Commands below are for PowerShell.

### 1. Install the tools

1. **Git**: https://git-scm.com/download/win (default options).
2. **Node.js 22 LTS or newer**: https://nodejs.org (tick "Add to PATH").
3. **PostgreSQL 17**: https://www.postgresql.org/download/windows/ (the EDB installer).
   - Remember the password you set for the `postgres` user.
   - Keep port **5432**.
   - pgAdmin is installed with it (optional, to look at data).
4. Close and reopen PowerShell, then:

```powershell
npm install -g pnpm
node -v          # must be 22.13 or newer
```

If PowerShell refuses to run `pnpm` ("running scripts is disabled"), run once:
`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

### 2. Get the code

```powershell
git clone https://github.com/Roshan-Kumar-VU/BaskyClub-server.git
cd BaskyClub-server
git checkout main        # or v-001/arch until PR #1 is merged
pnpm install
```

Keep the folder in a short path without spaces (e.g. `C:\dev\BaskyClub-server`).

### 3. Create the databases

PostgreSQL runs as a Windows service after install (check in Services → `postgresql-x64-17`). Create the databases:

```powershell
& "C:\Program Files\PostgreSQL\17\bin\createdb.exe" -U postgres baskyclub_local
& "C:\Program Files\PostgreSQL\17\bin\createdb.exe" -U postgres baskyclub_test
```

It asks for the `postgres` password. (Or create both databases in pgAdmin: right-click Databases → Create.)

### 4. Create the `.env` files

```powershell
Copy-Item apps\api\.env.example apps\api\.env
Copy-Item apps\web\.env.example apps\web\.env
Copy-Item apps\mobile\.env.example apps\mobile\.env.local
node -e "console.log(require('crypto').randomBytes(48).toString('base64'))"
```

Open `apps\api\.env` in a text editor and change:

```env
DATABASE_URL="postgresql://postgres:YOUR_PG_PASSWORD@localhost:5432/baskyclub_local"
DIRECT_URL="postgresql://postgres:YOUR_PG_PASSWORD@localhost:5432/baskyclub_local"
TEST_DATABASE_URL="postgresql://postgres:YOUR_PG_PASSWORD@localhost:5432/baskyclub_test"
JWT_SECRET="paste the random text printed by the node command"
```

If the password has special characters (`@ : / # ?`), use letters and numbers only, or URL-encode them.

### 5. Build the tables and add test data

```powershell
pnpm api db:migrate
pnpm api db:seed
```

> Windows has not been tested by the team yet. If a step fails, the fallback is WSL 2 (Ubuntu) and the Mac/Linux steps.

---

## Run it

From the repo folder:

```bash
pnpm dev
```

- Website: http://localhost:3001
- API check: http://localhost:3000/api/health (shows ok)
- Log in with any test account, password **`Basky@123`** (listed on the login page). Accounts and what they
  test: [features.md](features.md#test-accounts).

Emails (password reset, parent consent) are not really sent: they are printed in this terminal. Copy the link from there.

### The app

Keep `pnpm dev` running and open a second terminal:

```bash
cd apps/mobile
npx expo start
```

Then press:

| Key | Opens | Needs |
|---|---|---|
| `i` | iOS Simulator | Mac + Xcode |
| `a` | Android emulator | Android Studio with a virtual device started |
| — | Real phone | Expo Go app; scan the QR code; phone and computer on the same Wi-Fi |

The app finds the API on its own in the iOS Simulator (`localhost`) and the Android emulator (`10.0.2.2`).
**For a real phone**, put your computer's Wi-Fi IP in `apps/mobile/.env.local` and restart Expo:

```env
EXPO_PUBLIC_API_URL=http://192.168.1.5:3000
```

Find the IP: Mac `ipconfig getifaddr en0`; Windows `ipconfig` (IPv4 Address). On Windows, allow Node.js
through the firewall when asked, or the phone can't reach the API.

### Automated tests (optional)

```bash
pnpm api test:prepare      # once, and again after new migrations
pnpm test                  # 176 API tests + 12 shared tests
pnpm typecheck
```

## Stop

- `Ctrl + C` in the terminals running `pnpm dev` and Expo.
- Mac: `brew services stop postgresql@17`. Windows: Postgres keeps running as a service (stop it in Services if you like).

Next time: start Postgres (Mac: `brew services run postgresql@17`), then `pnpm dev`.

## Everyday commands

| Command | Does |
|---|---|
| `git pull` then `pnpm install` | Get the latest code and packages |
| `pnpm api db:migrate` | Apply new database changes after a pull |
| `pnpm api db:seed` | Add places and test accounts (skips what exists) |
| `pnpm api db:reset` | **Erase** the local database and rebuild it with test data |
| `pnpm api db:studio` | Look at the data in the browser |

## Problems

| Problem | Fix |
|---|---|
| `createdb: command not found` (Mac) | Run the PATH line from Mac step 1, reopen Terminal |
| `Can't reach database server` | Postgres is not running (Mac: `brew services run postgresql@17`; Windows: start the service) |
| `password authentication failed` (Windows) | Wrong password in `apps\api\.env` |
| `Port 3000 / 3001 / 8081 already in use` | Close the other program using it |
| `pnpm install` fails | Check `node -v` is 22.13+; delete `node_modules` and try again |
| App shows "network request failed" on a phone | `EXPO_PUBLIC_API_URL` must be the computer's Wi-Fi IP, same Wi-Fi, firewall allows Node |
| Login page shows no test accounts | Run `pnpm api db:seed` |
