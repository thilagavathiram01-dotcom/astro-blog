---
title: "Audit Android Permissions Security with CLI Skills"
description: "Use the official android-permissions-security skill and Android CLI to find and fix permission and IPC vulnerabilities in your Android app."
pubDate: 2026-12-27T14:00:00
heroImage: "https://images.unsplash.com/photo-1550751827-4bd374c3f58b?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "security", "tutorials", "how-to", "developer"]
noindex: false
---

Android permission and IPC vulnerabilities remain a common source of security issues. Weak custom permissions, overly broad URI grants, and spoofable caller checks let malicious apps access data or trigger actions they should not reach. The official `android-permissions-security` skill in the Android skills repository gives AI coding agents precise, up-to-date guidance to audit and remediate these problems.

This skill draws from developer.android.com best practices. It covers runtime permissions, custom permission protection levels, exported component security, Binder-based caller verification, and least-privilege URI handling. Pair it with Android CLI so your agent sees your actual project configuration, minimum SDK, and file paths.

## Why permission audits matter

Many apps declare custom permissions with `protectionLevel="normal"` or use deprecated `signatureOrSystem`. Exported ContentProviders sometimes grant URI permissions with a wildcard `pathPrefix="/"`. Bound services often check intent extras or package-name strings instead of the reliable Binder calling UID. These patterns create confused-deputy risks and data leaks.

The skill systematically checks these areas and recommends concrete fixes that compile against your project's SDK level.

![Android security code review on screen](https://images.unsplash.com/photo-1515879218367-8466d910aaa4?auto=format&fit=crop&w=800&q=80)

## Install the skill with Android CLI

First install or update Android CLI if you have not already. Then add the skill:

```bash
android skills add android-permissions-security
```

Or install it for a specific agent:

```bash
android skills add --agent=gemini android-permissions-security
```

Once installed, open your project in an agent that supports skills (Gemini, Claude, Codex, or Android Studio with skills) and ask it to audit permissions. Example prompts:

- "Audit this Android project for permission and IPC security issues."
- "Review AndroidManifest.xml and bound services for weak custom permissions and caller verification gaps."
- "Apply the android-permissions-security skill and suggest remediations."

The agent loads the skill's guidance and examines your manifests, providers, services, and runtime permission flows. It reports issues with file paths and line numbers that match your codebase.

## Key checks the skill performs

The skill looks for several high-impact problems:

- Custom permissions set to `normal`, `dangerous`, or the deprecated `signatureOrSystem`. It recommends upgrading to `signature` or `signature|knownSigner` (API 31+) with `android:knownCerts`.
- ContentProviders that lack separate `readPermission` and `writePermission`, or that grant wildcard URI paths. It advises scoped path prefixes and proper permission declarations at the manifest root.
- Caller identity checks that rely on intent extras or package-name strings. It directs you to use `Binder.getCallingUid()` plus signature verification via `PackageManager.hasSigningCertificate`.
- Bound services that call `checkCallingOrSelfPermission` or omit method-level checks on mutating operations.
- Runtime permission flows that skip `shouldShowRequestPermissionRationale`, request fine and background location together, or cache grant state in memory.
- Broadcasts sent without an explicit package or receiver permission.

These checks follow current platform rules, including knownSigner partner permissions (API 31+) and identity-sharing broadcast options (API 34+).

## Practical remediation examples

Declare a signature-level custom permission:

```xml
<permission
    android:name="com.example.app.permission.ACCESS_SECURE_API"
    android:protectionLevel="signature" />
```

For partner apps on API 31+, use knownSigner:

```xml
<permission
    android:name="com.example.app.permission.PARTNER_API"
    android:protectionLevel="signature|knownSigner"
    android:knownCerts="@array/trusted_partner_certs" />
```

Protect a ContentProvider with granular permissions and a scoped URI grant:

```xml
<provider
    android:name=".SecureDataProvider"
    android:authorities="com.example.app.provider"
    android:exported="true"
    android:readPermission="com.example.app.permission.READ_DATA"
    android:writePermission="com.example.app.permission.WRITE_DATA"
    android:grantUriPermissions="true">
    <grant-uri-permission android:pathPrefix="/shared/" />
</provider>
```

In a bound service, enforce permissions inside mutating methods and verify the caller with Binder:

```kotlin
val callingUid = Binder.getCallingUid()
// Then verify signing certificate for the UID
enforceCallingPermission(
    "com.example.app.permission.WRITE_DATA",
    "Caller lacks WRITE_DATA permission"
)
```

For media selection, prefer the Photo Picker (`ActivityResultContracts.PickVisualMedia`) over broad storage permissions. Always query `ContextCompat.checkSelfPermission` at the point of use and catch `SecurityException`.

![Secure coding and lock concept](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Runtime permission flow tips

Request foreground location first. Only after the user grants it should you request `ACCESS_BACKGROUND_LOCATION` in a separate step. On permanent denial, direct the user to app settings with `Settings.ACTION_APPLICATION_DETAILS_SETTINGS`. Never cache permission state; always check at invocation time.

For URI sharing, grant temporary, scoped access with `grantUriPermission` and revoke it when finished. Prefer persistable URI permissions only when durable access is required, and audit `contentResolver.persistedUriPermissions` regularly.

## Combine with other Android CLI capabilities

The permissions skill works well alongside other CLI features. After an audit, you can use `android preview` to render Compose screens that show permission rationale dialogs, or `android signals` to inspect production crashes related to `SecurityException`. For a full workflow that includes real-device testing, see our earlier guide on [Android CLI Compose Previews and Crashlytics](/blog/android-cli-compose-previews-crashlytics-guide/).

Keep skills updated:

```bash
android skills update --all
```

## Conclusion

The android-permissions-security skill turns a manual, error-prone review into a guided audit that respects your project's SDK levels and actual code. Install it through Android CLI, point your agent at your manifest and services, and address the reported issues before they reach users or the Play Store. Combined with least-privilege design and proper runtime flows, this approach reduces the surface area for IPC and permission attacks.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/8KVg1wWfTVE"
    title="Check out the latest Android CLI commands and Android skills"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Android Developers Blog: Compose Previews, Crashlytics signals, profiling, and 40+ skills (15 December 2026)
- android/skills repository: security/android-permissions-security/SKILL.md (last updated 17 December 2026)
- Android CLI skills documentation: developer.android.com/tools/agents/android-cli
- YouTube: Android Developers channel, "Check out the latest Android CLI commands and Android skills"
