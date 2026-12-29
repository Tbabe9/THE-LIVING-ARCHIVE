# The Living Archive

A knowledge-first platform concept for preserving human experience, professional wisdom, cultural knowledge and learning resources. Book rescue is a supporting programme, not the central purpose.

## Current build

This repository currently contains a responsive static website prototype built with:
- HTML
- CSS
- Vanilla JavaScript
- Google Fonts (optional external font loading)

There are no paid templates, libraries, frameworks or runtime dependencies.

## Run locally

Open `index.html` in a browser. For local development, you can also use any static file server.

## Free hosting

The site can be hosted at no additional cost using GitHub Pages, subject to GitHub's current plan and Pages limits:
1. Open the repository Settings.
2. Select Pages.
3. Choose Deploy from a branch.
4. Select `main` and `/(root)`.
5. Save and wait for the deployment URL.

A custom domain is optional and may have a registration cost. Do not buy one until the brand name and domain availability have been checked.

## Important prototype limitations

- The knowledge and book forms are front-end demonstrations. They do not transmit or store submissions.
- No user accounts, admin dashboard, database, media upload, search index or moderation workflow is connected yet.
- Example story cards are explicitly labelled as themes, not real interviews or published submissions.
- Do not collect sensitive personal information through this prototype.

## Recommended next technical phase

Keep the public website static and free to host initially. When ready, connect a Supabase project on its free tier for:
- Authentication and contributor accounts
- Submission records and review status
- Knowledge-holder profiles
- Searchable stories and archive entries
- Book inventory and donation requests
- Role-based admin access

Use Supabase Row Level Security from the beginning. Store media only after establishing contributor consent, access rules and a retention policy. Never commit API secrets or service-role keys to this repository.

## Brand principle

**Human knowledge. Preserved for generations.**

The Living Archive is about preserving what people know and have lived. Books are one way knowledge travels; they are not the whole mission.
