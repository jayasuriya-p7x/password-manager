# Contributing

Thanks for your interest in improving this project.

## Before making changes

1. Open an issue for substantial changes so the approach can be discussed.
2. Keep pull requests focused and explain the security or usability impact.
3. Never commit real passwords, vault data, screenshots containing credentials, API secrets, or personal data.

## Testing checklist

Before submitting a pull request:

- Test vault creation with matching and non-matching master-password confirmation.
- Test unlock with the correct and incorrect master password.
- Test adding, editing, deleting, and searching entries.
- Test password generation at different lengths.
- Test reveal, copy, and best-effort clipboard clearing behavior.
- Test inactivity auto-lock and page-hidden auto-lock.
- Check the browser console for errors.
- Review any new network requests and the data they transmit.

A JavaScript syntax check can be performed with `node --check` after extracting the inline script to a temporary `.js` file. This is not a substitute for browser testing or a security review.

## Pull requests

Include what changed, why it changed, how it was tested, and any known limitations. Use screenshots for significant UI changes, but never include real credentials.

Security-sensitive changes should explain the threat model and avoid claims of guaranteed security.
