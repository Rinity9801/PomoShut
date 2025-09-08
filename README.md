# PomosShut 🍅

A sleek, modern Pomodoro timer with website and app blocking for macOS, built with Tauri + Rust + React.

## Features

- **Beautiful Glass UI**: Modern gradient background with translucent glass cards
- **Pomodoro Timer**: Customizable work/break intervals with automatic progression
- **Website Blocking**: System-wide domain blocking via hosts file manipulation
- **App Blocking**: Automatic termination of distracting applications
- **Profiles**: Multiple focus profiles with different blocking rules
- **Schedules**: Weekly scheduling for automatic focus sessions
- **Strict Mode**: Prevents skipping or overriding during focus time
- **Emergency Override**: 60-second escape hatch (disabled in strict mode)

## Architecture

This project uses a multi-crate workspace structure:

- **`app-ui/`** - React/Vite frontend with Tailwind CSS
- **`core/`** - Timer engine, scheduling, and database logic
- **`blocker-macos/`** - macOS-specific blocking implementations
- **`helper-macos/`** - Privileged helper for system modifications
- **`scripts/`** - Development and build utilities

## Quick Start

### Prerequisites

- Rust (latest stable)
- Node.js 18+
- macOS 12+ (Monterey or newer)

### Development

1. **Clone and setup:**
   ```bash
   git clone <repository-url>
   cd pomoshut
   ```

2. **Start UI development:**
   ```bash
   ./scripts/dev.sh ui
   ```

3. **Build Rust components:**
   ```bash
   ./scripts/dev.sh build
   ```

4. **Run tests:**
   ```bash
   ./scripts/dev.sh test
   ```

### Key Components

#### Timer Engine (`core/src/timer.rs`)
- State machine for Work/Break/LongBreak sessions
- Pause/resume functionality
- Automatic progression between sessions
- Strict mode enforcement

#### Website Blocking (`blocker-macos/src/hosts.rs`)
- Atomic hosts file manipulation
- DNS cache flushing
- Backup/restore functionality
- Crash-safe rollback

#### App Blocking (`blocker-macos/src/apps.rs`)
- NSWorkspace monitoring
- Graceful → force termination
- Emergency override system
- Accessibility permission handling

#### Scheduling (`core/src/scheduler.rs`)
- Weekly time-based rules
- Auto-start/auto-stop
- Multiple profile support
- Timezone handling

### UI Design

The UI features a glassmorphism design with:
- Animated gradient backgrounds
- Translucent cards with backdrop blur
- Gradient progress rings
- Smooth micro-interactions
- Dark-mode optimized

## Permissions

PomosShut requires the following macOS permissions:

- **Administrator**: For modifying `/etc/hosts`
- **Accessibility**: For monitoring and terminating applications

The app will guide you through granting these permissions on first run.

## Profiles

Create custom profiles with:
- Work/break durations
- Blocked websites
- Blocked applications
- Sessions until long break

Example profiles:
- **Focus**: 25min work, 5min break, blocks social media
- **Study**: 45min work, 15min break, blocks entertainment
- **Deep Work**: 90min work, 20min break, blocks everything

## Development Status

This is the initial Sprint 1 implementation focusing on:
- ✅ Core architecture and workspace setup
- ✅ Timer engine with state management
- ✅ Glossy UI foundation
- ✅ Website blocking via hosts
- ✅ App blocking via NSWorkspace
- 🚧 SMJobBless privileged helper (simplified for now)
- 🚧 Tauri integration
- 🚧 Full scheduling system

## Next Steps (Sprint 2)

- [ ] Complete Tauri integration
- [ ] SMJobBless implementation
- [ ] Schedule management UI
- [ ] Statistics and CSV export
- [ ] Menubar integration
- [ ] Code signing and notarization

## Architecture Notes

### Security
- Minimal privileges principle
- No content inspection, only bundle IDs and domains
- Audit logging for all blocks and overrides
- Secure backup/restore of system files

### Performance
- <1% CPU usage when idle
- Sub-500ms app termination
- Efficient DNS cache management
- Minimal memory footprint

### Reliability
- Crash-safe state management
- Atomic file operations
- Automatic rollback on abnormal exit
- Network change tolerance

## Contributing

1. Follow the existing code style
2. Add tests for new functionality
3. Update documentation
4. Test on multiple macOS versions

## License

[License details]# PomoShut
