## Channel variables

Here you can find the list of all variables that can be used for the channels. The type of the variable is always indicated. We try to provide a small explanation for each point here and possibly refer to the documentation.

### Gotify

Both the base url and the key must be specified here. More information can be found [here](https://gotify.net/api-docs#/message/createMessage) in the official documentation.

| Channel  | Environment Variable      | Example                | Type    | Is required |
|----------|---------------------------|------------------------|---------|-------------|
| Gotify   | GOTIFY_BASE_URL           | https://gotify.docker  | string  | true        |
| Gotify   | GOTIFY_KEY                | key                    | string  | true        |

### Pushover

You can find the two keys in your pushover account. You can find more information about where to find them [here](https://pushover.net/api).

| Channel  | Environment Variable      | Example                | Type    | Is required |
|----------|---------------------------|------------------------|---------|-------------|
| Pushover | PUSHOVER_TOKEN            | key                    | string  | true        |
| Pushover | PUSHOVER_USER             | key                    | string  | true        |

### Matrix

| Channel  | Environment Variable      | Type    | Is required |
|----------|---------------------------|---------|-------------|
| Matrix   | MATRIX_BASE_URL           | string  | true        |
| Matrix   | MATRIX_ROOM_ID            | string  | true        |
| Matrix   | MATRIX_ACCESS_TOKEN       | string  | true        |

### Telegram

| Channel  | Environment Variable      | Type    | Is required |
|----------|---------------------------|---------|-------------|
| Telegram | TELEGRAM_API_TOKEN        | string  | true        |
| Telegram | TELEGRAM_CHAT_ID          | string  | true        |

### Discord

| Channel  | Environment Variable      | Type    | Is required |
|----------|---------------------------|---------|-------------|
| Discord  | DISCORD_WEBHOOK_URL       | string  | true        |
| Discord  | DISCORD_BOT_NAME          | string  | false       |

### Slack

| Channel  | Environment Variable      | Type    | Is required |
|----------|---------------------------|---------|-------------|
| Slack    | SLACK_WEBHOOK_URL         | string  | true        |

### Trello

| Channel  | Environment Variable      | Type    | Is required |
|----------|---------------------------|---------|-------------|
| Trello   | TRELLO_KEY                | string  | true        |
| Trello   | TRELLO_TOKEN              | string  | true        |
| Trello   | TRELLO_ID_LIST            | string  | true        |

### Zendesk

| Channel  | Environment Variable      | Type    | Is required |
|----------|---------------------------|---------|-------------|
| Zendesk  | ZENDESK_BASE_URL          | string  | true        |
| Zendesk  | ZENDESK_USERNAME          | string  | true        |
| Zendesk  | ZENDESK_API_TOKEN         | string  | true        |

### osTicket

| Channel  | Environment Variable      | Type    | Is required |
|----------|---------------------------|---------|-------------|
| osTicket | OS_TICKET_BASE_URL        | string  | true        |
| osTicket | OS_TICKET_API_TOKEN       | string  | true        |
| osTicket | OS_TICKET_USERNAME        | string  | true        |
| osTicket | OS_TICKET_EMAIL_RECIPIENT | string  | true        |

### Twillo

| Channel  | Environment Variable      | Type    | Is required |
|----------|---------------------------|---------|-------------|
| Twillo   | TWILLO_ACCOUNT_SID        | string  | true        |
| Twillo   | TWILLO_AUTH_TOKEN         | string  | true        |
| Twillo   | TWILLO_PHONE_NUMBER       | string  | true        |
| Twillo   | TWILLO_MY_PHONE_NUMBER    | string  | true        |

### SMTP

Here you only have to enter your smtp access data and an email address to which you want to send the email.

| Channel  | Environment Variable      | Example                | Type    | Is required |
|----------|---------------------------|------------------------|---------|-------------|
| SMTP     | SMTP_HOST                 | smtp.echgo.org         | string  | true        |
| SMTP     | SMTP_PORT                 | 465                    | integer | true        |
| SMTP     | SMTP_USERNAME             | mail@echgo.org         | string  | true        |
| SMTP     | SMTP_PASSWORD             | Test123                | string  | true        |
| SMTP     | SMTP_EMAIL_RECIPIENT      | mail@gowizzard.de      | string  | true        |

### Webhook

With the webhook you only have to enter the url where you want to send the post request.

| Channel  | Environment Variable      | Example                | Type    | Is required |
|----------|---------------------------|------------------------|---------|-------------|
| Webhook  | WEBHOOK_DOMAIN            | https://webhook.org    | string  | true        |

The required only refers to when you want to use this channel, otherwise the values do not need to be filled in.