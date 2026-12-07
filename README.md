# Twinport

> 🚧 **Work in progress.** Not usable yet. Follow along or star the repo to see it ship.

**Migrate React Native apps to SwiftUI, screen by screen, with automated proof that each screen is identical.**

Twinport is a [Claude Code](https://claude.com/claude-code) plugin: a set of skills and a team of agents that move a React Native app to native iOS **incrementally**. Every migrated screen has to pass automated parity checks against the original before you're asked to approve it:

- **Behavior:** the same Maestro flow passes on the old screen and the new one
- **Structure:** the accessibility tree matches (labels, roles, reading order)
- **Layout:** every element is within ±4pt of the original's position and size
- **Network:** the same API requests for the same user actions
- **Visual:** side-by-side review of the two screenshots

The agents write the code. The checks decide whether it's right.

## Planned commands

| Command | What it does |
|---|---|
| `/twinport:analyze` | Inventory of screens, dependencies and unsupported libraries |
| `/twinport:baseline` | Generate flows and record the original app's behavior as the reference |
| `/twinport:plan` | Ordered migration plan: auth first, leaf screens next, navigation shell last |
| `/twinport:migrate <Screen>` | Build → check → agent review → full regression → your approval |
| `/twinport:status` | Progress and metrics |

## Requirements (v1)

- React Native ≥ 0.76 with the New Architecture (bare, or Expo after `expo prebuild`)
- iOS / SwiftUI output (Android planned for v2)
- macOS with Xcode

## License

[MIT](LICENSE)
