**Description**

The rate limit for requests exceeded.

**Pattern error**

```json
{
  "code": 429,
  "message": "TOO_MANY_REQUESTS",
  "description": "You have exceeded the limit of {LIMIT_NUMBER} requests per hour."
}
```