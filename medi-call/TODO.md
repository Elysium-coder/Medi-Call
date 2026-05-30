# Pharmacy Management System - Implementation TODO

## Step 1: Align blueprint structure
- [ ] Keep changes under existing `medi-call/` (per confirmation)
- [ ] Ensure backend folder matches required names and file structure (or add `pharmacy-system/backend|frontend` inside `medi-call` if needed)

## Step 2: Fix backend MVC + routing
- [ ] Normalize controllers to strict MVC responsibility (controllers only; models contain schema; middleware auth)
- [ ] Ensure routes map to controllers using exact required endpoints/paths

## Step 3: Enforce authentication constraints
- [ ] Unique email + phone across system during registration
- [ ] Max 3 Admin accounts total (block on 4th)
- [ ] Staff Pending cannot login; admin approval activates staff

## Step 4: Inventory + sales automation (atomicity)
- [ ] Rewrite POS/Sales invoice creation to decrement `Batch.currentStockQuantity` in a transaction
- [ ] Create low-stock `AlertLog` when stock falls below `LowStockThreshold`

## Step 5: Credit tracking
- [ ] Update `CreditAccount.TotalOutstandingBalance` for Unpaid/Partially Paid sales
- [ ] Flag overdue accounts if overdue > 30 days using dueDate/lastPaymentDate

## Step 6: Cascading deletes
- [ ] Ensure delete operations cascade correctly (invoice->items, prescriptions->items if needed)
- [ ] Verify constraints when deleting batches/medicines

## Step 7: AI refill simulation endpoint
- [ ] Add backend endpoint/function calculating refill alerts from Prescription.RefillFrequencyDays + sales history
- [ ] Add frontend module calling endpoint for customers

## Step 8: Frontend dashboards + role routing
- [ ] Implement AdminDashboard, Staff POS, Customer dashboards as specified
- [ ] Ensure ProtectedRoutes enforce role-based access

## Step 9: End-to-end validation
- [ ] Smoke test flows: register/approve staff login, POS checkout stock decrement + alerts, credit balance updates, AI alerts

