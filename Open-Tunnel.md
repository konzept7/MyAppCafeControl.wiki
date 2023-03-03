# Connect to local proxy

## Setup

- Docker
- AWS CLI

## Open Tunnel

Open a terminal:

```shell
aws iotsecuretunneling open-tunnel --destination-config thingName=<thing name>,services=SSH --timeout-config maxLifetimeTimeoutMinutes=600 --profile=<profile-name> --region=eu-central-1
```

Copy the sourceAccessToken.



