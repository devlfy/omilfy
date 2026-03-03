# Implementation Plan: Flutter Feature Parity for Tasks

## Features to Implement

### 1. Drag-and-Drop Reordering
**Goal:** Allow users to reorder tasks within categories by dragging

**Implementation:**
- Add `@State` for tracking drag state in TaskRow
- Use SwiftUI's `.draggable()` and `.dropDestination()` modifiers (macOS 13+)
- Store custom order per category in UserDefaults (like Flutter's SharedPreferences)
- Add `categoryOrder: [TaskCategory: [String]]` to TasksViewModel
- Visual feedback: opacity reduction on dragged item, highlight on drop target

**Files to modify:**
- `TasksPage.swift` - Add drag/drop to TaskRow and TaskCategorySection
- `TasksViewModel` - Add order persistence and reorder methods

### 2. ~~Swipe-to-Delete~~ (SKIPPED - not suitable for macOS)
**Reason:** Swipe gestures are designed for touchscreens. On macOS, hover-to-reveal delete button already exists and works better with mouse/trackpad.

### 3. Task Indentation (Sub-tasks)
**Goal:** Visual hierarchy with 0-3 indent levels

**Implementation:**
- Add `@State var indentLevels: [String: Int]` to TasksViewModel (task ID -> indent level)
- Visual: 28pt indent per level + vertical line indicator
- Horizontal swipe on indented items to change indent level
- Store in UserDefaults for persistence

**Files to modify:**
- `TasksPage.swift` - Add indent visual and gesture handling
- `TasksViewModel` - Add indent state management

## Implementation Order

1. **Phase 1: Drag-and-Drop** (highest impact)
2. **Phase 2: Swipe-to-Delete**
3. **Phase 3: Task Indentation**

## Technical Notes

- No backend changes needed - all state stored locally like Flutter
- Must handle conflict with multi-select mode (disable drag in multi-select)
- Disable drag-drop when not sorting by Due Date (only makes sense for categorized view)
- Use spring animations for smooth UX

---

# Implementation Plan: Light Mode / System Appearance Support

> **Session saved 2026-03-03** — ready to resume implementation.

## Current State

The app enforces dark mode at **four levels** — all must be addressed:

| Level | Location | Change needed |
|---|---|---|
| `.preferredColorScheme(.dark)` | `DesktopHomeView.swift`, `RewindOnlyView.swift` | Remove or bind to user preference |
| `.environment(\.colorScheme, .dark)` | `FloatingControlBarWindow.swift` | Remove or bind |
| `NSAppearance(named: .vibrantDark)` | `FloatingControlBarWindow.swift` | Switch to `.aqua` / system or bind |
| Hardcoded dark hex colors | `OmiColors.swift` (~40 colors, used in ~70 files) | Add light-mode counterparts |

## Proposed Approach: System/Light/Dark toggle in Settings

Three appearance options stored in `UserDefaults`:
- **System** (default) — follows macOS setting
- **Light** — always light
- **Dark** — always dark (current behaviour)

## Implementation Steps

### Step 1 — Add appearance preference to AppState
- Add `enum AppearanceMode: String { case system, light, dark }`
- Add `@AppStorage("appearanceMode") var appearanceMode: AppearanceMode` to `AppState`
- Computed property: `var preferredColorScheme: ColorScheme? { … }` (`nil` = system)

**File:** `Sources/AppState.swift`

### Step 2 — Define light-mode colors in OmiColors

For each dark-only color, add a light counterpart. Proposed light palette:

```
backgroundPrimary   #0F0F0F  →  #FFFFFF
backgroundSecondary #1A1A1A  →  #F5F5F5
backgroundTertiary  #252525  →  #EBEBEB
backgroundQuaternary#2A2A2A  →  #E0E0E0
border              #333333  →  #D1D1D1
textPrimary         #FFFFFF  →  #111111
textSecondary       #E5E5E5  →  #333333
textTertiary        #B0B0B0  →  #666666
textQuaternary      #888888  →  #999999
```
Purple accents and status colors stay the same in both modes.
Speaker bubble colors need light-mode variants (currently very dark).

**Implementation pattern** (SwiftUI environment-based):
```swift
// In OmiColors.swift — replace static Color with a helper:
static func background(_ level: BGLevel, _ scheme: ColorScheme) -> Color { … }

// Or use Color(light:dark:) with a custom extension:
static let backgroundPrimary = Color(light: Color(hex: 0xFFFFFF), dark: Color(hex: 0x0F0F0F))
```

**File:** `Sources/Theme/OmiColors.swift`

### Step 3 — Remove forced dark overrides in root views

```swift
// DesktopHomeView.swift — replace:
.preferredColorScheme(.dark)
// with:
.preferredColorScheme(appState.preferredColorScheme)

// RewindOnlyView.swift — same change

// FloatingControlBarWindow.swift — replace:
.preferredColorScheme(.dark)
.environment(\.colorScheme, .dark)
hostingView?.appearance = NSAppearance(named: .vibrantDark)
// with system-aware equivalents
```

**Files:** `Sources/MainWindow/DesktopHomeView.swift`, `Sources/MainWindow/RewindOnlyView.swift`, `Sources/FloatingControlBar/FloatingControlBarWindow.swift`

### Step 4 — Add toggle in Settings page

Add an "Appearance" section to `SettingsPage.swift` with a `Picker` for System / Light / Dark.

**File:** `Sources/MainWindow/Pages/SettingsPage.swift`

### Step 5 — Propagate colorScheme to OmiColors usages

The ~70 files that call `OmiColors.*` directly will need `@Environment(\.colorScheme)` injected if using the environment-based approach. The `Color(light:dark:)` extension approach avoids this — SwiftUI resolves it automatically at render time.

**Recommendation:** Use `Color(light:dark:)` extension — less invasive, no changes needed in the 70 call-site files.

## Files to Modify (summary)

1. `Sources/AppState.swift` — add `AppearanceMode` + `@AppStorage`
2. `Sources/Theme/OmiColors.swift` — add light variants for ~40 colors
3. `Sources/MainWindow/DesktopHomeView.swift` — remove `.preferredColorScheme(.dark)`
4. `Sources/MainWindow/RewindOnlyView.swift` — remove `.preferredColorScheme(.dark)`
5. `Sources/FloatingControlBar/FloatingControlBarWindow.swift` — remove dark overrides
6. `Sources/MainWindow/Pages/SettingsPage.swift` — add Appearance picker

No backend changes needed. No other files require modification if using `Color(light:dark:)`.

## Open Questions (decide when resuming)
- [ ] Should "System" be the new default, or keep "Dark" as default?
- [ ] Should the floating control bar window also adapt? (currently uses `NSAppearance`)
- [ ] Light-mode speaker bubble colors — use pastel versions of existing dark colors?
