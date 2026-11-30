---
title: "How to Migrate to TextFieldState in Jetpack Compose 1.13"
description: "Migrate value-based TextField to TextFieldState in Jetpack Compose 1.13. Covers InputTransformation, OutputTransformation, and ViewModel patterns with code."
pubDate: 2026-11-30T16:00:00
heroImage: "https://images.unsplash.com/photo-1780253256194-34e5867ccb8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to"]
noindex: false
---

Jetpack Compose 1.13, shipped in BOM 2026.11.01 on 18 November 2026, deprecates the value-based BasicTextField overloads that take a value and onValueChange pair. VisualTransformation is also deprecated. The replacement is TextFieldState, which holds the text, selection, and editing buffer in one object.

Material 3 1.5.0 still ships the older value-based TextField and OutlinedTextField overloads, but the recommendation is to move to the state-based versions now. This guide walks through the exact changes shown in the official Android Developers migration page, with working examples you can drop into an existing project. For a broader look at the 1.13 release, see our [how to update to Jetpack Compose 1.13](/blog/how-to-update-jetpack-compose-1-13-new-features/) post.

## Why the change matters

Value-based fields required the caller to keep a String (or TextFieldValue) and push every keystroke back through onValueChange. That created race conditions with the input method editor and made formatting work (credit-card dashes, leading-zero filters, markdown emphasis) painful because you also had to supply an OffsetMapping. TextFieldState removes that loop. InputTransformation filters or rewrites the buffer immediately after each keystroke. OutputTransformation only changes what is displayed; the underlying text stays clean. Cursor mapping is handled for you.

Projects that already use the Compose BOM can switch by raising the BOM version to 2026.11.01. The upgrade requires Kotlin 2.2 or newer and compileSdk 37.1. Once those are in place, start with any field that currently uses VisualTransformation; those see the biggest code reduction.

![Developer typing code on a laptop](https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=800&q=80)

## Basic migration

A simple single-line field moves from three pieces of state machinery to one call.

**Value-based (old)**

```kotlin
@Composable
fun OldSimpleTextField() {
    var state by rememberSaveable { mutableStateOf("") }
    TextField(
        value = state,
        onValueChange = { state = it },
        singleLine = true,
    )
}
```

**State-based (new)**

```kotlin
@Composable
fun NewSimpleTextField() {
    TextField(
        state = rememberTextFieldState(),
        lineLimits = TextFieldLineLimits.SingleLine
    )
}
```

Replace the mutableStateOf, value, and onValueChange with rememberTextFieldState(). Replace singleLine = true with lineLimits = TextFieldLineLimits.SingleLine. For multi-line fields, use TextFieldLineLimits.MultiLine(maxHeightInLines = 10) instead of maxLines.

## Filtering and formatting

Filtering that used to live inside onValueChange now lives in an InputTransformation. The transformation receives a TextFieldBuffer and can delete or rewrite characters before they are committed.

**Value-based (strip leading zeros)**

```kotlin
@Composable
fun OldNoLeadingZeroes() {
    var input by rememberSaveable { mutableStateOf("") }
    TextField(
        value = input,
        onValueChange = { newText ->
            input = newText.trimStart { it == '0' }
        }
    )
}
```

**State-based**

```kotlin
@Composable
fun NewNoLeadingZeros() {
    TextField(
        state = rememberTextFieldState(),
        inputTransformation = InputTransformation {
            while (length > 0 && charAt(0) == '0') delete(0, 1)
        }
    )
}
```

InputTransformation runs immediately after user input is detected. Changes made through the TextFieldBuffer are applied before the keyboard sees the result, so there is no extra synchronization step.

Formatting that used VisualTransformation moves to OutputTransformation. A credit-card field that inserts dashes every four digits becomes:

```kotlin
@Composable
fun NewTextFieldCreditCardFormatter() {
    val state = rememberTextFieldState()
    TextField(
        state = state,
        inputTransformation = InputTransformation.maxLength(16),
        outputTransformation = OutputTransformation {
            if (length > 4) insert(4, "-")
            if (length > 9) insert(9, "-")
            if (length > 14) insert(14, "-")
        },
    )
}
```

OutputTransformation only changes the displayed text. The underlying state.text remains the raw digits. Offset mapping is automatic; you no longer write an OffsetMapping implementation. Read the clean value with state.text when you submit the form.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/1DvjkRYGs2g"
    title="Building reliable text editing experiences in Compose"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Updating the state from code

When you need to set the text from a network call or a button, use the methods on TextFieldState instead of assigning a new String.

**Simple assignment**

```kotlin
@Composable
fun NewTextFieldStateUpdate(userRepository: UserRepository) {
    val usernameState = rememberTextFieldState()
    LaunchedEffect(Unit) {
        usernameState.setTextAndPlaceCursorAtEnd(userRepository.fetchUsername())
    }
    TextField(state = usernameState)
}
```

For more complex edits (for example, wrapping a selection in markdown markers) use the edit block:

```kotlin
val markdownState = rememberTextFieldState()
markdownState.edit {
    insert(originalSelection.max, "**")
    insert(originalSelection.min, "**")
    selection = TextRange(originalSelection.min + 2, originalSelection.max + 2)
}
```

The edit lambda receives a TextFieldBuffer. You insert or delete relative to the original selection; the buffer tracks the changes and updates the selection for you.

![Coding workspace with laptop and phone](https://images.unsplash.com/photo-1778146448308-149ff6244135?auto=format&fit=crop&w=800&q=80)

## ViewModel patterns

Many apps keep form fields inside a single UiState data class exposed as a StateFlow. That pattern fits value-based fields but conflicts with TextFieldState, which is a mutable snapshot-state object. The official guidance is to keep the TextFieldState instances themselves in the ViewModel when the field is long-lived.

**Recommended simple approach**

```kotlin
class LoginViewModel : ViewModel() {
    val usernameState = TextFieldState()
    val passwordState = TextFieldState()
}

@Composable
fun LoginScreen(viewModel: LoginViewModel) {
    Column {
        TextField(state = viewModel.usernameState)
        SecureTextField(state = viewModel.passwordState)
    }
}
```

If you must keep the existing StateFlow shape, create the TextFieldState in the composable, seed it from the initial UiState value, and push changes back with snapshotFlow:

```kotlin
val initialUiState = remember { viewModel.uiState.value }
val usernameState = rememberTextFieldState(initialUiState.username)
LaunchedEffect(usernameState) {
    snapshotFlow { usernameState.text.toString() }.collectLatest {
        viewModel.updateUsername(it)
    }
}
TextField(state = usernameState)
```

The snapshotFlow approach works, but the direct TextFieldState reference is simpler and avoids an extra collection cycle.

## Tips for a smooth migration

Start with fields that already use VisualTransformation. The reduction in code is immediate and the risk is low. Use InputTransformation.maxLength or the trim/reject variants instead of manual length checks inside onValueChange. For password fields, prefer SecureTextField over a custom visual transformation. Test the migration on both soft keyboards and hardware keyboards; the buffer-driven design removes most of the old IME race conditions, but edge cases around composition (especially CJK input) still deserve a quick check. If your forms also need adaptive layouts on foldables, the [MediaQuery adaptive layouts guide](/blog/adaptive-layouts-mediaquery-jetpack-compose-guide/) covers the complementary Compose 1.13 layout changes.

## Conclusion

Moving to TextFieldState removes the value/onValueChange loop, replaces VisualTransformation with a simpler OutputTransformation, and gives you a single object that owns the text, selection, and edit buffer. The official migration examples cover the common cases—basic fields, filtering, credit-card formatting, programmatic updates, and ViewModel integration. Apply them field by field, raise the Compose BOM to 2026.11.01, and the deprecation warnings disappear.

## Sources

- [Migrate to state-based text fields](https://developer.android.com/develop/ui/compose/text/migrate-state-based) — Android Developers
- [What's new in the Jetpack Compose November '26 release](https://developer.android.com/blog/posts/jetpack-compose-november-2026-release) — Android Developers Blog, 18 November 2026
- Building reliable text editing experiences in Compose — Android Developers YouTube
