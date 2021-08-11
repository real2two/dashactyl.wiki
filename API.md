API is completely being redone.

***

Dashactyl has an API, which can be used on billing panels to add an ordering system, or it can be used on Discord bots.

This API would only work if you enable the API via settings.json.

While access all these endpoints, you should be using `application/json`, and a `Bearer TOKEN` on the authorization.

If the token is invalid, or the API is not enabled, you would get a 404.

You would get `{ "status": "body must be an object" }` or `{ "status": "body cannot be an array" }` on a POST request, if the body is not an object, or is an array.

The current API endpoints are:

***

`GET /api/userinfo`

* Query
  * id
    * This should be the Discord user ID.

Example output:

```json
{
  "status": "success",
  "package": {
    "ram": 0,
    "disk": 0,
    "cpu": 0,
    "servers": 0
  },
  "extra": {
    "ram": 0,
    "disk": 0,
    "cpu": 0,
    "servers": 0
  },
  "userinfo": ...,
  "coins": 0
}
```

Errors:

* { "status": "missing id" }
  * You are missing the "id" query.
* { "status": "invalid id" }
  * The user with the inputted ID has never signed up on the dashboard before, or their account got deleted.

***

`POST /api/setplan`

* Body
  * id
    * This should be the Discord user ID. (string)
  * package (optional, ignored if not a string)
    * If you do not set a package, the user's package will reset to the default one.
    * If you set a package, the package will become the user's package.

Example output:

```json
{
  "status": "success"
}
```

Errors:

* { "status": "missing id" }
  * You are missing the "id" body, or "id" is not a string.
* { "status": "invalid id" }
  * The user with the inputted ID has never signed up on the dashboard before, or their account got deleted.
* { "status: "invalid package" }
  * The package variable is set. The package with the name of the package variable does not exist.

***

`POST /api/setresources`

* Body
  * id
    * This should be the Discord user ID. (string)
  * ram / disk / cpu / servers (at least one of these are required, ignored if not a number, minimum 0, maximum 999999999999999)
    * The amount of [resource type] you want to set.

Example output:

```json
{
  "status": "success"
}
```

Errors:

* { "status": "missing id" }
  * You are missing the "id" body, or "id" is not a string.
* { "status": "invalid id" }
  * The user with the inputted ID has never signed up on the dashboard before, or their account got deleted.
* { "status: "invalid package" }
  * The package variable is set. The package with the name of the package variable does not exist.
* { "status": "`[resource type (ram/disk/cpu/server)]` size" }
  * The number of [resource type] is under 0 or over 999999999999999.

***

`POST /api/setcoins`

* Body
  * id
    * This should be the Discord user ID. (string)
  * coins
    * The number of coins you want a user to have. (number)

Example output:

```json
{
  "status": "success"
}
```

Errors:

* { "status": "id must be a string" }
  * You are missing the "id" body, or "id" is not a string.
* { "status": "invalid id" }
  * The user with the inputted ID has never signed up on the dashboard before, or their account got deleted.
* { "status: "coins must be number" }
  * The coins variable is not a number.
* { "status": "too small or big coins" }
  * The number of coins is under 0 or over 999999999999999.