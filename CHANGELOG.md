# Changelog

## 2.0.0 — submitted for Chrome Web Store review

### Playback

- Stop-all cancels in-flight sound loading and already-fading sound sources.
- Rapid play/pause no longer leaves duplicate or orphaned audio sources.
- Master pause/resume restores the previous mix and volume levels.
- Keyboard shortcuts and the sleep timer share the same synchronized playback state.
- Popup controls provide accessible play/pause labels and error feedback.

### Sound loops

- The packaged sound recordings have polished, crossfaded loop boundaries.
- All twelve packaged sounds passed full decoding and signal-based seam checks; a real installed-browser listening test is still recommended before publishing.
- Source ZIP intentionally excludes the sound recordings, as before.

### Toolbar

- Dedicated 16px and 32px browser-action icons improve contrast and visibility while preserving the original pastel orb and brand icon.
- Chrome users can pin the extension in the Extensions menu if it is hidden from the toolbar.

### Optional support

- An optional Ko-fi support link opens in a new tab only when intentionally activated.
- No ads, required subscription, tracking scripts, or new extension permissions.

### Testing

The audio-race, background-control, popup-control, and toolbar-icon regression checks pass in a simulated environment. An installed-browser listening test is still recommended before relying on the release.
