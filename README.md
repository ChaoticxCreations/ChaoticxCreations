# John Clark

### Founder of Nets Up · Building connected mobile and web products

I turn ideas and operational problems into working software. My main project is **Nets Up**, a sports discovery app connected to public registration and a staff management web tool. I’m interested in **Forward Deployed Engineering** roles where understanding the user’s workflow matters as much as implementing the solution.

[Explore Nets Up](https://netsupapp.com/) · [iPhone app](https://apps.apple.com/us/app/nets-up/id6790268025) · [Architecture & engineering case studies](https://github.com/ChaoticxCreations/nets-up-overview)

## What I’m building

| For participants | For organizations |
| --- | --- |
| Public sports maps, nearby programs, friends and invitations, messages, team schedules, and QR check-in | Facilities and spaces, registration, reservations, memberships, POS, teams and leagues, staff access, reports, and record imports/exports |

The mobile app, public portal, and staff web tool share a **TypeScript / Node.js / Express API** and **PostgreSQL / Prisma** data model. Web and API services run on **Google Cloud Run**, with separate staging and production environments.

## Problems I’ve worked through

- **Interrupted payments:** signed Stripe Connect webhooks and recovery workflows reconcile checkout when a participant loses connectivity before confirmation.
- **Shared schedules:** recurring practices, conflict previews, and single-session edits stay connected across the staff tool and iPhone app.
- **Organization boundaries:** staff permissions, competing registrations/bookings, repeat imports, and private-field filtering tested against staging PostgreSQL.
- **Deployment and recovery:** verified Cloud Run releases, alert delivery, and a temporary Cloud SQL restore drill.

**[Read the full Nets Up case study →](https://github.com/ChaoticxCreations/nets-up-overview)**

## How I work

I own product direction, requirements, interface decisions, integration setup, testing, and release decisions. I use **AI-assisted development** to implement and iterate, and check the results through automated tests, browser exercises, and physical iPhone testing. Prospective customer conversations help me decide which workflows to improve next.

Nets Up is an early-stage product seeking its first organization client. My portfolio distinguishes implemented features and tested scenarios from customer-specific work still ahead.

## Technologies

**Mobile:** React Native · Expo · React Navigation · React Native Maps  
**Web:** React · Next.js · Tailwind CSS · Leaflet  
**Backend:** TypeScript · Node.js · Express · REST APIs · PostgreSQL · Prisma  
**Integrations & delivery:** Stripe Connect · webhooks · Resend · Google Cloud · Docker · Expo EAS · PowerShell

## A little background

I grew up playing soccer, basketball, football, tennis, and other sports through both public and private programs. Today I volunteer with a high school varsity football program. That perspective is part of why I built Nets Up: make nearby activities easier to discover and participation easier to manage.
