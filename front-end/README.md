# Tomato Book – Desktop Frontend (Product-ready demo)

This project follows your desktop UI standard:
- Left sidebar nav: Dashboard / Tasks / Calendar / Pomodoro / Insights
- Profile & Settings at bottom (modal)
- Clean card-based layout, easy to extend
- Decision Support System (DSS) integrated into Dashboard + Insights with explainable scoring

## Run
```bash
npm install
npm run dev
```

## What is implemented (frontend-only, demo data)
### Dashboard
- Total/Active/Completed/Overdue stats
- DSS "Recommended for Now" (rule-based scoring + explanation)
- Light-user focus: remaining tasks & priority breakdown

### Tasks
- Full CRUD (create/edit/delete)
- Filters: search / priority / status / due / sort
- Drag & drop reorder
- Details panel + start focus (links to Pomodoro)
- Data persisted in LocalStorage (mock DB)

### Calendar
- Month/week view
- Tasks with due dates shown as events
- Click event -> open task details
- Click date -> jump to tasks (quick create hint)

### Pomodoro
- Focus/Break modes
- Start/Pause/Reset
- Settings: focus/break minutes
- Attach session to a task (optional)
- Session log persisted in LocalStorage

### Insights
- 7d/30d overview metrics
- Created vs completed trend chart
- DSS recommendations list with actions

## Where to hook Spring Boot later
- `src/services/http.ts` has axios instance + token helper
- `src/features/**/taskApi.ts` currently calls mock db; replace with real API calls
