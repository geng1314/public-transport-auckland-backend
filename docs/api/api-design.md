# API Design

## API Versioning

All public APIs will use the following versioning scheme:

/api/v1

## Route API

### Get Routes

```http
GET /api/v1/routes

Returns a list of available public transport routes.

Get Route
GET /api/v1/routes/{id}

Returns detailed information about a specific route.

Stop API
Get Stops
GET /api/v1/stops

Returns available public transport stops.

Get Stop
GET /api/v1/stops/{id}

Returns detailed information about a specific stop.

Real-Time Vehicle API
Get Vehicle Positions
GET /api/v1/vehicles/positions

Returns current vehicle positions.

API Design Principles
RESTful API design
Versioned endpoints
DTO-based request and response models
Consistent error responses
Validation at the API boundary
Pagination for collection endpoints