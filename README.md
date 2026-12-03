> [!NOTE]
> **BrainLogicHub fork, used by the Zapia Flutter app.**
>
> Branch `gradle9-exec-operations` is upstream `super_native_extensions-v0.9.1` plus
> [superlistapp/super_native_extensions#585](https://github.com/superlistapp/super_native_extensions/pull/585).
> Gradle 9 removed `Project.exec()`, which the bundled cargokit Gradle plugin calls, so the Android build
> fails on Flutter 3.50+. The fix runs those commands through `ExecOperations`.
>
> The app pulls `super_native_extensions` from this branch through `dependency_overrides` (it is a transitive
> dependency of `super_clipboard`, `super_context_menu` and `super_drag_and_drop`). Delete this fork once
> upstream publishes a release with the fix.

# `super_native_extensions`

See individual packages for details:

- [super_clipboard](super_clipboard)
- [super_drag_and_drop](super_drag_and_drop)
- [super_context_menu](super_context_menu)
- [super_keyboard_layout](super_keyboard_layout)
- [super_hot_key](super_hot_key)

### Compiling locally

#### Prerequisites

`super_native_extensions` is using [melos](http://melos.invertase.dev):
```bash
flutter pub global activate melos
```

### Boostrapping

```bash
git clone https://github.com/superlistapp/super_native_extensions.git
cd super_native_extensions
melos bootstrap
```