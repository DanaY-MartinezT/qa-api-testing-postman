# TC-API-002

## Title
Verify GET /posts/{id} with non-existing ID returns 404

## Preconditions
- Postman is installed
- API endpoint is available

## Steps
1. Send a GET request to https://jsonplaceholder.typicode.com/posts/9999

## Expected Result
- Status code is 404 Not Found
- Response body is empty or indicates error