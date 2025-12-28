# City CRUD API

Basic Express.js REST API for managing City resources using in-memory storage.

## Setup

```bash
npm install
npm start
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/cities` | Get all cities |
| GET | `/cities/:id` | Get city by ID |
| POST | `/cities` | Create new city |
| PUT | `/cities/:id` | Update city |
| DELETE | `/cities/:id` | Delete city |

## City Model

```json
{
  "id": 1,
  "name": "New York",
  "country": "USA",
  "population": 8419000
}
```

Required fields: `name`, `country`

## Example Usage

```bash
# Get all cities
curl http://localhost:3000/cities

# Create city
curl -X POST http://localhost:3000/cities \
  -H "Content-Type: application/json" \
  -d '{"name":"Paris","country":"France","population":2161000}'

# Update city
curl -X PUT http://localhost:3000/cities/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"NYC","country":"USA","population":8500000}'

# Delete city
curl -X DELETE http://localhost:3000/cities/1
```