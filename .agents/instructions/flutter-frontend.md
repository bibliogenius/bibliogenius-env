# BiblioGenius - Flutter Frontend Conventions

> **SDK**: Flutter 3.x | **State**: Provider | **Navigation**: GoRouter | **HTTP**: Dio
>
> Architecture enforcement rules are in `.agents/instructions/architecture.md`.
> This file covers Flutter-specific conventions, patterns, and best practices.

---

## Project Structure

```
lib/
|-- screens/           # Full-page widgets (one per file)
|-- widgets/           # Reusable UI components
|-- data/
|   |-- repositories/       # Abstract repository interfaces
|   +-- repositories_impl/  # Concrete implementations
|-- services/          # API, Auth, Sync, Translation
|-- providers/         # ChangeNotifier state managers
|-- models/            # Data classes
|-- themes/            # Theme registry + implementations
|-- audio/             # Audio module (optional feature)
|-- utils/             # Constants, helpers, validators
|-- config/            # Platform-specific initialization
+-- src/rust/          # FFI bindings (generated)
```

---

## State Management (Provider)

### Service Injection

```dart
// main.dart - Inject services at root
MultiProvider(
  providers: [
    Provider<ApiService>.value(value: apiService),
    ChangeNotifierProvider(create: (_) => ThemeProvider()),
    ChangeNotifierProvider(create: (_) => AudioProvider()),
  ],
  child: App(),
)
```

### Accessing Services

```dart
// PREFERRED: Use context.read for one-time access (callbacks, init)
final api = context.read<ApiService>();

// PREFERRED: Use Consumer for reactive rebuilds
Consumer<ThemeProvider>(
  builder: (context, theme, child) => Text(theme.currentTheme),
)

// AVOID: Provider.of with listen: false in build methods
// Only use in callbacks or initState
```

### Custom Providers

```dart
class BookListProvider extends ChangeNotifier {
  List<Book> _books = [];
  bool _isLoading = false;
  String? _error;

  List<Book> get books => _books;
  bool get isLoading => _isLoading;
  String? get error => _error;

  Future<void> fetchBooks() async {
    _isLoading = true;
    _error = null;
    notifyListeners();

    try {
      _books = await _apiService.getBooks();
    } catch (e) {
      _error = e.toString();
    } finally {
      _isLoading = false;
      notifyListeners();
    }
  }
}
```

---

## Widget Patterns

### Screen Structure

```dart
class BookDetailScreen extends StatefulWidget {
  final int bookId;

  const BookDetailScreen({super.key, required this.bookId});

  @override
  State<BookDetailScreen> createState() => _BookDetailScreenState();
}

class _BookDetailScreenState extends State<BookDetailScreen> {
  late final ApiService _api;
  Book? _book;
  bool _isLoading = true;

  @override
  void initState() {
    super.initState();
    _api = context.read<ApiService>();
    _loadBook();
  }

  Future<void> _loadBook() async {
    try {
      final book = await _api.getBook(widget.bookId);
      if (mounted) setState(() => _book = book);
    } finally {
      if (mounted) setState(() => _isLoading = false);
    }
  }

  @override
  Widget build(BuildContext context) {
    if (_isLoading) return const LoadingIndicator();
    if (_book == null) return const ErrorWidget();
    return _buildContent();
  }

  Widget _buildContent() {
    // Build UI with _book data
  }
}
```

### Widget Decomposition Rules

```dart
// Rule: Extract widgets when they exceed ~100 lines or are reusable

// GOOD: Extracted to separate widget
class BookCoverCard extends StatelessWidget {
  final Book book;
  const BookCoverCard({super.key, required this.book});
  // ...
}

// GOOD: Private widget for screen-specific components
class _FilterBar extends StatelessWidget {
  // Only used within this screen file
}

// AVOID: 500+ line build methods
// AVOID: Business logic in widgets
```

### DRY - Single Source of Truth

**Business logic**: Any computation, rule, or default value used in more than one place MUST be extracted into a single function/getter in the owning provider or service. Callers invoke the shared method -- they never inline the logic. This applies to: default values, name generation, validation rules, URL construction, formatting, etc.

**Styling**: When multiple widgets share the same visual style (colors, decorations, paddings), extract shared values into file-level helpers (constants, functions, or a small utility class), except colours, which go in `AppDesign` (see Theming). Do NOT copy-paste `BoxDecoration`, color definitions, or icon badge patterns across widgets.

```dart
// GOOD: shared helpers at top of file
const _cardRadius = 16.0;
BoxDecoration _cardDecoration(bool isDark) => BoxDecoration(...);
Widget _iconBadge(ColorScheme cs, IconData icon) => Container(...);

// BAD: same decoration duplicated in 3 widgets
// Widget A: decoration: BoxDecoration(color: Color(0xFFE8F6F5), ...)
// Widget B: decoration: BoxDecoration(color: Color(0xFFE8F6F5), ...)
```

### Const Constructors

```dart
// ALWAYS use const when possible
const SizedBox(height: 16),
const Icon(Icons.book),
const EdgeInsets.all(16),

// Widget declarations
class MyWidget extends StatelessWidget {
  const MyWidget({super.key});  // Always const constructor
}
```

---

## Async & Mounted Checks

```dart
// ALWAYS check mounted after async operations
Future<void> _fetchData() async {
  setState(() => _isLoading = true);

  try {
    final data = await _api.fetchData();
    if (!mounted) return;  // Widget may have been disposed
    setState(() => _data = data);
  } catch (e) {
    if (!mounted) return;
    _showError(e.toString());
  } finally {
    if (!mounted) return;
    setState(() => _isLoading = false);
  }
}
```

### Cancel an FFI Stream the Screen No Longer Needs

An FFI function that streams its progress (`Stream<Event>`, see "FFI Streams" in `rust-backend.md`) keeps the Rust side working for as long as the stream is listened to. When the screen that waits for it goes away, cancel the subscription: the Rust side sees it at its next `add` and can stop. An `await for` loop cannot be cancelled from `dispose()`; keep the `StreamSubscription` instead. The outcome comes as the last event, not as a stream error.

```dart
_subscription = FfiService().longJob().listen((event) {
  if (event.step != null) return _showStep(event.step!);
  _finish(event.result, event.error); // the last event
});

@override
void dispose() {
  _subscription?.cancel(); // the engine stops at its next step
  super.dispose();
}
```

Origin: the publisher cover lookup's progress (bibliogenius-app PR #25, 2026-11-17).

---

## Controller Management

```dart
class _MyScreenState extends State<MyScreen> {
  final _searchController = TextEditingController();
  final _scrollController = ScrollController();
  Timer? _debounce;

  @override
  void dispose() {
    _searchController.dispose();
    _scrollController.dispose();
    _debounce?.cancel();
    super.dispose();
  }
}
```

---

## Debouncing

```dart
// Use for search inputs to avoid excessive API calls
void _onSearchChanged(String query) {
  _debounce?.cancel();
  _debounce = Timer(const Duration(milliseconds: 300), () {
    _performSearch(query);
  });
}
```

---

## Autocomplete Fields: Enter and the Arrow Keys

Wiring `Autocomplete`'s `onFieldSubmitted` makes Enter take the highlighted
option, which is the first one until the user moves: a name typed freely gets
replaced by a longer suggestion ("Seuil" becoming "Seuil Jeunesse"). Leaving it
unwired keeps the typed name, but then the arrow keys highlight options that
Enter cannot take on desktop. The highlighted index survives typing, so the
widget cannot tell whether the user picked it: track it in the field. A `Focus`
between the text field and the autocomplete's shortcuts sees the keys first;
note them without consuming them, and clear the flag when the text changes.

```dart
KeyEventResult _onKeyEvent(FocusNode node, KeyEvent event) {
  final keyboard = HardwareKeyboard.instance;
  // Shift or Alt + arrow acts on the text, not on the options.
  if (event is! KeyUpEvent &&
      _navigationKeys.contains(event.logicalKey) && // arrows, page up/down
      !keyboard.isShiftPressed &&
      !keyboard.isAltPressed) {
    _navigated = true;
  }
  return KeyEventResult.ignored; // the autocomplete still handles the key
}

// In fieldViewBuilder:
Focus(
  canRequestFocus: false,
  skipTraversal: true,
  onKeyEvent: _onKeyEvent,
  child: TextFormField(
    // ...
    onFieldSubmitted: (_) {
      if (!_navigated) return; // Enter keeps the name typed
      _navigated = false;
      onFieldSubmitted();
    },
  ),
)
```

In widget tests, `tester.sendKeyEvent(LogicalKeyboardKey.arrowDown)` drives the
highlight and `tester.testTextInput.receiveAction(TextInputAction.done)` stands
for Enter. Reference: `lib/widgets/publisher_field.dart`.

Found on the publisher field (bibliogenius-app#34, follow-up #36).

---

## Navigation (GoRouter)

### Route Definition

```dart
GoRouter(
  routes: [
    GoRoute(
      path: '/books',
      builder: (context, state) => const BookListScreen(),
      routes: [
        GoRoute(
          path: ':id',
          builder: (context, state) {
            final id = int.parse(state.pathParameters['id']!);
            return BookDetailScreen(bookId: id);
          },
        ),
      ],
    ),
  ],
)
```

### Navigation

```dart
// Named navigation
context.go('/books/123');

// With query parameters
context.go('/books?tag=fiction&sort=title');

// Passing complex objects via extra (avoid when possible)
context.go('/books/edit', extra: book);
```

---

## Theming

### Design Tokens (AppDesign)

```dart
// Use centralized design tokens
class AppDesign {
  static const spacing = 16.0;
  static const borderRadius = BorderRadius.all(Radius.circular(12));

  static BoxDecoration cardDecoration(BuildContext context) {
    return BoxDecoration(
      color: Theme.of(context).cardColor,
      borderRadius: borderRadius,
      boxShadow: [/* ... */],
    );
  }
}

// Usage
Container(
  padding: const EdgeInsets.all(AppDesign.spacing),
  decoration: AppDesign.cardDecoration(context),
)
```

### Theme-Aware Colors

```dart
// GOOD: Use theme colors
final color = Theme.of(context).colorScheme.primary;

// GOOD: Use design system
final gradient = AppDesign.pageGradientForTheme(themeStyle);

// AVOID: Hardcoded colors
final color = Color(0xFF123456);  // Bad
```

**Colours live in one place.** Before writing a colour, check `Theme.of(context)` and `lib/theme/app_design.dart`. A colour, palette or gradient the theme does not provide goes in `AppDesign`, never in the widget or screen that first needs it, even when only one widget uses it today. Check it in every theme (default, dark, minimal), with a contrast test when text sits on it (4.5:1, 3:1 for icons). Plain white or black text on a ground that `AppDesign` guarantees is fine.

**Compare colours on their value, not with `==`.** `Color ==` also checks the runtime type, so `Colors.orange` (a `MaterialColor`) never equals a plain `Color` of the same value, in either order. A map keyed on colours, a `switch`, or a test's `expect` then misses silently. Key and compare on `toARGB32()`; in tests, use `isSameColorAs`. Found while writing the shared status-pill colours (bibliogenius-app#38), whose cache is keyed that way.

---

## Image Caching

```dart
// Use CachedNetworkImage for all remote images
CachedNetworkImage(
  imageUrl: book.coverUrl ?? '',
  placeholder: (context, url) => const BookPlaceholder(),
  errorWidget: (context, url, error) => const BookPlaceholder(),
  fit: BoxFit.cover,
)
```

---

## Internationalization (MANDATORY)

> **CRITICAL RULE**: When adding ANY user-facing text, you MUST:
>
> 1. Add the translation key to `assets/i18n/en.po` and `assets/i18n/fr.po`
> 2. Use `TranslationService.translate()` in the widget

### Adding New Text (Required Steps)

```po
# Step 1: Add to assets/i18n/en.po
#. My New Feature
msgid "new_feature_title"
msgstr "My New Feature"

# Step 2: Add to assets/i18n/fr.po
#. My New Feature
msgid "new_feature_title"
msgstr "Ma nouvelle fonctionnalite"
```

```dart
// Step 3: Use in widget
Text(TranslationService.translate(context, 'new_feature_title'))
```

### Key Naming Convention

```
// Use snake_case with semantic prefixes
screen_name_element      // e.g., book_list_empty_state
action_verb              // e.g., save_changes, delete_book
error_context            // e.g., error_network, error_save_failed
label_field              // e.g., label_title, label_author
button_action            // e.g., button_confirm, button_cancel
dialog_purpose           // e.g., dialog_delete_confirm
```

### Validation

```bash
# Check translation completeness
dart tools/validate_po.dart

# Detailed missing keys
dart tools/validate_po.dart --verbose
```

### Weblate

Translations also arrive from Hosted Weblate through the `weblate` branch, merged before each release (RELEASING.md, section 0). Never edit `.po` files on that branch.
Placeholders: use only `{snake_case}`, `%s` / `%d` or `%1`..`%9`. Weblate's placeholder check knows these three forms; a new form needs the component's check flag updated, or broken translations go unnoticed.
An entry flagged `#, fuzzy` is ignored by the app (English fallback).

### NEVER Do This

```dart
// BAD: Hardcoded string
Text('My Feature')

// BAD: Missing French translation - always add both en.po and fr.po entries

// BAD: Using translate without adding to .po files first
TranslationService.translate(context, 'undefined_key')  // Will return key as-is!
```

### The English Fallback Is Built In - Do Not Add `??`

A key missing from the user's catalogue **does** fall back to English. That
fallback lives inside `TranslationService.translate`
(`lib/services/translation_service.dart`), which walks six levels in order:

1. dynamic translations for the full tag (e.g. `pt-BR`)
2. PO translations for the full tag
3. dynamic translations for the base language (e.g. `pt`)
4. PO translations for the base language
5. **dynamic translations for English**
6. **PO translations for English**, then the key itself as a last resort

So `translate` returns a non-nullable `String` and never returns null. A
`?? 'Default English'` at the call site is dead code (the analyzer reports
`dead_null_aware_expression`), and it is misleading: it reads as a safety net
while the only real safety net is having the key in `en.po`.

```dart
// BAD: the right operand can never run, and the English string it hides
// is not what protects the call site
Text(TranslationService.translate(context, 'key') ?? 'Default English')

// GOOD: add the key to en.po and fr.po, then just call translate
Text(TranslationService.translate(context, 'key'))
```

Many screens still carry the old form. Do not sweep them: drop the `??` when
you are already editing that code for another reason.

---

## Accessibility (MANDATORY)

> **Target**: RGAA 4.1 level AA (WCAG 2.1 AA)
> **Roadmap**: `bibliogenius-docs/docs/research/accessibility-interoperability-roadmap.md`
> **Enforcement rules**: `.agents/instructions/architecture.md` (Rules A1-A4)

### Screen Reader Support (VoiceOver / TalkBack)

Every new or modified widget that conveys information visually MUST also convey it to screen readers.

```dart
// REQUIRED: Book covers MUST have a semantic label
Semantics(
  image: true,
  label: '${book.title}, ${book.author}',
  child: CachedNetworkImage(/* ... */),
)

// REQUIRED: IconButton MUST have a translated tooltip
IconButton(
  icon: const Icon(Icons.delete),
  tooltip: TranslationService.translate(context, 'tooltip_delete'),
  onPressed: _onDelete,
)

// REQUIRED: Tappable cards MUST announce their content
Semantics(
  button: true,
  label: '${shelf.name}, ${shelf.bookCount} livres',
  child: InkWell(
    onTap: () => _openShelf(shelf),
    child: _ShelfCard(shelf: shelf),
  ),
)

// REQUIRED: Section headers MUST be marked
Semantics(
  header: true,
  child: Text('A lire', style: Theme.of(context).textTheme.titleLarge),
)

// REQUIRED: Decorative images MUST be excluded
Image.asset('assets/bg_pattern.png', excludeFromSemantics: true)
```

### In-Page Shortcuts (Skip Links)

A button that scrolls to a section must also move the focus there, or the next
key press or swipe starts again from the top. Wrap the section in
`Focus(focusNode: node, includeSemantics: false)` (with the default `true`, the
whole section becomes one focusable node for screen readers), then after
`await Scrollable.ensureVisible(...)`, focus
`node.traversalDescendants.firstOrNull` and announce the section with
`SemanticsService.sendAnnouncement`: screen readers do not always follow the
input focus. Reference: the audio shortcut in `book_details_screen.dart`.

### What MUST Be Annotated (Checklist for New Screens)

```
- [ ] Every Image/CachedNetworkImage has semanticLabel or is excluded
- [ ] Every IconButton has a translated tooltip
- [ ] Every tappable card/tile is wrapped in Semantics(button: true, label: ...)
- [ ] Section titles use Semantics(header: true)
- [ ] Star ratings / progress bars have Semantics(label: 'Note : 3 sur 5')
- [ ] Empty states are already readable (Text widget - usually OK)
- [ ] Form fields have labelText or hintText in InputDecoration (usually OK)
```

### Color Contrast

```dart
// NEVER introduce a color pair without checking contrast ratio
// Minimum ratios (WCAG AA):
//   Normal text (< 18px):  4.5:1
//   Large text (>= 18px or 14px bold):  3:1
//   Icons / UI components:  3:1

// BAD: Light color on white
Text('Label', style: TextStyle(color: Color(0xFF6BB0A9)))  // ~2.5:1 on white

// GOOD: Checked color on white
Text('Label', style: TextStyle(color: Color(0xFF3D8B83)))  // >= 4.5:1 on white

// ALWAYS use Theme colors, which have been vetted:
Text('Label', style: Theme.of(context).textTheme.bodyMedium)
```

### Text Scaling

```dart
// The in-app text scaler MUST compose with the OS setting, not replace it.
// This is handled in main.dart - do NOT override MediaQuery.textScaler elsewhere.

// NEVER set a fixed fontSize that ignores scaling:
// BAD:
Text('Title', style: TextStyle(fontSize: 14))  // Won't scale with OS setting

// GOOD: Use theme text styles which respect the scaler
Text('Title', style: Theme.of(context).textTheme.bodyMedium)

// If you must use a custom fontSize, it will still scale via MediaQuery.
// Just don't wrap it in a local MediaQuery that overrides the scaler.
```

### NEVER Do This

```dart
// BAD: IconButton without tooltip
IconButton(icon: Icon(Icons.edit), onPressed: _onEdit)

// BAD: Image without semantic label
CachedNetworkImage(imageUrl: url)  // Screen reader says nothing

// BAD: Hardcoded English/French tooltip
IconButton(tooltip: 'Delete', ...)          // Not translated
IconButton(tooltip: 'Supprimer', ...)       // Not translated

// BAD: Color contrast not checked
Container(color: Color(0xFFB0D0CC), child: Text('light on light'))
```

---

## Error Handling

```dart
// Consistent error display
void _showError(String message) {
  if (!mounted) return;
  ScaffoldMessenger.of(context).showSnackBar(
    SnackBar(
      content: Text(message),
      backgroundColor: Theme.of(context).colorScheme.error,
    ),
  );
}

// Try-catch pattern for async operations
try {
  await _api.saveBook(book);
  if (mounted) context.pop();
} catch (e) {
  _showError(TranslationService.translate(context, 'save_error') ?? 'Error');
}
```

---

## Code Style

### Single Responsibility & File Size

- **Files over 500 lines**: Extract reusable logic into dedicated files in `lib/utils/` or `lib/services/`.
- **Screens should stay focused on UI**: Network utilities, parsing, data transformation belong in `lib/utils/` or `lib/services/`, not in screen files.
- **`api_service.dart` (3700+ lines) is legacy debt**: When adding new functionality, prefer creating focused utility files rather than growing it further.

### Dart Naming

- Classes: `PascalCase` (e.g., `BookListScreen`, `ApiService`)
- Methods/variables: `camelCase` (e.g., `fetchBooks`, `isLoading`)
- Private members: Leading `_` (e.g., `_books`, `_isLoading`)
- Constants: `camelCase` (e.g., `defaultPadding`)
- Files: `snake_case` (e.g., `book_list_screen.dart`)

### Dart Imports

```dart
// Order: dart, flutter, packages, local
import 'dart:async';

import 'package:flutter/material.dart';

import 'package:provider/provider.dart';
import 'package:go_router/go_router.dart';

import '../services/api_service.dart';
import '../models/book.dart';
```

---

## Post-Development Checks

**MANDATORY**: After completing any Flutter development work:

```bash
flutter analyze lib/
```

Must pass before considering work complete.

**After model field / repository signature / FFI surface changes, also run the
tests** — `flutter analyze lib/` scans only `lib/` and will NOT report broken
test code:

```bash
flutter analyze       # whole project, includes test/ (the full flutter test is exceptional, see AGENTS.md)
```

### Widget Tests on Long Forms: Build Every Field

The book forms (`AddBookScreen`, `EditBookScreen`) and the batch-scan review
sheet build their fields lazily: under the default 800x600 test surface, the
fields below the fold do not exist in the tree. A finder on one of them fails
with `StateError: No element`, or a `find.byType(TextField)` list silently
comes back short. Enlarge the surface before pumping, rather than scrolling to
each field:

```dart
tester.view.physicalSize = const Size(1200, 6000);
tester.view.devicePixelRatio = 1.0;
addTearDown(tester.view.reset);
```

Found while testing the summary field and the review sheet's year field
(bibliogenius-app#33).

### Widget Tests on `BookListScreen`: the Providers It Reads

`BookListScreen` reads a dozen services on its first frames, several from
post-frame callbacks, so a missing one surfaces as a `ProviderNotFoundException`
in a scheduler callback rather than at `pumpWidget`. To pump it on its own,
provide at least: `ThemeProvider`, `BookRefreshNotifier`, `BookRepository`,
`TagRepository`, `CollectionRepository`, `ApiService`, `SyncService`,
`FavoritesProvider`, `RecommendationProvider`, `SortPreferenceProvider` and
`OwnershipPreferenceProvider`, under a `GoRouter` (the list navigates with
`context.go`).

Two of them need a stand-in beyond the shared mocks:

- `MockApiService` extends `ApiService` but does not override
  `getLibraryConfig`, so the real call goes out and gets a 400 in tests; the
  list then drops the books it just loaded, and the test shows an empty list
  with only `Error loading books` in the log. Override it to answer 200 with
  `{}`. The same holds for any `ApiService` method the mock leaves alone: it
  makes the real call.
- `SyncService.syncAllPeers` runs on load: subclass it with a no-op.

`test/screens/to_shelve_selection_test.dart` is a working minimal harness.
Found while testing that the "to shelve" list stays in selection mode after
filing a batch.

### Widget Tests on `BookListScreen`: Which Harness

Two test files mount `BookListScreen`; start from one of them rather than
writing a third harness:

- `test/architecture/tap_target_semantics_guard_test.dart` mounts it on its
  real routes (the Books tab, the page of a shelf, under a search of the
  header). A test that depends on the route, or on going from one route to
  another (a search carried from Books to a shelf, a shelf changed under the
  page), goes there, next to the group it concerns.
- `test/screens/to_shelve_selection_test.dart` pumps the screen alone, under a
  small `GoRouter` of its own, with the providers listed above. A test of the
  screen's own behaviour (selection, a menu, a filter on a given set of books)
  starts from a copy of it.

Two things to know before writing one:

- The tests reach the filters by the visible text of their pills. A change to
  a pill's label breaks tests that seem unrelated: the reset pill tests open
  the status menu by tapping its label, which now ends with the count
  (`All (2)`). Match the label with a pattern rather than an exact string
  when it carries a number.
- A `PopupMenuItem` merges the semantics of its row and joins the texts with a
  newline. A line showing "Reading" and a count spoken as "1 book" is
  announced, and found, as `'Reading\n1 book'`:

```dart
expect(find.bySemanticsLabel('Reading\n1 book'), findsOneWidget);
```

Found while moving the book count into the status pill
(bibliogenius-app#35).

### Deep Links on an iOS Device: Send Them With `devicectl`

To check that `bibliogenius://` links reach the app, cold and while it runs,
send them from the Mac rather than tapping one on the phone: a development
build shares the scheme with the App Store app, and iOS may open either. A
minimal invite (`{"version":3,"name":"X"}`, base64url) opens the invite screen,
which proves the link arrived; do not accept it.

```bash
xcrun devicectl device process launch --device <udid> \
  --terminate-existing \
  --payload-url 'bibliogenius://invite?d=eyJ2ZXJzaW9uIjozLCJuYW1lIjoiWCJ9' \
  <bundle-id>   # drop --terminate-existing to test the running app
```

`--console` does not show the app's `debugPrint` output (it goes to the
system log), so watch the screen, not the terminal.

Found while checking that links still arrive after the UIScene migration
(bibliogenius-app#44).

---

## Known Technical Debt

> These patterns exist but should be refactored:

1. **Large screen files**: BookListScreen has 2,500+ lines (should be decomposed)
2. **Inconsistent state access**: Mix of `Provider.of` and `Consumer`
3. **Missing debounce**: Search/filter operations lack debouncing in some screens
4. **Edit deep linking broken**: EditBookScreen throws if navigated directly
5. **Unbounded audio cache**: `AudioProvider._audioCache` can grow indefinitely
6. **Stale i18n template**: all 8 UI-exposed languages (EN/FR/ES/DE/IT/PT-BR/TR/BG) are at 100% key parity with `fr.po` (2026-07-02), but `messages.pot` lags ~500 keys behind the catalogues and `dart tools/validate_po.dart` only checks EN/FR/ES/DE/IT against it — regenerate the template and widen the checked-language list to make the validator authoritative again
7. **ApiService bloat**: 3,700+ lines with mixed concerns (FFI routing, retry, health check)
8. **HTTP local legacy**: Collections and gamification use `_getLocalDio()` detour instead of FFI direct. New features MUST use `FfiService` -> `frb.*` (see architecture.md Rule F3)

---

## Performance Checklist

- [ ] Use `const` constructors wherever possible
- [ ] Check `mounted` after all async operations
- [ ] Dispose all controllers in `dispose()`
- [ ] Use `Consumer` instead of `Provider.of` for rebuilds
- [ ] Debounce search/filter inputs (300ms)
- [ ] Use `CachedNetworkImage` for remote images
- [ ] Avoid business logic in `build()` methods
- [ ] **Provider in list items**: Never use `context.watch` or `Consumer` on a broad ChangeNotifier inside a list item widget — this causes O(N×M) rebuilds (N items × M notifications). Use `Selector<Provider, T>` with a cheap comparable `T` (bool, String, int) so only the affected items rebuild, and only when their specific value changes.

## Accessibility Checklist

- [ ] Every `IconButton` has a translated `tooltip`
- [ ] Every `Image` / `CachedNetworkImage` has `semanticLabel` or `excludeFromSemantics: true`
- [ ] Tappable cards wrapped in `Semantics(button: true, label: ...)`
- [ ] Section headers wrapped in `Semantics(header: true)`
- [ ] No new hardcoded colors without contrast ratio check (>= 4.5:1 normal text)
- [ ] Star ratings / sliders / progress have `Semantics(label: ...)` with current value
- [ ] No `MediaQuery` override that replaces the system text scaler
