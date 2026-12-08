# Content Blocking and DNS

## Important distinction
Android Private DNS is an operating-system networking setting. An ordinary browser app must not silently change it or imply that an in-app setting controls all device traffic.

## Proposed browser feature
VEYRA may provide browser-level content blocking using supported GeckoView capabilities, request interception, or a maintained blocking integration. The implementation must be validated against the chosen GeckoView version.

## User controls
- Protection on/off.
- Clear explanation of protection scope.
- Optional per-site allow/block controls.
- Filter-list source, update cadence, and failure behavior documented.
- Custom DNS provider configuration only if a supported app-scoped networking architecture is implemented.

## Limitations to disclose
- Browser-level filtering does not necessarily cover other apps.
- Encrypted DNS does not itself block every advertisement or tracker.
- Some sites may break when resources are blocked.
- VPN-based filtering requires a separate Android VPN service and explicit user consent; it is not equivalent to a simple browser toggle.

Do not ship a fake toggle that changes no network behavior.
