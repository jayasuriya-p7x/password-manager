# Contributing

Thanks for your interest in improving this project.

## Before making changes

1. Open an issue for substantial changes so the approach can be discussed.
2. Keep pull requests focused and explain the security or usability impact.
3. Never commit real passwords, vault exports, API secrets, or personal data.

## Testing checklist

Before submitting a pull request:

- Test vault creation, unlock, lock, and reload.
- Test encrypted backup export and import.
- Test master-password changes with valid and invalid current passwords.
- Test malformed backup files and invalid input.
- Check the browser console for errors.
- Review any new network requests and the data they transmit.
- Test in a modern browser using localhost or HTTPS.

A JavaScript syntax check can be performed with `node --check` after extracting the inline script to a temporary `.js` file. This is not a substitute for browser testing or a security review.

## Pull requests

Include what changed, why it changed, how it was tested, and any known limitations. Use screenshots for significant UI changes, but never include real credentials.
