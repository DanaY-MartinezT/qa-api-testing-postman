# TC-API-001

## Title
Verify GET /posts returns a list of posts

## Preconditions
- Postman is installed
- API endpoint is available

## Steps
1. Send a GET request to https://jsonplaceholder.typicode.com/posts

## Expected Result
- Status code is 200 OK
- Response body contains a list of posts
- Each post contains:
  - userId
  - id
  - title
  - body