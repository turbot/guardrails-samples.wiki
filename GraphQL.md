Turbot exposes a GraphQL API which end users may query against.

## Command line

There are two ways to run GraphQL queries

- Turbot CLI
- curl

The [Turbot CLI](https://turbot.com/v5/developers) is the preferred method

## Using the Turbot CLI

The Turbot CLI can execute GraphQL queries using the [graphql command](https://turbot.com/v5/docs/reference/cli/commands/graphql).

## Using curl

If preferring to use curl, below is an example of how to execute a GraphQL query using **curl**.

#### Linux
```
curl \
  --request POST \
  --user $TURBOT_ACCESS_KEY_ID:$TURBOT_SECRET_ACCESS_KEY \
  --header 'Content-Type: application/json' \
  --data-raw '{ "query":"<GRAPHQL_QUERY>","variables":<GRAPHQL_VARIABLES> }' \
  $TURBOT_GRAPHQL_ENDPOINT
```

#### Windows
```
curl --request POST --user %TURBOT_ACCESS_KEY_ID%:%TURBOT_SECRET_ACCESS_KEY% --header 'Content-Type: application/json' --data-raw "{ \"query\":\"<GRAPHQL_QUERY>\",\"variables\":<GRAPHQL_VARIABLES> }" %TURBOT_GRAPHQL_ENDPOINT%
```
Replacing:

- **<GRAPHQL_QUERY>**: Replace with a valid GraphQL query to execute
- **<GRAPHQL_VARIABLES>**: Replace with variable to be used by GraphQL query or {} if none

The above example assumes that the following environment variables are set:
| | |
| ------------------------ | --------------------------------------------------------------------------------------------- |
| TURBOT_ACCESS_KEY_ID | Unique Access Key |
| TURBOT_SECRET_ACCESS_KEY | Unique Secret Access Key |
| TURBOT_GRAPHQL_ENDPOINT | GraphQL endpoint for a turbot workspace has format: `https://<TURBOT_WORKSPACE>-turbot.cloud.turbot-dev.com/api/latest/graphql` |

### Example

The example GraphQL query will return the title of a single random policy type.

```
{
  policyTypes(filter: "limit:1") {
    items {
      title
    }
  }
}
```

Where the GraphQL variables is empty `{ }`

#### Linux
Linux **curl** command
```
curl \
  --request POST \
  --user $TURBOT_ACCESS_KEY_ID:$TURBOT_SECRET_ACCESS_KEY \
  --header 'Content-Type: application/json' \
  --data-raw '{ "query":"{ policyTypes(filter: \"limit:1\") { items { title} } }","variables":{ } }' \
  $TURBOT_GRAPHQL_ENDPOINT
```

#### Windows
Windows **curl** command
```
curl --request POST --user %TURBOT_ACCESS_KEY_ID%:%TURBOT_SECRET_ACCESS_KEY% --header "Content-Type: application/json" %TURBOT_GRAPHQL_ENDPOINT% --data-raw "{ \"query\":\"{ policyTypes(filter: \\\"limit:1\\\") { items { title} } }\",\"variables\":{ } }"
```

Which will return `{"data":{"policyTypes":{"items":[{"title":"Access Key"}]}}}`
