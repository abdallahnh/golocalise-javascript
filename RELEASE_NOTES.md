# GoLocalise SDKs 1.3.0

iOS, Android and JavaScript.

- **OTA turned off:** when a project turns OTA off, the server answers `410` with code `ota_disabled`. `refresh()` now reports a `disabled` result (`{ status: 'disabled' }` in JavaScript, `RefreshResult.Disabled` on Android, `.disabled` on iOS), drops the saved release for that locale, and the app shows its bundled text. Earlier versions treated the `410` as a failed refresh and kept showing the last downloaded text. If your code switches over every refresh result, add the new case. Custom cache adapters can implement the optional `remove(key)`; without it the client saves an empty value instead.
- **Plurals (iOS, Android):** `pluralTranslations(namespace)` lists plural keys with the release's raw forms.
- **Android:** `androidString()` and `androidQuantityString()` return release text as `strings.xml` has it (`%1$s`, `&amp;` decoded, resource names as keys), with a `formatOf` guard so `String.format()` never throws. The public API is now recorded and checked on every build.

Nothing was removed or changed from 1.2.0.
