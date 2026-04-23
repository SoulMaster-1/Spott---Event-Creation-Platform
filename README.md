# Spott - AI Event Organiser

Spott is a full-stack event discovery and management platform for creating, publishing, registering for, and managing events. It combines AI-assisted event creation, location-based event discovery, authenticated user flows, QR-code tickets, organizer dashboards, and attendee check-in workflows in one modern web app.

The project is built with Next.js, React, Convex, Clerk, Gemini, Tailwind CSS, and shadcn-style UI components.

## Highlights

- AI event generator that converts a short organizer prompt into a polished event title, description, category, ticket type, and suggested capacity.
- Event creation workflow with date/time validation, India-focused state and city selection, cover image search through Unsplash, free/paid ticket settings, capacity limits, and theme customization.
- Public event discovery with featured, popular, category-based, title search, and location-based browsing.
- Secure authentication and user profile storage with Clerk and Convex.
- Attendee registration flow with duplicate-registration prevention, capacity checks, cancellation support, and QR-code ticket generation.
- Organizer dashboard with registrations, check-in rate, capacity tracking, paid-event revenue calculation, attendee search, CSV export, and QR scan check-in.
- Pro feature gating through Clerk plan checks for unlimited events and custom theme colors.

## Tech Stack

| Area | Technology |
| --- | --- |
| Frontend | Next.js 16, React 19, Tailwind CSS |
| Backend / Database | Convex |
| Authentication | Clerk |
| AI | Google Gemini API |
| Forms / Validation | React Hook Form, Zod |
| UI | Radix UI, Lucide React, Sonner |
| Tickets | react-qr-code, html5-qrcode |
| Images | Unsplash API, Next Image |

## Core User Flow

1. A user signs in with Clerk.
2. The user completes onboarding with location and interest preferences.
3. Organizers create events manually or generate event details using AI.
4. Attendees discover events by search, category, popularity, or city/state.
5. Attendees register for an event and receive a QR-code ticket.
6. Organizers manage attendees, export registration data, and check people in by scanning QR codes.

## Project Structure

```text
app/
  api/generate-event/        Gemini-powered event generation endpoint
  (auth)/                    Clerk sign-in and sign-up pages
  (main)/create-event/       Organizer event creation flow
  (main)/my-events/          Organizer dashboard and attendee management
  (main)/my-tickets/         Attendee tickets and QR codes
  (public)/events/           Public event detail and registration pages
  (public)/explore/          Event discovery pages

components/                  Shared UI, header, cards, modals, image picker
convex/                      Schema, queries, mutations, auth config
hooks/                       Convex query/mutation helpers and user sync hooks
lib/                         Categories, utilities, and location helpers
public/                      Static assets
```

## Getting Started

### Prerequisites

- Node.js 20 or newer
- npm
- Convex account and project
- Clerk application
- Google Gemini API key
- Unsplash access key

### Installation

```bash
npm install
```

### Environment Variables

Create `.env.local` in the project root and configure the services used by the app.

```env
NEXT_PUBLIC_CONVEX_URL=
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
CLERK_JWT_ISSUER_DOMAIN=
GEMINI_API_KEY=
NEXT_PUBLIC_UNSPLASH_ACCESS_KEY=
```

Notes:

- `NEXT_PUBLIC_CONVEX_URL` comes from your Convex deployment.
- `CLERK_JWT_ISSUER_DOMAIN` is used by Convex to validate Clerk auth tokens.
- `GEMINI_API_KEY` powers the `/api/generate-event` endpoint.
- `NEXT_PUBLIC_UNSPLASH_ACCESS_KEY` is used by the event cover image picker.

### Run Locally

Start Convex in one terminal:

```bash
npx convex dev
```

Start the Next.js app in another terminal:

```bash
npm run dev
```

Open the local URL printed by Next.js, usually:

```text
http://localhost:3000
```

## Available Scripts

```bash
npm run dev      # Start the local Next.js development server
npm run build    # Create a production build
npm run start    # Run the production build
npm run lint     # Run ESLint
```

## Main Features

### AI-Assisted Event Creation

Organizers can describe an event idea in plain language. The Gemini-powered API generates structured event details that automatically fill the creation form, reducing the time needed to create professional event listings.

### Event Discovery

Users can explore upcoming events through featured listings, popular events, category pages, title search, and India-based state/city filters.

### Registration and Ticketing

The registration system prevents overbooking and duplicate signups. Every confirmed registration receives a unique QR-code ticket that can be viewed from the attendee's ticket dashboard.

### Organizer Dashboard

Organizers get a dedicated event dashboard with attendee lists, capacity usage, check-in counts, check-in rate, paid-event revenue estimates, attendee search, and CSV export.

### QR Check-In

On event day, organizers can scan attendee QR codes from the dashboard. The backend validates the ticket, checks organizer ownership, and prevents repeat check-ins.

### Monetization-Ready Pro Gating

The app includes plan-aware UI and backend checks for premium features such as unlimited event creation and custom theme colors.

## Resume Points

- Built a full-stack AI event management platform using Next.js, React, Convex, and Clerk, covering the complete lifecycle from event creation to attendee check-in.
- Integrated Google Gemini to generate structured event metadata from natural-language prompts, reducing manual event setup effort for organizers.
- Designed a real-time Convex data model for users, events, and registrations with indexed queries for organizer dashboards, event search, category filtering, and ticket lookup.
- Implemented secure authentication and user synchronization with Clerk, including protected organizer actions and ownership checks for dashboards, exports, deletion, and QR check-ins.
- Developed a QR-code ticketing system with capacity enforcement, duplicate registration prevention, cancellation handling, and scan-based attendee check-in.
- Created an organizer analytics dashboard with registration counts, check-in rate, pending attendees, paid-event revenue calculation, attendee search, and CSV export.
- Added discovery features such as location-based browsing, event search, category filtering, featured/popular sections, and Unsplash-powered cover image selection to improve event visibility.

## Future Improvements

- Add payment gateway integration for online paid ticket purchases.
- Add email reminders and ticket confirmation emails.
- Add editable event details after publishing.
- Add calendar export for attendees.
- Improve CSV export escaping for names or fields containing commas.
- Add automated tests for registration, capacity, and QR check-in edge cases.

## License

This project is currently private and intended for learning, portfolio, and demonstration use.
