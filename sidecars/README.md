# Sidecars

A sidecar holds one tool's credentials and runs only the commands its policy allows. The agent types `aws …` as usual; the command runs in the sidecar, and the credentials never enter the agent's container.

## Setup

`cwrap.conf`:

```bash
CWRAP_SIDECARS=(aws)
```

```
instances/<name>/sidecars/aws/
├── Containerfile   # FROM cwrap-sidecar, then install the tool
├── policy.toml     # what the agent may run; the agent reads it at /etc/cwrap/sidecars/<tool>/policy.toml
└── secrets/        # the tool's credentials, at /run/secrets in the sidecar only
```

`cwrap build` builds the sidecars, and `cwrap` starts them. If the image has an executable `/usr/local/sbin/sidecar-init`, it runs at start as the tool's user, after the secrets are in place: for tools that read keys only from their own config. The instance image needs `openssh-client` and `socat`.

## policy.toml

```toml
[aws]
option-style = "--name value"   # or "--name=value": the form the tool gets
env = { AWS_SHARED_CREDENTIALS_FILE = "/run/secrets/credentials" }

[aws.options]                   # allowed with every aws command
"--region" = ["eu-west-1", "us-east-1"]
"--no-paginate" = true

[aws.commands."cloudfront get-distribution-config"]
"--id" = { match = "[A-Z0-9]{1,32}", required = true }

[aws.commands."s3 ls"]
args = [{ match = "s3://[a-z0-9.-]{3,63}(/[A-Za-z0-9_./-]{0,512})?" }]
```

- **`target`:** a word the tool takes before the command, such as ssh's host: `target = { match = "web[0-9]+\\.example\\.com" }`.
- **`keep-order = true`:** the tool gets options and args in the order typed; otherwise options come first. For tools like find, where order matters.
- **An option takes one of three values:** `true` for a flag; `["a", "b"]` for exact values; `{ match = "regex" }` for a full match.
- **`required = true`:** the command is refused without that option. A required flag is `{ flag = true, required = true }`.
- **`args`:** the command's positional arguments, in order.
- **Anything not listed is refused,** with the reason.
