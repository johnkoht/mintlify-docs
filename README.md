# SimplePractice Insurance API Documentation

A sample API documentation site demonstrating documentation patterns for healthcare insurance integrations. This prototype showcases how to document clearinghouse/payer integration flows including eligibility checks, claim submission, and ERA retrieval. Styled with SimplePractice brand colors.

**Note:** This is a portfolio piece created by John Koht to demonstrate API documentation skills. It is not a production system or affiliated with any company.

## Overview

This documentation covers:

- **Eligibility Verification** - Real-time coverage and benefits checks
- **Claim Submission** - Professional claim (837P) submission workflow
- **Status Tracking** - Claim lifecycle monitoring
- **ERA Retrieval** - Electronic Remittance Advice (835) processing
- **Webhooks** - Real-time event notifications

## Local Development

```bash
cd docs
npx mintlify dev
```

The site will be available at http://localhost:3000

## Validation

```bash
cd docs
npx mintlify validate
```

## Deployment

### Option 1: Mintlify Hosting (Recommended)

1. Push this repository to GitHub
2. Sign up at [mintlify.com](https://mintlify.com)
3. Connect your GitHub repository
4. Deploy automatically on push

### Option 2: Vercel

1. Push this repository to GitHub
2. Import the project in Vercel
3. Set the root directory to `docs`
4. Deploy

## Project Structure

```
simplepractice/
├── context/
│   └── product-brief.md     # Project requirements and planning
├── docs/
│   ├── docs.json            # Mintlify configuration
│   ├── introduction.mdx     # API overview
│   ├── authentication.mdx   # Auth and security
│   ├── guides/
│   │   ├── submitting-claim.mdx
│   │   └── handling-webhooks.mdx
│   ├── api-reference/
│   │   ├── eligibility.mdx
│   │   ├── claims.mdx
│   │   └── remittance.mdx
│   ├── webhooks.mdx
│   └── errors.mdx
└── README.md
```

## Technology

- [Mintlify](https://mintlify.com) - Documentation framework
- MDX - Markdown with React components

## Author

**John Koht**  
[LinkedIn](https://linkedin.com/in/johnkoht) | [GitHub](https://github.com/johnkoht)

---

*This is a sample API documentation site created to demonstrate documentation patterns for insurance platform integrations.*
