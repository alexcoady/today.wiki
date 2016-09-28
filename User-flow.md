# User flow

## Sign in / register

- `/` Hit site at homepage - user is not logged in so no authentication information is provided
- User selects "Good day" or "Bad day" CTAS (Choice is saved in localstorage / cookie for now)
- User is prompted to log in or register (Single action)
- User chooses a log-in / register method (facebook, twitter, local?)

### If user is new

- User lands on `/account` where they are reminded of their choice (Good day / Bad day)
- User is prompted for qualifying information that constitutes a good day for them
- User saves changes + is redirected to `/`

### If user is returning

- User lands on `/` where they are half-way through the input journey (Should fill in why today was a good day)

## Input

- User lands on on `/`
- User selects "Good day" or "default"

### If user selects "Good day"

- Positive message: "Nice work!", "Awesome!", "So good", etc
- Prompted to say what made it a good day (From their settings, plus text field)
- Prompted to share their day
- Shown some stats: "This is your fourth good day this week, nice!"

### If user selects "default"

- Short sympathetic message: "Ah, Damn 😞", "Sorry Alex", "Huh. That's no good"
- Prompted to try some of their good day things tomorrow
- Directed to their thank bank (v2)
- Directed to reddit `r/aww`
- Reminded of recent positivity: "Everyone has down days, good job that yesterday was better"