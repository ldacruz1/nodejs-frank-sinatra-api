# My First Backend — Frank Sinatra API

Author: Lucas Gabriel Da Cruz Leite

## Project

This repository contains the completed source for the Qwasar My First Backend exercise. It is a Node.js backend built with Express that exposes HTTP endpoints with information about Frank Sinatra, including a random song, birth date, birth city, wives, a picture redirect, a public route, and a protected route.

## Implementation

- `app.js` starts an Express server on port 8080 and defines the exercise routes.
- `package-lock.json` is preserved from the original Qwasar repository.
- The generated `node_modules` directory from the source repository is intentionally not published.

## Installation

Install Node.js and npm, then install the modules imported by `app.js`:

~~~sh
npm install express express-basic-auth
~~~

No database or external service is required by this implementation.

## Usage

Start the server from the repository root:

~~~sh
node app.js
~~~

The application listens on port 8080. Example requests:

~~~sh
curl http://localhost:8080/
curl http://localhost:8080/birth_date
curl http://localhost:8080/birth_city
curl http://localhost:8080/wives
curl -I http://localhost:8080/picture
curl http://localhost:8080/public
curl -u admin:admin http://localhost:8080/protected
~~~

The protected route uses the demo credentials defined in the exercise source: username `admin` and password `admin`. These credentials are for local educational testing only.

## Routes

| Route | Purpose |
| --- | --- |
| `GET /` | Returns a random Frank Sinatra song. |
| `GET /birth_date` | Returns the birth date. |
| `GET /birth_city` | Returns the birth city. |
| `GET /wives` | Returns the listed wives. |
| `GET /picture` | Redirects to the picture URL used by the exercise. |
| `GET /public` | Returns a public message. |
| `GET /protected` | Returns a message after HTTP Basic Authentication. |

## Qwasar Reference

This project is based on the My First Backend exercise from the Qwasar Upskill curriculum. The repository is organized for portfolio reference while preserving the original application implementation.
