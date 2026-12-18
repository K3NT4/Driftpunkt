# Public Export Manifest

Created: 2026-12-18T09:00:03+01:00

## Export Policy

- Public exports contain release packages only.
- The latest installation package is included.
- The latest upgrade package is cumulative and should normally be used first.
- Older upgrade packages are retained as fallback and release history.
- Up to the latest 3 upgrade packages are included.
- Selected logo and screenshot assets are included for README presentation.
- License, security policy, issue templates, and the manual release workflow are copied from the development repository.
- Application code and dependencies are included inside the release archives. Private Git history, live environment files, deployment secrets, runtime customer data, and internal planning documents are excluded.

## Exported Packages

| Type | Version | Package | SHA-256 |
| --- | --- | --- | --- |
| install | 2.0.5 | `packages/driftpunkt-install-2.0.5.zip` | `8e86c4fa067176d16ff142b14abaf7bb14f70bd555a5ef4b120de21fabb19837` |
| upgrade | 2.0.5 | `packages/driftpunkt-upgrade-2.0.5.zip` | `933cdb484e9ca04a6495cb8fb3c0bf6a0c08f5db7bbf396af674237743e83fdc` |
| upgrade | 2.0.4 | `packages/driftpunkt-upgrade-2.0.4.zip` | `e4fc09d3f2dc22ec4e0d704ac17cb40a67e3ba2931867a53e350428b341cebc2` |
| upgrade | 2.0.3 | `packages/driftpunkt-upgrade-2.0.3.zip` | `cb36cf2e90432ef25b5ce40d294d1648f810e2c2ad15e59c626fc1845ea27d03` |

## Exported README Assets

- `assets/branding/logo-wide.png`
- `assets/branding/logo-icon.png`
- `assets/branding/logo-wide-v2.svg`
- `assets/branding/logo-wide-v2-dark.svg`
- `assets/branding/driftpunkt-icon-v2.svg`
- `assets/screenshots/homepage.png`
- `assets/screenshots/public-status.png`
- `assets/screenshots/contact-page.png`
- `assets/screenshots/maintenance-mode.png`
- `assets/screenshots/customer-portal.png`
- `assets/screenshots/customer-ticket.png`
- `assets/screenshots/customer-mobile.png`
- `assets/screenshots/technician-portal.png`
- `assets/screenshots/technician-overview.png`
- `assets/screenshots/technician-tickets.png`
- `assets/screenshots/coordinator-portal.png`
- `assets/screenshots/admin-dashboard.png`
- `assets/screenshots/login-admin.png`
- `assets/screenshots/login-technician.png`
- `assets/screenshots/login-customer.png`
