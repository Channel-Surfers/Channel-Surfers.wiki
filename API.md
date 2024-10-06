Every API endpoint is at the url `https://<base-url>/api/<endpoint>`.

## Endpoints

### `/posts` - Get site-wide posts.
If the user is authenticated, then posts will be blocked accordingly

Search Params:

| Name          | Description                                                                  | Type                | Default |
| ------------- | ---------------------------------------------------------------------------- | ------------------- | ------- |
| `page`        | The page to get                                                              | integer             | `0`     |
| `filter`      | Filter posts by a specific type (`subscribed` requires user to be logged in) | `all`, `subscribed` | `all`   |
| `sort`        | Sort posts by a field                                                        | `votes`, `date`     | `votes` |
| `reverseSort` | Whether to reverse the sort direction of the `sort` field                    | boolean             | `false` |

### `/c/[channel]/posts` - Get posts for a specific public channel.
If the user is authenticated, then posts will be blocked accordingly

Search Params:

| Name          | Description                                                                  | Type                | Default |
| ------------- | ---------------------------------------------------------------------------- | ------------------- | ------- |
| `page`        | The page to get                                                              | integer             | `0`     |
| `filter`      | Filter posts by a specific type (`subscribed` requires user to be logged in) | `all`, `subscribed` | `all`   |
| `sort`        | Sort posts by a field                                                        | `votes`, `date`     | `votes` |
| `reverseSort` | Whether to reverse the sort direction of the `sort` field                    | boolean             | `false` |

### `/c/private/[channel_id]/posts` - Get posts for a specific private channel.
If the user is authenticated, then posts will be blocked accordingly

Search Params:

| Name          | Description                                                                  | Type                | Default |
| ------------- | ---------------------------------------------------------------------------- | ------------------- | ------- |
| `page`        | The page to get                                                              | integer             | `0`     |
| `filter`      | Filter posts by a specific type (`subscribed` requires user to be logged in) | `all`, `subscribed` | `all`   |
| `sort`        | Sort posts by a field                                                        | `votes`, `date`     | `votes` |
| `reverseSort` | Whether to reverse the sort direction of the `sort` field                    | boolean             | `false` |
