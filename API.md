### This Wiki page is about the API routes of Momentum

#### The following routes are currently available

#### All api routes can only be accessed by providing a valid api key in the "x-api-key" header

Available keys are: "username", "email", "accountId", "discordId"

#### GET `/api/getuser/:key/:value`

#### POST `/api/user/:key/:value`

Accepts JSON from body formatted like:

```json
{
    "fieldToUpdate": "banned",
    "newValue": "false"
}
```

#### GET `/api/getprofile/accountId/:value`