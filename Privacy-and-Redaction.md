# Privacy & Redaction

## Default Rule

Treat all raw dashboard captures, metadata exports, and contact sheets as sensitive until they have been reviewed and approved for publication.

## Do Not Publish

- Credentials, tokens, cookies, API keys, or Kubernetes secrets.
- Internal hostnames, IP addresses, cluster names, namespaces, or service URLs.
- Usernames, email addresses, client identifiers, or personally identifiable information.
- Alert payloads, log messages, traces, or metrics containing production or customer data.
- Raw screenshots that reveal internal topology, live values, or lab identifiers.

## Safe Sharing Process

1. Select only the minimum evidence needed for the intended audience.
2. Redact sensitive text and visual details; cropping alone may not be enough.
3. Review each exported image at full resolution.
4. Store the sanitized derivative separately from the original capture.
5. Obtain the required approval before publishing externally.

## Documentation Principles

- Describe sensitive systems at the appropriate level of abstraction.
- Prefer anonymized examples and synthetic values in public materials.
- State when an image is sanitized or illustrative.
- Update or remove previously published material if a privacy issue is found.

## Reporting a Concern

If you identify sensitive content in this repository, avoid reproducing it in an issue. Contact the repository owner privately with the file path and a short description of the exposure.
