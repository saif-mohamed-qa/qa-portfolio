# API Testing with Postman

A Postman collection testing the public [DummyJSON](https://dummyjson.com) Users API.
It covers the full CRUD cycle, a negative test, and authentication: login
saves the access token to a collection variable, and the protected request
sends it as a Bearer token. A full collection run passes
**18/18 assertions, 0 failed**.

> Note: DummyJSON simulates writes — created, updated, and deleted users are not
> persisted on the server. The responses are still real HTTP responses, which is
> what these tests verify.

## Requests

| # | Request | Method & endpoint | Expected | Assertions |
| --- | --- | --- | --- | --- |
| API-01 | Get User By ID | `GET /users/1` | 200 | Status is 200; firstName is "Emily" |
| API-02 | Get Users With Limit | `GET /users?limit=3` | 200 | Status is 200; exactly 3 users returned |
| API-03 | Get Non-Existent User (negative) | `GET /users/9999` | 404 | Status is 404; error message includes "not found" |
| API-04 | Create User | `POST /users/add` | 201 | Status is 201; created user id is 209 |
| API-05 | Update User | `PUT /users/1` | 200 | Status is 200; firstName updated to "Emma" |
| API-06 | Delete User | `DELETE /users/1` | 200 | Status is 200; `isDeleted` is true |
| API-07 | Login | `POST /auth/login` | 200 | Status is 200; accessToken and refreshToken exist; user data is correct; saves accessToken to a collection variable |
| API-08 | Get Current User | `GET /auth/me` (Bearer `{{accessToken}}`) | 200 | Status is 200; current user is Emily |

## How to run

1. Import `API_Testing.postman_collection.json` into Postman.
2. Open the **API Testing** collection and click **Run**.
3. Run the collection — all 18 assertions should pass.

## What this shows

- GET, POST, PUT, and DELETE requests with JSON bodies
- Query parameters (`?limit=3`)
- Negative testing (requesting a user that does not exist)
- Status-code verification: 200, 201, and 404
- Automated assertions with `pm.test` / `pm.expect` in Postman test scripts
- Authentication with Bearer tokens and collection variables (`{{accessToken}}`)
- Chaining requests: the login response feeds the protected request
- Running a full collection with the Collection Runner
