---
title: "Migrate to Room 3.0: KMP, Coroutines Guide"
description: "Step-by-step migration from Room 2.x to Room 3.0. Update packages, switch to KSP, adopt coroutines, and use SQLiteDriver for KMP."
pubDate: 2026-12-31T14:00:00
heroImage: "https://images.unsplash.com/photo-1515879218367-8466d910aaa4?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "developer"]
noindex: false
---

Room 3.0 is stable. The library now focuses on Kotlin Multiplatform, drops SupportSQLite as the default path, and requires coroutines plus KSP. Apps that still use Room 2.x need a deliberate migration rather than a simple version bump.

This guide walks through the key changes and the practical steps to move an existing Android project to Room 3.0.3 (or the 3.1.0-rc01 release candidate). All details come from the official Android Developers release notes and migration guide.

![Laptop screen showing programming code](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## Why Room 3.0 Exists

Room 2.x grew Kotlin Multiplatform support starting in 2.7. Room 3.0 completes the shift. It lives in a new package (`androidx.room3`) so it can coexist with 2.x during transition. The team also removed Java code generation and KAPT support so the library stays fully Kotlin-first.

Core breaking changes:

- New Maven group and package: `androidx.room3:room3-runtime` and `androidx.room3.RoomDatabase`.
- SupportSQLite APIs are no longer part of the core. Use `SQLiteDriver` instead. A wrapper artifact exists for gradual migration.
- DAO functions must be suspending (except for reactive types such as Flow).
- KSP is required. KAPT and Java annotation processing are gone.
- Only Kotlin code is generated.

Room 2.x enters maintenance mode. Patch releases will continue with bug fixes, but new features land in 3.x.

## Prepare Your Project

Confirm you use Kotlin 2.0 or higher and the Kotlin Gradle Plugin. Apply KSP in the module that owns the Room database. If most of your code is still Java, keep Room usage in a dedicated Kotlin module so the rest of the project stays unchanged.

Add the Room 3 dependencies. Replace the old coordinates:

```kotlin
implementation("androidx.room3:room3-runtime:3.0.3")
ksp("androidx.room3:room3-compiler:3.0.3")
```

If you use Paging or LiveData, add the matching converter artifacts and register the converters on your `@Database` or `@Dao`.

![Developer workspace with multiple monitors](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## Update Imports and Packages

Change every `androidx.room` import to `androidx.room3`. The class names stay the same (`RoomDatabase`, `Dao`, `Entity`, `Query`, etc.), so a find-and-replace on the package prefix handles most of the work.

Example before:

```kotlin
import androidx.room.Database
import androidx.room.RoomDatabase
```

After:

```kotlin
import androidx.room3.Database
import androidx.room3.RoomDatabase
```

Rebuild. The compiler will flag any remaining 2.x references.

## Switch DAO Functions to Suspend

Room 3.0 disallows blocking DAO methods. Any function that performs a database operation must be a `suspend` function unless it returns a reactive type.

Before:

```kotlin
@Query("SELECT * FROM users WHERE id = :id")
fun getUser(id: Long): User
```

After:

```kotlin
@Query("SELECT * FROM users WHERE id = :id")
suspend fun getUser(id: Long): User
```

Call sites must now run inside a coroutine. ViewModels that already use `viewModelScope` need only a small adjustment. The official Coroutines on Android documentation covers the basics if you are new to the pattern.

## Migrate to SQLiteDriver

Room 3.0 requires a `SQLiteDriver`. The recommended path for most apps is the bundled driver:

```kotlin
val db = Room.databaseBuilder(
    context,
    AppDatabase::class.java,
    "app.db"
)
    .setDriver(BundledSQLiteDriver())
    .build()
```

If you previously called `SupportSQLiteDatabase` methods directly, update those call sites. Migration callbacks and `RoomDatabase.Callback` methods now receive `SQLiteConnection` instead of `SupportSQLiteDatabase`.

For projects that cannot migrate every call site at once, add the compatibility wrapper:

```kotlin
implementation("androidx.room3:room3-sqlite-wrapper:3.0.3")
```

Then use `roomDatabase.getSupportWrapper()` where you still need the old API. The wrapper is a temporary bridge, not the long-term design.

## Handle Custom Return Types

Room 3.0 introduces `@DaoReturnTypeConverter`. Existing integrations such as Paging and LiveData move to this mechanism. You must explicitly add the converter:

```kotlin
@Database(
    entities = [User::class],
    version = 1,
    exportSchema = true
)
@DaoReturnTypeConverter(PagingSourceDaoReturnTypeConverter::class)
abstract class AppDatabase : RoomDatabase()
```

Check the Room 3.0 release notes for the exact artifact and class names for each integration you use.

## Test and Roll Out

Run your existing instrumented tests. Schema export and auto-migration continue to work, but verify that any custom `Migration` implementations compile against the new connection type.

Because the package changed, you can keep Room 2.x and 3.0 side-by-side in different modules during a staged rollout. Once the 3.0 module is stable, remove the 2.x dependency.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/1OHO9DLfA74"
    title="ROOM 3.0 is Here!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips

- Start the SQLiteDriver migration on Room 2.7+ before you jump to 3.0. The call sites stay almost identical.
- Prefer `BundledSQLiteDriver` for consistent behavior across Android, JVM, and future KMP targets.
- If you already use Compose, pair the updated database with the latest Compose BOM. See our guide on [Jetpack Compose 1.12 features](/blog/jetpack-compose-1-12-mesh-gradients/).
- Watch for transitive dependencies (WorkManager, for example) that still pull Room 2.x. The new package prevents classpath conflicts.

## Conclusion

Room 3.0 is a clean break that unlocks full Kotlin Multiplatform support, including JS and WasmJS. The migration is mechanical once you accept the package change, the suspend requirement, and the SQLiteDriver shift. Most apps can complete the work in a single focused PR after the imports and DAO signatures are updated.

Keep the official migration guide and release notes open while you work. They contain the exact callback signature changes and the current artifact versions.

## Sources

- [Room 3.0 release notes](https://developer.android.com/jetpack/androidx/releases/room3)
- [Migrate from Room 2.x to Room 3.0](https://developer.android.com/training/data-storage/room/migration-2-to-3)
- [Room 3.0 – Modernizing the Room (Android Developers Blog)](https://android-developers.googleblog.com/2026/03/room-30-modernizing-room.html)
