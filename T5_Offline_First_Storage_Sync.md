# T5 – Implement offline-first storage, notifications and background data synchronization

**Domain:** App Development (26T-M2-AD)  
**Main Output:** Resilient mobile experience  
**Project:** Meghiran Intern Companion App (26T-M2-AD-P01)

---

## Objective
Implement offline-first storage, notifications and background data synchronization.

---

## Solution Summary

### Offline-first storage
- **AsyncStorage** keys:
  - `@user` – session
  - `@tasks` – full task list (auto-saved on every change)
  - `@offline_queue` – pending submissions when offline
- App loads persisted user + tasks on startup
- UI works fully from local data; network is an enhancement

### Network awareness
- `expo-network` polls connectivity every few seconds
- `isOnline` flag in global state
- Dashboard and Tasks screen show Online / Offline status
- When offline, submit still succeeds locally and is queued

### Background / queue sync
- `syncOfflineQueue()` in `api.ts` processes `@offline_queue` when online returns
- Successful items removed; failed items kept for next attempt
- Triggered automatically when network check reports online

### Notifications
- `expo-notifications` included in dependencies and `app.json` plugins
- Ready for local/push notifications (deadline reminders, mentor review alerts)
- Architecture supports scheduling from task deadlines

### Key files
- `src/context/AppContext.tsx` – persist + network effect + queue on submit
- `src/services/api.ts` – `syncOfflineQueue()`
- `package.json` – `@react-native-async-storage/async-storage`, `expo-network`, `expo-notifications`
- `app.json` – notifications plugin

### How to verify
1. Log in → submit task while online → status Submitted  
2. Simulate offline (`isOnline` false) → submit another → message “Saved offline…”  
3. Restore online → queue processes on next network check  
4. Kill and reopen app → user and tasks restored from AsyncStorage  

---

**Status:** Completed  
**Evidence:** AsyncStorage, offline queue, expo-network in source
