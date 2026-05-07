# Firebase Emulator Setup Plan
The goal of this spike is to support the ability to run Firebase Auth + Firestore locally so Playwright tests and development use a deterministic backend instead of production Firebase.

---

## Step 1 — Install Firebase CLI Tools

### Command

```bash
npm install -D firebase-tools
```

### Why

* Provides the Firebase CLI (`firebase` command)
* Required to run local emulators
* Kept as dev dependency for consistent CI + team usage

---

## Step 2 — Initialize Emulators

### Command

```bash
npx firebase init emulators
```

### Select:

* Auth Emulator
* Firestore Emulator
* Emulator UI

### Default ports:

* Auth: 9099
* Firestore: 8080
* UI: 4000

### Output

Creates:

* firebase.json
* .firebaserc (optional)

---

## Step 3 — Install Java (Required Dependency)

### Why

Firebase emulators (Firestore/Auth) require Java runtime.

### Check first

```bash
java -version
```

If missing → install.

### Mac

```bash
brew install openjdk@17
```

### Linux / WSL

```bash
sudo apt install openjdk-17-jdk
```

### Verify

```bash
java -version
```

---

## Step 4 — Start Emulators

### Command

```bash
npx firebase emulators:start
```

or

```bash
npm run emulators
```

### Expected output

* Auth Emulator running (9099)
* Firestore Emulator running (8080)
* Emulator UI (4000)

---

## Step 5 — Verify Emulator UI

Open:

```
http://127.0.0.1:4000
```

You should see:

* Auth section
* Firestore section

---

## Next Step (Not included yet)

* Connect React app to emulator (Auth + Firestore SDK override)
* Replace production Firebase calls in dev/test environment
* Seed emulator data for Playwright

---

## Key Principle

* Emulator = local Firebase backend
* React app still unchanged until explicitly wired
* Java is only required for emulator runtime, not frontend
