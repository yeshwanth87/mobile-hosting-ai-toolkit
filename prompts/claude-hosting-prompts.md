# AI Prompt Templates for Mobile App Hosting

Copy any prompt below, replace the `[bracketed]` details with your project info, and paste it into Claude to plan hosting safely and clearly.

> **Safety reminder:** Never paste real passwords, secret API keys, or private client data into any prompt.

---

## 1. Choose a Beginner-Friendly Hosting Stack

Use this before starting a client project to compare realistic options.

```text
I am a freelance developer planning the backend and hosting for a mobile app.
Please recommend 2–3 beginner-friendly hosting setups and compare their trade-offs.

Project details:
- App type: [e.g., booking app / fitness tracker / AI chat assistant]
- Platform: [e.g., iOS & Android with Flutter / React Native]
- Core features needed: [e.g., user login, database, image uploads, push notifications]
- Expected initial users: [e.g., under 500 users in month 1]
- Monthly hosting budget: [e.g., free tier to start, under $25/month]
- My backend experience level: [e.g., beginner, prefer managed services]

For each option, please explain:
1. What services I would use for auth, database, storage, and custom APIs
2. Main free-tier limits or scaling risks to watch out for
3. What the client will need to own or pay for long term
```

---

## 2. Mobile vs. Backend Security Boundary Check

Use this to double-check that sensitive logic and keys stay off the user's phone.

```text
Review this list of features and third-party integrations for my mobile app:
[List features, e.g., user login, Stripe payments, OpenAI/Claude API calls, image uploads, admin dashboard]

Tell me in plain English:
1. Which actions can safely happen inside the mobile app
2. Which actions MUST run on a hosted backend server (and why)
3. The top 5 security mistakes beginners make with this setup and how to prevent them
```

---

## 3. Cost & Usage Risk Review

Use this before launch to avoid surprise hosting bills.

```text
Help me estimate potential hosting cost spikes for a mobile app with these usage patterns:
- Expected active users: [number]
- Heavy actions: [e.g., uploading photos, calling an AI API, real-time chat]
- Hosting services planned: [e.g., Supabase + Cloudflare Workers]

Identify:
1. Which features could trigger unexpected charges first
2. Simple limits or safeguards (like rate limits, file size caps, or caching) I should add before launch
3. Questions I should ask the client about their expected traffic
```

---

## 4. Plain-English Client Handoff Summary

Use this after setup to write clear documentation for a non-technical client.

```text
Write a clear, non-technical 1-page hosting handoff summary for my client based on these details:
- App name: [App Name]
- Hosting services used: [e.g., Supabase for database/login, Render for API]
- Who owns the billing accounts: [Client / To be transferred]
- Expected monthly cost range: [e.g., $0 starter tier, ~$20–$30 once traffic grows]
- Backup & support notes: [e.g., daily backups enabled; contact details for renewals]

Avoid jargon where possible and include a short "What happens if traffic grows?" section.
```
