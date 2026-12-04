# AdMob SDK test integration

The current GitHub/local app uses Google's actual Mobile Ads Flutter SDK and official Google demo units. It does not render fake advertisement cards in the GitHub runtime, request live monetized units, or upload coins to Firebase.

## Enable on a phone

1. Install the debug APK on an Android device with network access and Google Play services.
2. Open Profile → Preferences & privacy → AdMob test ads → Enable SDK test ads.
3. Visit Home, Tasks, Rewards, Explore, News, Tips or a guide to exercise the available display placements. Google supplies creatives marked as test ads.
4. Complete the daily quiz or tap Done reading at the end of an article/guide to exercise an interstitial, if one is already preloaded and the minimum three-minute cooldown has elapsed.
5. Open the coin wallet and select Watch test ad for the voluntary rewarded-video test. It offers 25 local coins by default, once per UTC day. Only the SDK earned-reward callback can award it; early dismissal gives no reward. Duplicate earned callbacks do not duplicate the award.

The app remembers the tester's opt-in. Ads can be disabled from the same switch. `ADS_ENABLED=false` at build time disables the integration. These are Android demo placements; production monetization and iOS ad configuration are not enabled.

## Placement behavior

- Home has a native template when there is sufficient width, otherwise an adaptive banner.
- Existing Tasks, Rewards and Explore display slots use the real SDK in the GitHub runtime once enabled. News, Tips and article/guide reading pages have adaptive banners.
- Banner width is derived from available layout width; a 320-pixel fixed banner is never forced into a narrower padded phone layout. Failed or timed-out loads collapse cleanly.
- No app-open ad, splash ad, forced exit ad or ad interruption during heist forms, toolkit forms or active quiz questions is added.
- Interstitials preload. An asynchronous load completion never displays an ad by itself. Showing requires a new eligible completion action; cooldown is persisted when the SDK reports that the ad actually appeared.
- Rewarded ads are optional and are separate from the three-tip daily reading task.

## Separate GitHub configuration

Edit `ads.json` in `akhileshgulia72-dotcom/gta6-companion-server`:

```json
{
  "enabled": true,
  "banners": true,
  "nativeFeed": true,
  "interstitials": true,
  "rewarded": true,
  "cooldownSeconds": 180,
  "rewardCoins": 25
}
```

Ad unit IDs are fixed in code and cannot be replaced with live IDs through public JSON. Cooldown cannot be below 180 seconds. Reward amounts must be 0–1000. All ten feature files must validate before a refresh replaces the local snapshot.

## IDs and consent boundary

Android sample app ID: `ca-app-pub-3940256099942544~3347511713`.

- Banner: `ca-app-pub-3940256099942544/9214589741`
- Native: `ca-app-pub-3940256099942544/2247696110`
- Interstitial: `ca-app-pub-3940256099942544/1033173712`
- Rewarded: `ca-app-pub-3940256099942544/5224354917`

The tester explicitly opts into demo SDK requests. Requests use Google's demo units and the non-personalized flag. Demo opt-in is not recorded as UMP consent. The historical production adapter retains its UMP flow, but it is not the active GitHub runtime. Before adding real monetized units, configure your own AdMob app, published privacy policy and region-appropriate UMP messages, and gate live requests using `canRequestAds()`. Do not treat this test-only mode as production consent or paid-reward verification.

## Verification limits

Automated SDK channel tests simulate Google's callbacks and verify early dismissal, exactly-once local reward grants, test unit IDs, preloading and cooldown. They do not prove network ad delivery. No Android device was connected during development; physical-device test creatives and consent behavior still need checking.

Official references: [test ads](https://developers.google.com/admob/flutter/test-ads), [banners](https://developers.google.com/admob/flutter/banner), [rewarded](https://developers.google.com/admob/flutter/rewarded), [UMP](https://developers.google.com/admob/flutter/privacy).
