# Hobo

A personal task and calendar app — create events, manage checklists, and stay organized.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | React Native + Expo |
| Language | TypeScript |
| Navigation | Expo Router (file-based) |
| Styling | NativeWind (Tailwind CSS for RN) |
| Server state | TanStack Query |
| Client state | Zustand |
| Backend | Supabase (Postgres + Auth + Realtime) |
| Builds & publish | EAS (Expo Application Services) |
| Error tracking | Sentry |

---

## Project Structure

```
hobo/
├── app/                          # Screens (file = route, powered by Expo Router)
│   ├── (tabs)/
│   │   ├── calendar.tsx          # Calendar screen
│   │   └── tasks.tsx             # Tasks / checklist screen
│   └── _layout.tsx               # Root layout (navigation shell)
│
├── src/
│   ├── features/
│   │   ├── tasks/                # Everything related to tasks
│   │   │   ├── components/       # Task-specific UI components
│   │   │   ├── hooks/            # Task-specific logic hooks
│   │   │   └── types.ts          # Task type definitions
│   │   │
│   │   └── calendar/             # Everything related to calendar
│   │       ├── components/       # Calendar-specific UI components
│   │       ├── hooks/            # Calendar-specific logic hooks
│   │       └── types.ts          # Calendar/event type definitions
│   │
│   ├── shared/
│   │   ├── components/           # Reusable UI (Button, Modal, Input, etc.)
│   │   ├── hooks/                # Reusable logic hooks
│   │   └── lib/
│   │       ├── supabase.ts       # Supabase client setup
│   │       └── queryClient.ts    # TanStack Query client setup
│   │
│   └── types/
│       └── index.ts              # Global shared types
│
├── supabase/
│   └── migrations/               # Database schema migrations (SQL)
│
├── eas.json                      # Expo build profiles (dev / preview / prod)
└── README.md
```

---

## Getting Started (when you're ready)

### Prerequisites

```bash
brew install node
npm install -g expo-cli eas-cli
```

### Install & run

```bash
npx create-expo-app@latest hobo --template tabs
cd hobo
npx expo install nativewind tailwindcss @supabase/supabase-js @tanstack/react-query zustand
npx expo start
```

### Publishing

```bash
eas build --platform all
eas submit --platform all
```

---

## Learning Resources

Work through these in order before diving into the code:

1. **JavaScript** — https://javascript.info
2. **React** — https://react.dev
3. **React Native** — https://reactnative.dev
4. **SQL basics** — https://sqlbolt.com
5. **Expo docs** — https://docs.expo.dev
6. **Supabase docs** — https://supabase.com/docs

---

## Roadmap

- [ ] Auth (sign up / log in)
- [ ] Task checklist (create, complete, delete tasks)
- [ ] Calendar view (create and view events)
- [ ] Due dates on tasks
- [ ] Reminders / push notifications
- [ ] Cloud sync across devices
- [ ] App Store + Google Play release
