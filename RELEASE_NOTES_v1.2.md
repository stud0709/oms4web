# oms4web updates for the OneMoreSecret 1.2 release

The [web app](https://stud0709.github.io/oms4web/) is deployed independently. Save edits and complete any key exchange, then reload and choose **Update** when prompted. Keep your browser's site data intact so your local vault stays available.

## Finding and editing entries

- Entries stay in alphabetical title order when you use them.
- With no active tag, start a search with `#` to narrow the tag list while keeping entries visible. Select a tag to filter entries.
- Fields beginning with `oms4web://` display the reference and become read-only. The eraser clears the link from the current entry. The source entry stays unchanged. Choose **Cancel** to discard the edit or **Save Changes** to keep it.
- Linked passwords have no visibility or generation buttons. Clearing the link restores the usual password controls.

## Pairing and updates

- Recreate older Nostr pairings with OneMoreSecret 1.2. The phone sets a shared 12-hour deadline when it accepts the pairing. Reloads and messages do not extend it.
- Restoring a saved pairing no longer opens relay connections on startup. Connections open when you pair, unlock through Nostr or send data. The default relays are `wss://relay.snort.social` and `wss://relay.nostr.net`.
- A single update notification lets you choose when to apply a new version.

Remote script enrollment and execution are available in OneMoreSecret and omsCompanion. They require no web vault or browser pairing.
