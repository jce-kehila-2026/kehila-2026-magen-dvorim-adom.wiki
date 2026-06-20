# Recommendation Model

## Objective

The recommendation model is responsible for automatically suggesting the most suitable volunteer for each bee rescue mission.

The main goals are:
- Reduce response time
- Improve assignment efficiency
- Match the right volunteer to each case
- Balance volunteer workload

---

## Recommendation Logic

The system evaluates volunteers based on multiple weighted factors:

### 1. Distance from Incident
Closer volunteers are prioritized to reduce response time.

### 2. Availability Status
Only volunteers marked as **Available** are considered.
Excluded statuses:
- Busy
- Offline
- In Mission

### 3. Current Workload
Volunteers with fewer active missions are prioritized to ensure fair distribution.

### 4. Performance History
Includes:
- Response time
- Mission success rate

### 5. Emergency Level
High priority cases receive immediate assignment to closest available volunteers.

---

## Recommendation Scoring Model

Each volunteer receives a score based on weighted criteria:

- Distance: 40%
- Availability: 25%
- Workload: 20%
- Performance: 15%

The system ranks volunteers from highest to lowest score.

---

## Recommendation Flow

1. Bee Rescue Report Submitted (location, description, images)
2. Coordinator Reviews Report
3. Filter Available Volunteers
4. Calculate Distance to Incident
5. Compute Recommendation Score
6. Rank Volunteers
7. Send Recommendation List
8. Assign Mission and Notify Volunteer

---

## Recommendation Workflow Diagram

---

## Future Improvements

- AI-based prediction for volunteer matching
- Real-time tracking integration
- Traffic-aware routing
- Machine learning optimization

---

## Expected Benefits

- Faster emergency response
- Better workload distribution
- Improved efficiency
- Higher mission success rate
<img width="1132" height="1600" alt="WhatsApp Image 2026-05-29 at 04 23 32" src="https://github.com/user-attachments/assets/1a25a940-3bc9-496b-aa33-7d2712f613b3" />
