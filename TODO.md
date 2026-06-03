# Medi-Call TODO

## Phase 1: Diagnose & align ports (5000 vs 5001)
- [x] Inspect frontend axios baseURL (client/src/api/axiosConfig.js)
- [x] Inspect backend listener port (server/server.js)
- [x] Update axiosConfig baseURL to match backend port (5000)
- [ ] (Alternative) If backend is intended to run on 5001, update backend PORT env/config instead


## Phase 2: Retest
- [ ] Restart backend + frontend and verify registration/login endpoints connect

