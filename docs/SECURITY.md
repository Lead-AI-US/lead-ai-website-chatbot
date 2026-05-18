# Security

## Status

Planned

Security controls must be reviewed again when widget and backend code are added.

## Requirements

- Do not commit secrets, `.env` files, or customer data.
- Validate widget requests and allowed origins.
- Sanitize visitor input before storage, display, or AI processing.
- Do not expose private business settings in client-side code.
- Avoid logging personally identifiable visitor information.
- Add rate limiting or abuse controls before production use.

## Reporting

Report security concerns privately to the maintainer before public disclosure.
