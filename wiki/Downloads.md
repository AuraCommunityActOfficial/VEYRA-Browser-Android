# Downloads

**Status: Feature guide template.** Exact UI labels and behavior must be verified against a released app.

## Expected workflow
1. Start a download from a website.
2. Review the file and its source.
3. Monitor progress in the browser or Android notification, where supported.
4. Cancel or retry if those controls are available.
5. Open the completed file only if you trust its source.

## APK files
Android installation is handled by the system package installer. VEYRA must not bypass Android confirmation, device policy, or security protections.

## Troubleshooting
- Check network connectivity and available storage.
- Confirm requested notification or file access.
- Check whether the server supports resuming.
- Do not repeatedly bypass warnings after validation or installation failures.
