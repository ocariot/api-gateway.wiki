**Description**

Specified resource does not exist. Usually when the URI is incorrect or the resource is not found, or even no longer exists.

**Pattern error**

```json
{
  "code": 404,
  "message": "{resource name} not found!",
  "description": "{resource name} not found or already removed. A new operation for the same resource is not required."
}
```

The resource names currently used are:
- Application
- Child
- Children Group
- Educator
- Family
- Health Professional
- Institution
- Body Fat
- Environment
- Physical Activity
- Sleep
- Weight