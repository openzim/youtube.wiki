**Version tested: `2.1.5`**

| Readers/Features | Version Platform | Platform version | Home UI OK | Video UI OK | VideoJS UI | Plays video | Has Sound | Duration OK | Play/pause button | Plays | Pauses | Fullscreen | Seeks | Streams | PiP UI | PiP OK |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| Kiwix Android | `3.2.1` | Android | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | ? | ? |
| Kiwix Desktop | `2.0.1-1` | Windows | OK | OK | OK | Unreliably [desktop#425](https://github.com/kiwix/kiwix-desktop/issues/425) | OK [1](#notes) | OK [1](#notes) | OK [1](#notes) | OK [1](#notes) | OK [1](#notes) | OK [1](#notes) | OK [1](#notes) | OK [1](#notes) | YES | NO [#54](/openzim/youtube/issues/54) |
| Kiwix Desktop | `2.0.1-1` | Linux |  |  |  |  |  |  |  |  |  |  |  |  | YES | NO [#54](/openzim/youtube/issues/54) |
| Kiwix macOS | `2.1` | macOS | OK  | OK | OK | OK | OK | OK | OK | OK | OK | Broken #33 | Broken #91 | OK? | YES | NO [#54](/openzim/youtube/issues/54) |
| Firefox/kiwix-serve | `75.0` | Windows | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | ? | ? |
| Firefox/kiwix-serve | `75.0` | macOS | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | NO | NO |
| Firefox/kiwix-serve | `75.0` | Linux | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | ? | ? |
| Firefox/kiwix-serve | `75.0` | Android | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | ? | ? |
| Chrome/kiwix-serve | `81.0` | Windows | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | ? | ? |
| Chrome/kiwix-serve | `81.0` | macOS | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | YES | YES |
| Chrome/kiwix-serve | `81.0` | Linux | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | YES | YES |
| Chrome/kiwix-serve | `81.0` | Android | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | ? | ? |
| Safari/kiwix-serve | `13.1` | macOS | OK | OK | OK | OK | OK | OK | OK | OK | OK | Broken [#33](/openzim/youtube/issues/33) | NO [#91](/openzim/youtube/issues/91) | OK | YES | NO [#54](/openzim/youtube/issues/54) |
| Safari/kiwix-serve | `13.1` | iOS **iPhone** | OK | OK | OK | Broken [#34](/openzim/youtube/issues/34) | NO | OK | NO | NO | NO | Broken [#33](/openzim/youtube/issues/33) | No [#91](/openzim/youtube/issues/91) | NO | NO | NO |
| Safari/kiwix-serve| `13.1` | iOS **iPad** | OK | OK | OK | OK | OK| OK | OK | OK | OK | Broken [#33](/openzim/youtube/issues/3) | Broken [#91](/openzim/youtube/issues/91) | OK? | NO | NO |
| Edge/kiwix-serve | `81.0` | Windows | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | OK | ? | ? |

## __Notes__:
1. when video plays