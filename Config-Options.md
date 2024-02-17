- [TalkState](https://github.com/WWYDF/TalkState) (bool)
  - Allows sleepers to wake up from talking nearby.
  - Works by sending your talking state from Mumble to OpenPA.
  - By default, this is **disabled**.
  - **Requires [TalkState Plugin](https://github.com/WWYDF/TalkState) for [Mumble](https://www.mumble.info/downloads/).**

- Refresh Rate (int)
  - Changes the polling rate at which OpenPA will check for TalkState changes.
  - It's recommended to keep it between `90ms` and `180ms`.
  - By default, it is **`120ms`**.

- Verbose (bool)
  - Enables debug logs in the BepInEx console.
  - Can get very spammy, but useful for debugging.
  - By default, this is **disabled**.