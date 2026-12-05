# U LUCK — Stage 1 Architecture

## Maqsad

U LUCK ko pehle free-to-play virtual-coin prototype ke taur par banaya ja raha hai. Real-money deposits, withdrawals, paid entry aur cash prizes is stage mein band rahenge.

## System boundaries

`mobile-app/` Flutter client ke liye reserved hai. Client sirf UI, navigation aur server se aane wali state dikhayega; wallet balances, card dealing, shuffle, turn validation aur results server par authoritative rahenge.

`backend/` NestJS modules ke liye reserved hai: auth, users, games, multiplayer, wallet, rewards, security aur notifications. Teen Patti engine ko pure domain service ke taur par rakhna hoga taa-ke automated tests asaan hon.

`database/` PostgreSQL migrations, constraints aur ledger schema rakhega. Promotional coins aur deposited funds alag ledgers honge; is prototype mein deposit ledger inactive rahega.

`admin-panel/` React/Next.js admin tools ke liye hai. RBAC, two-factor authentication aur immutable admin activity logs zaroori hain. Admin ko completed game results ya cards manipulate karne ki hidden capability nahi di jayegi.

`testing/` ranking, shuffle, turn rules, wallet idempotency, auth aur multiplayer reconnect tests ke liye hai.

## Data ownership

- Game state: backend authoritative.
- Wallet state: backend ledger authoritative.
- Online presence: realtime gateway authoritative, stale sessions expire honge.
- UI state: mobile app local presentation state only.
- Demo players: har jagah saaf `DEMO` label ke saath.

## Stage 1 design direction

Visual identity ko dark plum, ink-black, saffron-gold aur electric mint ke disciplined combination par rakha gaya hai. Memorable element “luck dial” hai: featured Teen Patti card par ek compact glowing radial mark, jo chance ko gambling claim ke baghair visual symbol banata hai. Cards equal template boxes nahi honge; featured game ko zyada space aur secondary games ko compact rail milegi.

Typography: display ke liye geometric sans; body ke liye readable system sans fallback. Copy sentence case mein, simple aur action-oriented hogi.

## Agla implementation order

1. Flutter shell aur navigation.
2. Auth screens aur profile model.
3. Backend auth/users modules.
4. Free-coin ledger aur welcome-bonus idempotency.
5. Teen Patti pure engine + tests.
6. Realtime lobby and rooms.
7. Practice versions of remaining five games.
8. Admin panel and monitoring.

## Security baseline

HTTPS/WSS, Argon2id ya bcrypt password hashing, short-lived access tokens with rotation, rate limiting, strict input validation, server-side authorization, secure random source, idempotency keys for ledger writes, audit logs, encrypted secrets, backups and monitoring required before any release.
