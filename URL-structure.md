# URL Structure

## App

#### `/` - Home page

- If user has filled in input: You said today was a good day for these reasons
- If user has not filled in input: "Was today a good day?"

#### `/account` - User's account page
#### `/history` - User's history
#### `/logged-out` - User has logged out, no need to show "Was today a good day?" question

## API

#### GET `/api`

```json
{
  "user": {},
  "today: {}
}
```

#### GET `/api/history`

```json
[
  { "date": "2016-09-28", "status": "1" },
  { "date": "2016-09-29", "status": "0" }
]
```