---
"@kumix/better-auth-ui": minor
---

Migrate to `@kumix/ui` 0.9.0 APIs across all views. `@kumix/ui` peer range is now `>=0.9.0`.

- **Select**: pass `items` to every `Select` and wrap options in `SelectGroup` (additional fields, admin users, API keys, billing, activity, OAuth clients, invite member, teams).
- **Menu links render as real anchors**: `UserButton` and `SwitchAccountSubmenuContent` now use `render={<Link href />}` on menu items instead of `navigate()` in `onClick`, so ctrl/cmd-click and "open in new tab" work. Admin nav tabs use plain `<a>` with `buttonVariants` instead of `Button render={<a />}`.
- **ThemeToggleItem**: focus delegation now targets `[data-active]` (matches Base UI tabs in `@kumix/ui` 0.9), uses `closeOnClick={false}` instead of `preventDefault()` in `onSelect`; theme can be activated with Enter/Space.
- **AdditionalField date picker**: calendar month range spans 100 years back / 10 years forward and always includes the stored date's year (fixes unreachable stored dates with the `dropdown` caption layout). Switch `onCheckedChange` passes the boolean value directly.
- **OAuthClients dialog**: form is a plain `<form>` with a TanStack `form.Subscribe` submit button (disabled while submitting/validating) instead of `AuthFormRoot` / `AuthFormSubmitButton`.
- Minor fixes: `EditMemberRolesDialog` uses `index !== -1`, `LinkedAccount` icon fallback, `OrganizationMemberRow` teams cell, `InviteMemberDialog` role checkboxes use `onCheckedChange`, `DropdownMenuTrigger` in admin user inspector renders its `Button` as a child.
