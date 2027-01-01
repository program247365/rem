# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

`rem` is a fast TUI (Terminal User Interface) for Apple Reminders built with a modern **Swift wrapper + Rust core** architecture. It uses native EventKit integration for blazing-fast performance and UniFFI for type-safe cross-language communication.

## Architecture

The project uses a layered approach separating system integration (Swift) from UI logic (Rust):

### Swift Layer (System Integration)
- **RemTUIKit**: Swift package providing native macOS integration via EventKit
- **RemTUI**: Swift executable serving as the application entry point
- **PermissionManager**: Native macOS permission dialogs
- **RemindersService**: Fast, concurrent access to Reminders data

### Rust Layer (TUI Core)
- **rust-core**: Rust library containing the TUI implementation using Ratatui
- **TUI Components**: List view, reminders view, create form
- **Event System**: Keyboard navigation (vim-style: j/k, dd for delete, c for create)
- **Action Generation**: Converts user input to `TuiAction` enum for Swift processing

### UniFFI Bridge
- **Type-safe Communication**: Automatic binding generation between Rust and Swift
- **rem_core.udl**: Interface definition language defining all cross-language types
- **Generated Bindings**: `RemCore.swift`, `RemCoreFFI.h` (auto-generated, do not edit)
- **Checksum Validation**: Ensures library/binding compatibility via `fix-checksums.sh`

## Development Commands

### Essential Commands

```bash
# First-time setup
make setup              # Install dependencies and tools

# Standard build and run
make build              # Full build (Rust + UniFFI + Swift)
make run                # Build and run application

# IMPORTANT: Use this to avoid UniFFI checksum issues
make run-direct         # Build Swift only, preserves UniFFI checksums
make dev-swift          # Watch Swift files only (recommended for Swift-only changes)

# Development with auto-rebuild
make dev                # Watch all files, auto-rebuild on changes
```

### Building Components

```bash
make build-rust         # Build Rust core library only
make build-uniffi       # Build Rust + generate UniFFI bindings + fix checksums
make build-swift        # Build Swift package and executable only
make build-debug        # Build everything in debug mode

# After modifying rust-core/src/rem_core.udl or lib.rs:
make build-uniffi       # Regenerates Swift bindings
```

### Testing

```bash
make test               # Run all tests (Rust + Swift)
make test-rust          # Run Rust tests only
make test-swift         # Run Swift tests only

# Single Rust test
cd rust-core && cargo test <test_name>

# Swift tests
cd RemTUIKit && swift test
```

### Code Quality

```bash
make check              # All quality checks (formatting, linting, compilation)
make check-rust         # Rust formatting, clippy, compilation check
make check-swift        # Swift compilation check

make fmt                # Format all code
make fmt-rust           # Format Rust with cargo fmt
make lint               # Run all linters (clippy for Rust)
```

### Debugging

```bash
make debug              # Run with debug logging enabled
make debug-rust         # Debug Rust components specifically
make debug-swift        # Debug Swift components specifically
make debug-build        # Verbose build output

# Troubleshooting
make debug-permissions  # Debug permission issues
make clean-all          # Deep clean everything (use when builds fail)
make fix-checksums      # Fix UniFFI checksums manually
```

## Critical: UniFFI Checksum Management

**The most common build issue** is UniFFI checksum mismatches. Understanding this is crucial:

### The Problem
When you rebuild Rust code, UniFFI generates new checksums in the Swift bindings. If these don't match the Rust library, you get runtime errors.

### Solutions

1. **For Swift-only changes**: Use `make run-direct` or `make dev-swift` - these build Swift without regenerating Rust bindings
2. **After Rust changes**: Use `make build-uniffi` which automatically runs `fix-checksums.sh`
3. **If you get checksum errors**: Run `make fix-checksums`
4. **Last resort**: `make clean-all && make build`

### Files Involved
- `RemTUIKit/Sources/RemTUIKit/RemCore.swift` - Contains checksum validation (auto-generated)
- `fix-checksums.sh` - Updates checksums to match current Rust library
- Never manually edit `RemCore.swift`, `RemCoreFFI.h` - they are auto-generated

## Project Structure

```
rem/
├── RemTUIKit/                    # Swift Package (System Integration)
│   ├── Package.swift
│   ├── Sources/
│   │   ├── RemTUIKit/
│   │   │   ├── RemindersService.swift    # EventKit integration
│   │   │   ├── PermissionManager.swift   # Permission handling
│   │   │   ├── RemCore.swift            # Generated UniFFI bindings
│   │   │   ├── RemCoreFFI.h             # Generated C headers
│   │   │   └── librem_core.dylib        # Rust library (copied here)
│   │   └── RemCoreFFI/
│   │       └── include/                  # C headers for FFI
│   └── Tests/RemTUIKitTests/
├── rust-core/                   # Rust Library (TUI Core)
│   ├── Cargo.toml              # Dependencies: uniffi, ratatui, crossterm
│   ├── src/
│   │   ├── lib.rs              # UniFFI exports, global state, type definitions
│   │   ├── rem_core.udl        # UniFFI interface definition (MODIFY THIS for new types)
│   │   ├── types.rs            # Shared data structures
│   │   ├── bin/
│   │   │   └── uniffi-bindgen.rs  # UniFFI binding generator
│   │   └── tui/
│   │       ├── mod.rs
│   │       ├── app.rs          # Main TUI logic, event loop, rendering
│   │       ├── components.rs   # UI components (lists, forms)
│   │       └── events.rs       # Event handling
│   └── target/release/librem_core.dylib  # Built library
├── RemTUI/                     # Swift Executable
│   ├── Package.swift
│   └── Sources/main.swift      # Entry point, action processing loop
├── Makefile                    # All development commands
├── build.sh                    # Build orchestration script
├── fix-checksums.sh            # UniFFI checksum fixer
└── docs/
    ├── ARCHITECTURE.md         # Detailed architecture documentation
    └── DEVELOPMENT.md          # Step-by-step feature development guide
```

## Key Files and Their Roles

### Swift Layer

**RemTUIKit/Sources/RemTUIKit/RemindersService.swift**
- EventKit integration using async/await
- Concurrent list and reminder loading
- CRUD operations: create, toggle completion, delete reminders
- Color extraction from calendar metadata

**RemTUIKit/Sources/RemTUIKit/PermissionManager.swift**
- Native permission request dialogs
- Permission status checking
- User-friendly error guidance

**RemTUI/Sources/main.swift**
- Application entry point
- Permission checking workflow
- Data loading and TUI initialization
- Action processing loop: receives `TuiAction` from Rust, processes via EventKit

### Rust Layer

**rust-core/src/lib.rs**
- UniFFI exports: `start_tui()`, `run_persistent_tui()`, `continue_persistent_tui()`, etc.
- Type definitions: `ReminderList`, `Reminder`, `NewReminder`, `TuiAction`, `RemError`
- Global TUI state management via `Mutex`

**rust-core/src/rem_core.udl**
- Defines all types shared between Rust and Swift
- Must be updated when adding new actions or data structures
- After changes: run `make build-uniffi`

**rust-core/src/tui/app.rs**
- TUI application logic using Ratatui
- Three main views: Lists, Reminders, CreateForm
- Event loop: keyboard input → actions
- Rendering: beautiful terminal UI with colors and borders

### Build System

**Makefile**
- 60+ targets for all development workflows
- Organized by category: building, testing, debugging, CI
- Color-coded output for better readability

**build.sh**
- Orchestrates: Rust build → UniFFI generation → dylib copy → Swift build
- Moves generated files to correct Package.swift locations

**fix-checksums.sh**
- Updates hardcoded checksums in `RemCore.swift`
- Run automatically by `make build-uniffi`
- Run manually if you get checksum errors

## Data Flow

### Startup Sequence
1. `main.swift` starts → checks permissions via `PermissionManager`
2. `RemindersService` loads lists via EventKit (concurrent, fast)
3. Calls Rust `run_persistent_tui(lists)` with loaded data
4. Rust displays TUI, user interacts, generates `Vec<TuiAction>`
5. Actions returned to Swift for processing
6. Swift updates EventKit data
7. Reloads data and calls Rust `continue_persistent_tui()` for next iteration

### Action Processing Loop
```
User Input (j/k/dd/c/q)
    ↓
Rust TUI Event Handler (tui/app.rs)
    ↓
TuiAction enum (Quit, SelectList, ToggleReminder, DeleteReminder, CreateReminder, etc.)
    ↓
Swift main.swift receives Vec<TuiAction>
    ↓
RemindersService processes actions via EventKit
    ↓
Reload data → Continue TUI loop
```

## Common Development Tasks

### Adding New TUI Actions (Full Stack)

1. **Define action in `rust-core/src/lib.rs`**:
   ```rust
   #[derive(uniffi::Enum, Clone, Debug)]
   pub enum TuiAction {
       // existing actions...
       YourNewAction { param: String },
   }
   ```

2. **Add to `rust-core/src/rem_core.udl`**:
   ```udl
   [Enum]
   interface TuiAction {
       // existing actions...
       YourNewAction(string param);
   };
   ```

3. **Implement key handling in `rust-core/src/tui/app.rs`**:
   ```rust
   KeyCode::Char('y') => {
       self.actions.push(TuiAction::YourNewAction {
           param: "value".to_string()
       });
   }
   ```

4. **Process action in `RemTUI/Sources/main.swift`**:
   ```swift
   case .yourNewAction(let param):
       // Call RemindersService to handle the action
   ```

5. **Rebuild**:
   ```bash
   make build-uniffi    # Regenerate bindings
   make build-swift     # Build Swift
   make run-direct      # Test
   ```

See `docs/DEVELOPMENT.md` for complete step-by-step examples using delete and create functionality.

### Adding Swift Features

1. Implement in `RemTUIKit/Sources/RemTUIKit/RemindersService.swift`
2. Test with `make test-swift`
3. Use from `RemTUI/Sources/main.swift`
4. For Swift-only changes: use `make dev-swift` to avoid checksum issues

### Debugging Build Issues

1. **UniFFI checksum mismatch**: `make fix-checksums` or `make clean-all && make build`
2. **Dylib not found**: Check `RemTUIKit/Sources/RemTUIKit/librem_core.dylib` exists, run `make build-uniffi`
3. **Swift compilation errors**: `make check-swift` for details
4. **Rust compilation errors**: `make check-rust` for details
5. **Mysterious failures**: `make clean-all && make build` (nuclear option)

### Running Tests

```bash
# All tests
make test

# Single Rust test
cd rust-core && cargo test test_name

# Single Rust test with output
cd rust-core && cargo test test_name -- --nocapture

# Swift tests
cd RemTUIKit && swift test

# Integration validation
make test-migration
```

## Important Notes

1. **Requires macOS 14.0+** for EventKit APIs used by RemindersService
2. **Never edit generated files**: `RemCore.swift`, `RemCoreFFI.h` are auto-generated by UniFFI
3. **UniFFI workflow**: Changes to `.udl` or Rust types → `make build-uniffi` → checksums fixed automatically
4. **Use `make run-direct`** when working on Swift code to avoid unnecessary Rust rebuilds
5. **Development mode**: `make dev` watches all files, `make dev-swift` watches Swift only (faster, preserves checksums)
6. **Permission handling** is automatic via native dialogs - no manual TCC.db editing

## Architecture Benefits

This design achieved significant improvements over the previous Rust-only architecture:

- **Cold Start**: 18+ seconds → <1 second (eliminated AppleScript)
- **List Loading**: 2-3 seconds → <500ms (concurrent EventKit)
- **Reminder Fetch**: 1-2 seconds/list → <200ms/list (native APIs)
- **Type Safety**: Manual FFI → UniFFI-generated bindings with checksum validation
- **Permissions**: Manual setup → Native macOS dialogs
- **Testing**: Single test suite → Layered testing (Rust unit tests + Swift integration tests)

For detailed architecture information, see `docs/ARCHITECTURE.md`.
For step-by-step feature development guide, see `docs/DEVELOPMENT.md`.
