# Campus Notification System Frontend

This is a production-quality frontend application for evaluating and viewing campus notifications, built using Next.js and Material UI.

## Features

- **All Notifications Page**: View paginated notifications fetched from the API.
- **Priority Inbox Page**: Displays the top 10 most critical notifications based on priority and recency using a custom **Min Heap Priority Queue** implementation.
  - *Priority order*: Placement > Result > Event
  - *Recency*: Newer notifications are prioritized over older ones.
- **Responsive UI**: Fully responsive Material UI design without generic styling frameworks like Tailwind.
- **Custom Filtering & Pagination**: Filter by type, and navigate pages cleanly.
- **Dynamic Feedback**: Loading states, error handling (for authorization or network issues), and empty UI states.
- **Scalable Architecture**: Clean Next.js App Router structure with customized Hooks, Services, Types, Components, and Utils.

## Tech Stack
- **Next.js 14** (App Router)
- **React**
- **TypeScript**
- **Material UI** (Emotion)
- **Axios**

## Project Structure
```text
src/
├── app/               # Next.js App Router Pages and Layouts
├── components/        # Reusable Material UI components
├── hooks/             # Custom React Hooks (useNotifications)
├── services/          # API Services (Axios)
├── types/             # TypeScript definitions
└── utils/             # Algorithms and Utilities (Min Heap)
```

## Setup Instructions

1. **Install Dependencies**
```bash
npm install
```

2. **Environment Variables**
Create a `.env.local` file in the root directory (one is provided by default):
```env
NEXT_PUBLIC_API_BASE_URL=http://4.224.186.213/evaluation-service
```

3. **Run Development Server**
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

4. **Production Build**
```bash
npm run build
npm start
```

## Architectural Decisions & Constraints Addressed

- **No Tailwind/Redux**: Avoided as per instructions; entirely styled via Material UI `sx` props and custom themes.
- **Min Heap Optimization**: Rather than sorting the entire array, the system efficiently grabs the top 10 items via an algorithmic Min Heap.
- **Error Handling**: Since the API requires an Authorization token not provided in the requirements, the Axios Service cleanly traps and exposes the `401/403` to the frontend with an `Alert` state rather than crashing. 
