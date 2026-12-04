# Mobile App Hosting Basics (Plain-English Guide)

When someone installs a mobile app from the App Store or Google Play, the app on their phone is only **half of the system**. Think of the mobile app as the **dining room** of a restaurant—and hosting as the **kitchen and storage room** running online 24/7.

This guide explains the core hosting pieces most mobile apps need, without heavy cloud jargon.

## The 5 Core Pieces of Mobile App Hosting

Not every app needs all five on day one, but understanding them helps you plan accurately for a client.

### 1. Authentication (User Accounts & Login)
Handles sign-up, sign-in, password resets, and "Sign in with Google/Apple."
- **Why not build it from scratch?** Login security is easy to get wrong. Most freelancers use a managed authentication service.

### 2. Database (Structured Data)
Stores organized information such as user profiles, bookings, messages, or product listings.
- **Common types:** Relational/SQL databases (great for structured records like orders and invoices) and document/NoSQL databases (flexible for rapid prototyping).

### 3. File & Media Storage
Stores images, profile photos, PDFs, audio, or video uploaded by users.
- **Key rule:** Never store large images or videos directly inside a database. Store them in dedicated object storage and save only the file link in your database.

### 4. Backend / API Server (Business Logic)
Runs code on a server you control rather than on the user's phone. You need a backend whenever the app must:
- Protect secret API keys (for example, payment keys or AI API keys)
- Verify permissions before reading or changing data
- Talk to third-party services securely

### 5. Push Notifications & Background Jobs
Sends alerts when the app is closed (like order updates) or runs scheduled tasks (like daily summaries or cleanup jobs).

---

## 3 Common Hosting Approaches for Freelancers

| Approach | Examples | Best For | Things to Watch Out For |
| :--- | :--- | :--- | :--- |
| **Backend-as-a-Service (BaaS)** | Firebase, Supabase, Appwrite | Fast MVPs, solo freelancers who want auth + database + storage in one place | Learn access/security rules carefully so user data isn't left public |
| **Managed App Platforms (PaaS)** | Render, Railway, Fly.io | Custom backend APIs where you want straightforward deployment without managing raw servers | Check sleep/cold-start behavior on starter plans and set spending alerts |
| **Serverless / Edge Endpoints** | Cloudflare Workers, Vercel Functions | Lightweight API endpoints (such as securely calling an AI model from a mobile app) | Execution time limits; not meant for long-running heavy background work |

---

## 3 Mistakes New Freelancers Should Avoid

1. **Putting secret API keys inside the mobile app:** Anything shipped inside an iOS or Android app bundle can be extracted. Always keep secret keys (payments, AI providers, admin keys) on a hosted backend.
2. **Skipping billing alerts and usage caps:** A bug or traffic spike on a client app can trigger unexpected charges if alerts or limits are not configured.
3. **Testing directly against live user data:** Keep separate **development/testing** and **production (live)** projects or environments so experiments never break real users' data.

---

*Next recommended step: Review `checklists/pre-launch-hosting.md` before handing off or launching an app.*
