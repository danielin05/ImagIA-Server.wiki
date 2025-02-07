# User Quota System Documentation

## Overview
The system implements a configurable daily quota system to control user resource consumption. Each user is assigned a plan that determines their daily usage limit.

## Configuration

### Default Settings
The quota system is configured in `config.js`:

```javascript
defaultPlan = "Free"
planQuota = {
    "Free": 20,
    "Premium": 100
}
```

### Available Plans
- **Free Plan**: 20 units per day
- **Premium Plan**: 100 units per day

## Implementation Details

### User Assignment
- New users are automatically assigned the default "Free" plan
- Administrators can modify individual user plans through the desktop app
- User plans are stored in the database with their profile

### Quota Management
- Usage is tracked daily and resets every 24h
- When quota is exceeded, requests are denied until the next reset

### API Endpoints
- `POST /api/admin/usuarios/quota`: Updates user's quota (admin only)
- `POST /api/admin/usuarios/pln`: Updates user's plan (admin only)

## Error Handling
- Status code 402 (Payment required) when quota exceeded
