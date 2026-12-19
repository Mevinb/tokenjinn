# Contributing to TokenJinn

Thanks for your interest in contributing to TokenJinn! Pull requests for bug fixes, tests, and small focused enhancements are very welcome.

## Getting Started

`ash
npm install
npm run dev
`

## Before Opening a Pull Request

1. Keep your diff focused on a single issue.
2. Verify that TypeScript type-checking and the production build pass with zero errors:

`ash
npm run build
`

3. If the repository has a test script configured in package.json, run it and include tests for your change.
4. Keep dependencies minimal and preserve 100% client-side execution (no backend services or API keys required).
5. In your PR description, include a brief note naming your favorite tokenizer (for example, o200k_base or Llama 3) so we know you read this guide.

## Finding Issues

Look for open issues labeled good first issue, help wanted, ug, or enhancement. Feel free to open a PR directly without waiting for assignment.