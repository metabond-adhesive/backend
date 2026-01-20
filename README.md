# Metabond Adhesive Backend

This is a Node.js based backend project which will be used to support the webapp for Metabond Adhesive.

## Description

A RESTful API backend service built with Express.js to provide backend support for the metabond-adhesive frontend application.

## Prerequisites

- Node.js (v14 or higher)
- npm (v6 or higher)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/metabond-adhesive/backend.git
cd backend
```

2. Install dependencies:
```bash
npm install
```

## Running the Application

### Development Mode
```bash
npm run dev
```

### Production Mode
```bash
npm start
```

The server will start on port 3000 by default (or the port specified in the `PORT` environment variable).

## API Endpoints

### Health Check
- **URL**: `/health`
- **Method**: `GET`
- **Description**: Returns the health status of the service
- **Response**:
  ```json
  {
    "status": "OK",
    "timestamp": "2026-01-20T12:00:00.000Z",
    "uptime": 123.456,
    "service": "metabond-adhesive-backend"
  }
  ```

### Root
- **URL**: `/`
- **Method**: `GET`
- **Description**: Returns a welcome message
- **Response**:
  ```json
  {
    "message": "Welcome to Metabond Adhesive Backend API",
    "version": "1.0.0"
  }
  ```

## Project Structure

```
backend/
├── src/
│   └── server.js       # Main application entry point
├── .gitignore          # Git ignore rules
├── package.json        # Project dependencies and scripts
└── README.md          # Project documentation
```

## Environment Variables

- `PORT` - Port number for the server (default: 3000)

## License

ISC
