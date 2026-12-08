# fs-sound-base

Small data repo of freedesktop-style sound themes (Sound Theme Specification) for FreeSynergy. One folder per set; sets stack through `Inherits=`.

- Sets: `fs-minimal` (base, 25 sounds, uisfx pack `minimal`), `fs-soft`, `fs-glass`, `fs-mechanical` (25 sounds each, packs of the same name), `fs-arcade` (overlay, `Inherits=fs-minimal`, 3 sounds from pack `arcade` + 1 `.disabled`).
- `fs-minimal` has no `Inherits=`: the spec says implementations add `freedesktop` automatically (and it need not be installed).
- Names: freedesktop names where one exists, otherwise `x-freesynergy-<event>` (lookup truncates at the last `-`, so `x-freesynergy-done-saved` falls back to `x-freesynergy-done`).
- `fs-arcade/stereo/expander-toggle-off.disabled` (0 bytes) switches off the inherited collapse sound.

## Source and license
- Audio: uisfx, https://github.com/romainsimon/uisfx (head `9950fe66f993a6660dab9c2651dcbcd899ffd83b`), packages `minimal`, `arcade`, `soft`, `glass` and `mechanical`; CC0-1.0 (attribution appreciated, we give it). See `LICENSE-AUDIO`.
- Sounds: CC0-1.0, see `LICENSE-AUDIO` (applies to all `fs-*/stereo/*.oga`).
- `tools/` (scripts, `map.tsv`): MIT OR Apache-2.0 like fs-components, see `LICENSE-MIT` and `LICENSE-APACHE`.
- Assembled and converted with AI assistance (Claude); files converted from Opus to Vorbis, unchanged otherwise (no gain change; mono/stereo kept).
- Reproduce: `tools/convert.sh <uisfx>/packages/uisfx/sounds` (ffmpeg with libvorbis, `-q:a 4`; table in `tools/map.tsv`).

## Files
| Set | File | uisfx source | uisfx cue |
|---|---|---|---|
| fs-minimal | stereo/window-new.oga | minimal/open.ogg | open |
| fs-minimal | stereo/window-close.oga | minimal/close.ogg | close |
| fs-minimal | stereo/item-selected.oga | minimal/select.ogg | select |
| fs-minimal | stereo/button-toggle-on.oga | minimal/toggle-on.ogg | toggle-on |
| fs-minimal | stereo/button-toggle-off.oga | minimal/toggle-off.ogg | toggle-off |
| fs-minimal | stereo/expander-toggle-on.oga | minimal/expand.ogg | expand |
| fs-minimal | stereo/expander-toggle-off.oga | minimal/collapse.ogg | collapse |
| fs-minimal | stereo/drag-accept.oga | minimal/drop.ogg | drop |
| fs-minimal | stereo/drag-fail.oga | minimal/invalid-drop.ogg | invalid-drop |
| fs-minimal | stereo/window-attention-active.oga | minimal/notification.ogg | notification |
| fs-minimal | stereo/dialog-warning.oga | minimal/warning.ogg | warning |
| fs-minimal | stereo/dialog-information.oga | minimal/info.ogg | info |
| fs-minimal | stereo/dialog-error.oga | minimal/error.ogg | error |
| fs-minimal | stereo/message-new-instant.oga | minimal/receive.ogg | receive |
| fs-minimal | stereo/message-sent-instant.oga | minimal/send.ogg | send |
| fs-minimal | stereo/x-freesynergy-done.oga | minimal/success.ogg | success |
| fs-minimal | stereo/x-freesynergy-done-saved.oga | minimal/checkpoint.ogg | checkpoint |
| fs-minimal | stereo/x-freesynergy-error-blocked.oga | minimal/blocked.ogg | blocked |
| fs-minimal | stereo/x-freesynergy-move.oga | minimal/reorder.ogg | reorder |
| fs-arcade | stereo/dialog-error.oga | arcade/error.ogg | error |
| fs-arcade | stereo/message-new-instant.oga | arcade/receive.ogg | receive |
| fs-arcade | stereo/item-selected.oga | arcade/select.ogg | select |
| fs-arcade | stereo/expander-toggle-off.disabled | (none) | disables inherited sound |
| fs-minimal | stereo/message-new-email.oga | minimal/mention.ogg | mention |
| fs-minimal | stereo/complete.oga | minimal/complete.ogg | complete |
| fs-minimal | stereo/device-added.oga | minimal/connect.ogg | connect |
| fs-minimal | stereo/device-removed.oga | minimal/disconnect.ogg | disconnect |
| fs-minimal | stereo/trash-empty.oga | minimal/delete.ogg | delete |
| fs-minimal | stereo/bell.oga | minimal/press.ogg | press |
| fs-soft | stereo/window-new.oga | soft/open.ogg | open |
| fs-soft | stereo/window-close.oga | soft/close.ogg | close |
| fs-soft | stereo/item-selected.oga | soft/select.ogg | select |
| fs-soft | stereo/button-toggle-on.oga | soft/toggle-on.ogg | toggle-on |
| fs-soft | stereo/button-toggle-off.oga | soft/toggle-off.ogg | toggle-off |
| fs-soft | stereo/expander-toggle-on.oga | soft/expand.ogg | expand |
| fs-soft | stereo/expander-toggle-off.oga | soft/collapse.ogg | collapse |
| fs-soft | stereo/drag-accept.oga | soft/drop.ogg | drop |
| fs-soft | stereo/drag-fail.oga | soft/invalid-drop.ogg | invalid-drop |
| fs-soft | stereo/window-attention-active.oga | soft/notification.ogg | notification |
| fs-soft | stereo/dialog-warning.oga | soft/warning.ogg | warning |
| fs-soft | stereo/dialog-information.oga | soft/info.ogg | info |
| fs-soft | stereo/dialog-error.oga | soft/error.ogg | error |
| fs-soft | stereo/message-new-instant.oga | soft/receive.ogg | receive |
| fs-soft | stereo/message-sent-instant.oga | soft/send.ogg | send |
| fs-soft | stereo/x-freesynergy-done.oga | soft/success.ogg | success |
| fs-soft | stereo/x-freesynergy-done-saved.oga | soft/checkpoint.ogg | checkpoint |
| fs-soft | stereo/x-freesynergy-error-blocked.oga | soft/blocked.ogg | blocked |
| fs-soft | stereo/x-freesynergy-move.oga | soft/reorder.ogg | reorder |
| fs-soft | stereo/message-new-email.oga | soft/mention.ogg | mention |
| fs-soft | stereo/complete.oga | soft/complete.ogg | complete |
| fs-soft | stereo/device-added.oga | soft/connect.ogg | connect |
| fs-soft | stereo/device-removed.oga | soft/disconnect.ogg | disconnect |
| fs-soft | stereo/trash-empty.oga | soft/delete.ogg | delete |
| fs-soft | stereo/bell.oga | soft/press.ogg | press |
| fs-glass | stereo/window-new.oga | glass/open.ogg | open |
| fs-glass | stereo/window-close.oga | glass/close.ogg | close |
| fs-glass | stereo/item-selected.oga | glass/select.ogg | select |
| fs-glass | stereo/button-toggle-on.oga | glass/toggle-on.ogg | toggle-on |
| fs-glass | stereo/button-toggle-off.oga | glass/toggle-off.ogg | toggle-off |
| fs-glass | stereo/expander-toggle-on.oga | glass/expand.ogg | expand |
| fs-glass | stereo/expander-toggle-off.oga | glass/collapse.ogg | collapse |
| fs-glass | stereo/drag-accept.oga | glass/drop.ogg | drop |
| fs-glass | stereo/drag-fail.oga | glass/invalid-drop.ogg | invalid-drop |
| fs-glass | stereo/window-attention-active.oga | glass/notification.ogg | notification |
| fs-glass | stereo/dialog-warning.oga | glass/warning.ogg | warning |
| fs-glass | stereo/dialog-information.oga | glass/info.ogg | info |
| fs-glass | stereo/dialog-error.oga | glass/error.ogg | error |
| fs-glass | stereo/message-new-instant.oga | glass/receive.ogg | receive |
| fs-glass | stereo/message-sent-instant.oga | glass/send.ogg | send |
| fs-glass | stereo/x-freesynergy-done.oga | glass/success.ogg | success |
| fs-glass | stereo/x-freesynergy-done-saved.oga | glass/checkpoint.ogg | checkpoint |
| fs-glass | stereo/x-freesynergy-error-blocked.oga | glass/blocked.ogg | blocked |
| fs-glass | stereo/x-freesynergy-move.oga | glass/reorder.ogg | reorder |
| fs-glass | stereo/message-new-email.oga | glass/mention.ogg | mention |
| fs-glass | stereo/complete.oga | glass/complete.ogg | complete |
| fs-glass | stereo/device-added.oga | glass/connect.ogg | connect |
| fs-glass | stereo/device-removed.oga | glass/disconnect.ogg | disconnect |
| fs-glass | stereo/trash-empty.oga | glass/delete.ogg | delete |
| fs-glass | stereo/bell.oga | glass/press.ogg | press |
| fs-mechanical | stereo/window-new.oga | mechanical/open.ogg | open |
| fs-mechanical | stereo/window-close.oga | mechanical/close.ogg | close |
| fs-mechanical | stereo/item-selected.oga | mechanical/select.ogg | select |
| fs-mechanical | stereo/button-toggle-on.oga | mechanical/toggle-on.ogg | toggle-on |
| fs-mechanical | stereo/button-toggle-off.oga | mechanical/toggle-off.ogg | toggle-off |
| fs-mechanical | stereo/expander-toggle-on.oga | mechanical/expand.ogg | expand |
| fs-mechanical | stereo/expander-toggle-off.oga | mechanical/collapse.ogg | collapse |
| fs-mechanical | stereo/drag-accept.oga | mechanical/drop.ogg | drop |
| fs-mechanical | stereo/drag-fail.oga | mechanical/invalid-drop.ogg | invalid-drop |
| fs-mechanical | stereo/window-attention-active.oga | mechanical/notification.ogg | notification |
| fs-mechanical | stereo/dialog-warning.oga | mechanical/warning.ogg | warning |
| fs-mechanical | stereo/dialog-information.oga | mechanical/info.ogg | info |
| fs-mechanical | stereo/dialog-error.oga | mechanical/error.ogg | error |
| fs-mechanical | stereo/message-new-instant.oga | mechanical/receive.ogg | receive |
| fs-mechanical | stereo/message-sent-instant.oga | mechanical/send.ogg | send |
| fs-mechanical | stereo/x-freesynergy-done.oga | mechanical/success.ogg | success |
| fs-mechanical | stereo/x-freesynergy-done-saved.oga | mechanical/checkpoint.ogg | checkpoint |
| fs-mechanical | stereo/x-freesynergy-error-blocked.oga | mechanical/blocked.ogg | blocked |
| fs-mechanical | stereo/x-freesynergy-move.oga | mechanical/reorder.ogg | reorder |
| fs-mechanical | stereo/message-new-email.oga | mechanical/mention.ogg | mention |
| fs-mechanical | stereo/complete.oga | mechanical/complete.ogg | complete |
| fs-mechanical | stereo/device-added.oga | mechanical/connect.ogg | connect |
| fs-mechanical | stereo/device-removed.oga | mechanical/disconnect.ogg | disconnect |
| fs-mechanical | stereo/trash-empty.oga | mechanical/delete.ogg | delete |
| fs-mechanical | stereo/bell.oga | mechanical/press.ogg | press |

## Known limits
- Loudness is not normalised between sounds (no gain change); needs a step before a real set.
- `tools/check.sh` (11 lines) is throwaway; the check will become a Rust tool (card), not extended in shell.
