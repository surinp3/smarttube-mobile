# SmartTube Pat TV

Google TV edition of SmartTube, built alongside—not instead of—the SmartTube Mobile app.

- YouTube video links in descriptions now open directly in SmartTube, including timestamped links, Shorts and live videos.
- Install package: `app.smarttube.pattv`. Google TV Streamer can run 32-bit Android apps even when its CPU is 64-bit; use the ARMv7 APK if the ARM64 APK reports `INSTALL_FAILED_NO_MATCHING_ABIS`, or the universal APK for either ARM architecture.
- Upstream source and MediaServiceCore revisions are pinned for reproducible builds.
- Prefers the downgraded TV client, which is capable of direct streams, with the original TV and other clients preserved as fallbacks. YouTube may change which clients are functional.
- Adaptive temporary VOD read-ahead up to ten minutes or a memory-safe target up to 500 MB, with 3-second start and 7-second rebuffer targets. Live/unknown streams stop at 30 seconds; low-buffer mode keeps five seconds. No offline/full-video download is promised.
- After 12 seconds of cumulative buffering within a minute, TV VOD playback tries another client rather than blindly reloading the same one. SABR reload-token fixes from the pinned upstream revision remain in place.
- Never silently changes a user's DNS preference to Google DNS during stall recovery.
- Separate signed `tv-v21` release with ARMv7, ARM64 and universal options, not test APKs; signed with the permanent signing secret so future updates can install over them.
- **Related videos** in the player controls opens subject-first suggestions below
  the playing video; a focusable retry card appears when results are unavailable.
  See the [TV v14 player fix and tests](TV_PLAYER_SUGGESTIONS.md).
  News fills from Swedish/Sweden and English breaking-news publisher searches.
  See the [quantity/freshness fix and live results](NEWS_FEED_FIX.md).
  See [news and buffer behavior](DISCOVERY_AND_BUFFERING.md).
- Rumble playback accepts TV remote keys with explicit player focus, media-key
  routing, controller navigation and a two-step Back flow. See the
  [TV v18 remote fix and regression coverage](RUMBLE_TV_REMOTE_FIX.md).
- **Follow on Rumble** in the YouTube player controls looks up the creator.
  Choose a channel to save it to your synced SmartTube follows.
- The main sidebar opens **YouTube**, **Rumble** or **Both**. **Both** mixes
  YouTube and matching Rumble videos in each category, including videos from
  Rumble channels you do not follow.
- Home uses the same mixed categories in a vertical grid. It starts with
  **Recent from your channels**, mixing YouTube subscriptions and Rumble videos
  by upload date. Rumble cards show the channel name and upload date when available.
- Back from playback restores the watched card in the Home grid, even if recent uploads have moved it.
- Video cards show rounded corners, a focus frame, and a title below the thumbnail. On Home only, video thumbnails show the YouTube or Rumble logo in the top left; dedicated source pages do not repeat these logos.
- **Settings → Rumble + Bunny sync** opens the shared browser and pairing controls.
  Enter the TV's 10-digit code in the mobile app to connect it to the hosted
  sync service.
- [TV v11 update recovery](V11_UPGRADE_RECOVERY.md) documents alternate download hosts,
  the tested legacy-client path and safe manual in-place installation.
- In-app update checker reads `tv_update.json` on main, rather than the upstream SmartTube update manifest. Update this JSON and release URL with every future TV release.
- No claims of zero buffering: actual performance depends on CDN, ISP, YouTube API changes and the attached device. Test on the Google TV Streamer before judging reliability.

The app runs the standard SmartTube TV/remote-control interface; the phone-specific activity only runs in the separate `stmobile` variant. The distinct package ID means the official TV app can remain installed for comparison.

For ongoing protection against YouTube playback changes and for a manual
signed in-place rollback to a known-good TV release, see
[Upstream checks and safe rollback](UPDATES_AND_RECOVERY.md).
