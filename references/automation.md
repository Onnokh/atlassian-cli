# Automation, Output, CI

Sources:
- https://developer.atlassian.com/cloud/acli/guides/manage-command-chaining-and-output-redirection/
- https://developer.atlassian.com/cloud/acli/guides/use-acli-on-ci/

## Chaining

```bash
acli jira workitem search --jql 'project = TEST' --limit 10 && echo "Completed"
```

## Redirect output

```bash
acli jira workitem search --jql 'project = TEST' --limit 10 --csv > output.csv
```

## JSON + jq

```bash
acli jira workitem view ACLI-100 --json | jq '.fields.summary'
```

## CI install (example)

Install script example:

```bash
#!/bin/bash
set -euo pipefail

curl -LO "https://acli.atlassian.com/linux/latest/acli_linux_amd64/acli"
chmod +x ./acli
./acli --help
```

CI auth example (token stored as CI secret variable):

```bash
printf '%s' "$BOT_API_TOKEN" | ./acli jira auth login --email bot@company.com --site hello.atlassian.com --token
```
