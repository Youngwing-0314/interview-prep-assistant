# Design: AI Interview Prep Assistant

One-page design for TRACKER-97: data model, screens, auth flow, and what's out of scope for now.

## Data model

```
topics ◀── problem_topics ──▶ problems ◀── attempts ──▶ users (Supabase Auth)
```

| Table | Main fields | Notes |
|---|---|---|
| `problems` | `id`, `title` (unique), `difficulty` (Easy / Medium / Hard), `leetcode_url` | Shared by all users. A user adds a problem the first time they log it. |
| `topics` | `id`, `name` (unique) | e.g. Array, Hash Table, Two Pointers |
| `problem_topics` | `problem_id`, `topic_id` | Join table: a problem can have several topics, and a topic has many problems. |
| `attempts` | `id`, `user_id`, `problem_id`, `solved` (true/false), `time_spent_min`, `stuck_on` (text), `attempted_at` (date) | One row each time a user works on a problem. |

- Users are stored by Supabase Auth; `attempts.user_id` is the Supabase user id.
- Weak-topic analysis: join `attempts` → `problem_topics` → `topics`, then compare solve rate and average time per topic.

## Screens

1. **Sign in / Sign up**: email and password, handled by Supabase Auth.
2. **Dashboard**: progress chart, AI weak-topic report, and the recommended next problem.
3. **Log a problem**: pick a problem (or add a new one with title, difficulty and topics), then enter solved, time spent, where I got stuck, and the date. Goes back to the dashboard after saving.
4. **History**: past attempts sorted by date, filterable by topic.

## Auth flow

1. The React app signs the user in with Supabase Auth and gets a JWT.
2. Every request to the FastAPI backend sends the JWT in the `Authorization: Bearer <token>` header.
3. FastAPI verifies the token's signature with Supabase's signing key, reads the user id from it (the `sub` claim), and only reads or writes that user's `attempts`.

## Out of scope for now

- Mock interviews with AI follow-up questions (milestone 5)
- Importing history from LeetCode automatically (no official API; users log problems by hand)
- A mobile app (web only)
- Social features such as leaderboards or sharing