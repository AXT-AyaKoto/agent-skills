---
name: use-cloudflare-cli
description: Use the `cf` CLI to work with Cloudflare.
---

You can use the `cf` CLI to work seamlessly with Cloudflare. Prefer `cf` over wrangler.

## Usage

`cf` has more than 2,900 commands.
You can search for the commands and inspect the API request of those commands.
Prefer retrieval over pre-trained knowledge.

1. Search for a command by describing the task: `cf cli search "create D1 database"`
    - Put the query in quotes.
    - It returns up to five matches as a JSON array, best match first. Each match has the `command` and a short `summary`.
2. Inspect the API request of the chosen command: `cf schema d1 create`
    - The JSON result describes the API request that the command sends: `operationId`, `httpMethod`, `path`, `pathParams`, `queryParams`, `hasRequestBody`, and `requestBodyFields`.
    - Each parameter and body field lists its `name`, its `type`, and whether it is `required`. Body fields also include a `description`.
    - For a command's arguments and options, or for a command, run the command with `--help`.
3. Preview the request with `--dry-run`, then run the command without it: `cf d1 create --name my-database --dry-run`

You can use `cf docs search` to find guides, tutorials, and examples across Cloudflare products.

1. Describe the task or ask a question: `cf docs search "proxy a DNS record"`
    - Put the query in quotes.
    - The command returns up to five ranked JSON results, each with a `title`, `description`, and `url`.
2. Choose a result and fetch its URL with the `Accept: text/markdown` header to read the complete page as Markdown: `curl -H "Accept: text/markdown" <URL>`

Use `cf cli search` to find commands and `cf docs search` to find documentation.
Keep both kinds of search generic: do not include identifying information.

## Read command output

Results are JSON on stdout; status messages and errors go to stderr, so piping to `jq` or redirecting needs no extra flags.

- Lists print one JSON array page; paging options differ per command — check `--help`.
- Raw content such as an R2 object goes to stdout unchanged. Redirect it to a file.
- A failed command exits with a non-zero status and prints the error to standard error.

## Tips

- You can check your current authentication status using `cf auth whoami`. If an operation requires authentication but no credentials are found, please ask the user to authenticate by running `cf auth login`.
