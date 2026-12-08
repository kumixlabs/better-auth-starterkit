# @kumix/better-auth-ui

## 0.2.0

### Minor Changes

- [`d612cc2`](https://github.com/kumixlabs/better-auth-starterkit/commit/d612cc2d00a8b5b19b547084651fe91508ceaef9) Thanks [@kumixio](https://github.com/kumixio)! - Migrate to `@kumix/ui` 0.9.0 APIs across all views. `@kumix/ui` peer range is now `>=0.9.0`.
  
  - **Select**: pass `items` to every `Select` and wrap options in `SelectGroup` (additional fields, admin users, API keys, billing, activity, OAuth clients, invite member, teams).
  - **Menu links render as real anchors**: `UserButton` and `SwitchAccountSubmenuContent` now use `render={<Link href />}` on menu items instead of `navigate()` in `onClick`, so ctrl/cmd-click and "open in new tab" work. Admin nav tabs use plain `<a>` with `buttonVariants` instead of `Button render={<a />}`.
  - **ThemeToggleItem**: focus delegation now targets `[data-active]` (matches Base UI tabs in `@kumix/ui` 0.9), uses `closeOnClick={false}` instead of `preventDefault()` in `onSelect`; theme can be activated with Enter/Space.
  - **AdditionalField date picker**: calendar month range spans 100 years back / 10 years forward and always includes the stored date's year (fixes unreachable stored dates with the `dropdown` caption layout). Switch `onCheckedChange` passes the boolean value directly.
  - **OAuthClients dialog**: form is a plain `<form>` with a TanStack `form.Subscribe` submit button (disabled while submitting/validating) instead of `AuthFormRoot` / `AuthFormSubmitButton`.
  - Minor fixes: `EditMemberRolesDialog` uses `index !== -1`, `LinkedAccount` icon fallback, `OrganizationMemberRow` teams cell, `InviteMemberDialog` role checkboxes use `onCheckedChange`, `DropdownMenuTrigger` in admin user inspector renders its `Button` as a child.

## 0.1.6

### Patch Changes

- [`1a59438`](https://github.com/kumixlabs/better-auth-starterkit/commit/1a59438fb48da21032f0449b81ea0ac9c72f6816) Thanks [@kumixio](https://github.com/kumixio)! - Sync latest upstream registry updates: refreshed admin users, API keys, delete-user, email-OTP, organization (profile, roles, teams, invitations, members, dialogs), settings (avatar, email, profile, password, sessions), two-factor dialogs, passkey, multi-session, OAuth provider views; add `email/email-colors.ts`, `lib/theme-plugin-base.ts`, and `organization/sanitize-slug.ts` helpers. Rewrite all imports to Kumix conventions (`@kumix/ui/ui/*`, `@kumix/utils`, `@kumix/ui/custom/toast` replacing `sonner`, relative lib/view paths, `useHydrated`) and substitute `getAuthErrorBodyMessage` with `getAuthErrorMessage` for current `@better-auth-ui/core`.

## 0.1.5

### Patch Changes

- [`043cfda`](https://github.com/kumixlabs/better-auth-starterkit/commit/043cfda3b985cecdaec8bc73ddf62c8b2ae0be2c) Thanks [@kumixio](https://github.com/kumixio)! - Sync latest upstream updates: consolidated organization table row skeleton, refreshed admin users, API keys, auth form, delete-user, email-OTP, forgot-password, magic-link, sign-in/sign-up, organization members & invitations, active sessions, and sign-in-username views. Rewrite imports to Kumix conventions (`@kumix/ui/ui/*`, `@kumix/utils`, `@kumix/ui/custom/toast` replacing `sonner`, relative lib and view paths).

## 0.1.4

### Patch Changes

- [`c48f42d`](https://github.com/kumixlabs/better-auth-starterkit/commit/c48f42d57638ee68c539d52b17a886873ef6e5e2) Thanks [@kumixio](https://github.com/kumixio)! - Sync latest upstream view updates (email-otp, magic-link, provider-button, change-password, linked-account, sign-in, two-factor dialog, sign-in-username, verify-email) and rewrite imports to Kumix conventions: `@kumix/ui/ui/*`, `@kumix/utils`, `@kumix/ui/custom/toast` replacing `sonner`, relative lib paths, and `useHydrated` from `@kumix/ui/hooks/use-hydrated`.

## 0.1.3

### Patch Changes

- [`ee00d8b`](https://github.com/kumixlabs/better-auth-starterkit/commit/ee00d8b915462572aa5346656d89f8792f2ab5af) Thanks [@kumixio](https://github.com/kumixio)! - Fix upstream imports to Kumix conventions (`@kumix/ui/ui/*`, `@kumix/utils`, relative paths), sync upstream UI updates (agent-approval, device-authorization, oauth-consent, oauth-select-account, accept-invitation, authorized-application), bump dependencies, and add missing `username/` entry in README.

## 0.1.2

### Patch Changes

- [`8d039b5`](https://github.com/kumixlabs/better-auth-starterkit/commit/8d039b5d3ae7e5f590972cf9e312543e348b8660) Thanks [@kumixio](https://github.com/kumixio)! - Sync upstream auth features and update dependencies:
  - Add Empty state UI when 2FA is disabled in `TwoFactorSettings`.
  - Support `baseURL` and `callbackURL` in `SignUp`.
  - Add null-safety for Bowser user agent parsing in `ActiveSession`.
  - Update `InviteMemberDialog` to use `onCheckedChange` for role selection.
  - Bump `@kumix/ui` to `^0.4.0` and `better-auth` to `^1.7.7`.

## 0.1.1

### Patch Changes

- [`00f005c`](https://github.com/kumixlabs/better-auth-starterkit/commit/00f005c554ba9392c09be0b6dda21cc442d0edcb) Thanks [@kumixio](https://github.com/kumixio)! - Refactor error handling to use localized messages via `getAuthErrorMessage` and `getAuthErrorCode` from `@better-auth-ui/core`. Copy, image upload/delete, and linked account errors now use localization keys instead of raw error strings. User profile section is hidden when avatar is disabled and no profile fields are configured.

## 0.1.0

### Minor Changes

- [`c2d2574`](https://github.com/kumixlabs/better-auth-starterkit/commit/c2d2574f6f08fc22086d46e95d22b9cdc7cb272f) Thanks [@kumixio](https://github.com/kumixio)! - Initial release of the Kumix Better Auth UI component package.
