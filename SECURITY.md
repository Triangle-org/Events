# Security policy

## Supported versions

Security reports are reviewed against the current default branch. Check the installed package version and its declared Triangle Engine compatibility before reporting.

## Report a vulnerability

Send reports privately to [security@localzet.com](mailto:security@localzet.com). Do not publish exploit details in issues or pull requests. Include the affected package and runtime versions, impact, and a minimal reproduction with synthetic data. Do not send credentials, personal information, or production event payloads.

There is no published response-time or backport SLA. Coordinate public disclosure after a fix or mitigation is available.

## Operational boundary

The events component does not provide application authorization or shared state across workers. Applications must validate event data, bound listener work, and use an external broker when delivery must cross process boundaries.
