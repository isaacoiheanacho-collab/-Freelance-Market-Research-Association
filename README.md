# Freelance Market Research Association (FMRA)

Standalone public survey for independent product and services research.

## Deployment

Static site. Import this repository into a separate Vercel project with the project root set to the repository root and no build command. The published survey is at `/`.

The included `vercel.json` applies a Content Security Policy that permits the external survey script and Web3Forms submission endpoint while blocking inline scripts.

## Survey handling

- The existing Web3Forms endpoint and access key are retained.
- Existing survey field names are retained.
- Responses are processed by Web3Forms and made available in the existing Web3Forms account dashboard.
- The survey is research only; it does not offer memberships, financial products, or cohort slots.

## Privacy

The survey includes optional, affirmative consent for email updates. Do not include sensitive personal information in free-text answers. Web3Forms' own processing and retention terms also apply.
