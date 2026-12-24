# Gossip Analytics — Unity XR SDK

**Analytics for VR/XR, built for Unity. Drop it in, and in 6 steps you’re sending real user
behavior to your dashboard — heatmaps, gaze, hand & controller use, comfort, and UX issues.**

![From Quick Setup in Unity to heatmaps, gaze, UX issues and accessibility in the Gossip Analytics dashboard](.github/assets/gossip_analytics-sdk-demo.gif)

> **Proprietary SDK.** Free to install. Sending data requires a Gossip Analytics account, an
> active subscription and valid API keys. Use is governed by the [license](LICENSE.md).

Most of the setup is auto-assigned: trackers, interactable detection, and permissions come
pre-configured — you just deselect what you don’t need. It’s framework-agnostic (works with
Unity XR Interaction Toolkit and Meta Interaction SDK), non-destructive, and **uninstalls in
2 clicks**.

**Docs:** [Setup guide](https://gossipanalytics.com/guide) ·
[XR SDK hub](https://gossipanalytics.com/xr-sdk-hub) ·
[Unity XR analytics](https://gossipanalytics.com/unity-xr-analytics) ·
[Meta Quest analytics](https://gossipanalytics.com/meta-quest-analytics) ·
[Changelog](CHANGELOG)

---

## What you get

A live dashboard at [app.gossipanalytics.com](https://app.gossipanalytics.com) with:

- Sessions & users — counts, active users, average session time, sessions per day, versions.

- Spatial heatmaps — movement, gaze (eye), and hand/controller density over your scene.

- Immersion — presence, comfort/ergonomics (head/hand position, FOV), posture (sitting/standing),
  playable area.

- UX issues — crashes, freezes, and behavioral friction (interaction struggle, exploration
  without progress, presence drops).

- Accessibility — checks and signals grouped by perceivable, operable, understandable and robust.

- Device & performance — FPS, memory, battery, connectivity, peripherals, audio reactions.

- Events & flows — object interactions, passthrough, and user journeys.

---

## Why it’s fast to adopt

- 6 steps to running. Quick Setup wires the manager, settings, and trackers for you.

- Auto-assigned where it can be. Interactables are auto-detected and instrumented; trackers and
  permissions come pre-selected — deselect anything you don’t want.

- Framework-agnostic. Interaction capture works automatically with Unity XRI and Meta
  Interaction SDK — no glue code.

- Non-destructive & reversible. A 2-click uninstall removes every SDK component and asset and
  leaves your scenes, scripts, and other packages untouched.

- Three environments, three API keys. Separate Dev / Beta / Production keys so test data never
  pollutes your live reports.

---

## Requirements

- Unity 2022.3 or newer (declared in the package manifest; developed and tested on Unity 6 / 6000.x).

- An XR provider: OpenXR or Oculus XR Plugin (you install one, based on your target device).

- Auto-installed on first import (you’ll get a one-click prompt): Input System, XR Plugin Management,
  and the SDK’s runtime dependencies.

- A Gossip Analytics account with an active subscription, and your 3 API keys (see below).

---

## Install (6 steps)

1. **Add the package.** Unity → Window ▸ Package Manager ▸ + ▸ Add package from git URL… and paste:

   ```
   https://github.com/Gossip-Analytics/Gossip_Analytics_Unity-SDK.git
   ```

   On first load the SDK detects missing dependencies and offers to install them — click Install.
   (Install an XR provider manually if prompted.)

2. **Import the Sample.** Package Manager → Gossip Analytics SDK → Samples ▸
   **Step 2 - Import to Complete Setup** ▸ Import. This brings in the manager prefab.

3. **Run Quick Setup.** Window ▸ Gossip Analytics ▸ **1 — Quick Setup**. It adds the manager and
   settings to your scene (once; it persists across scenes) and opens the settings Inspector.

4. **Enter your 3 API keys and press Check Connection.** In the GossipSettings Inspector, paste your
   **Dev API Key**, **Beta API Key** and **Prod API Key**, pick the Environment you are building for,
   and press **Check Connection** to verify.

5. **Choose what to track.** Window ▸ Gossip Analytics ▸ **2 — Instrumentation Manager**. Trackers
   and interactables come pre-selected; deselect anything you don’t want.

6. **Play or Build & Run.** Open your dashboard and check that the data arrives.

---

## Your 3 API keys

Every app has three keys, one per environment. Get them in the dashboard at
[app.gossipanalytics.com](https://app.gossipanalytics.com), in the **Company Overview** section.

| Environment | Key in GossipSettings | Use it for |
|---|---|---|
| Dev | Dev API Key | Your own tests in the Editor and on your headset |
| Beta | Beta API Key | Builds you share with testers before release |
| Production | Prod API Key | The build your real users install |

The SDK sends data with the key of the Environment selected in GossipSettings, so each environment
has its own dashboard data. A build-time check warns you if you’re about to build with the Dev
environment, so live users don’t end up in your Dev reports.

---

## What you configure yourself (honest 2 minutes)

Almost everything is automatic, but a few things need your input for accurate data:

- API keys + environment — required (step 4).

- Enable Heatmaps — keep the Enable Heatmaps toggle on in GossipSettings (on by default) for
  spatial / gaze / hand heatmaps.

- Play-area bounds — set worldMinXZ / worldMaxXZ on the heatmap / eye / audio trackers to your
  actual play area, so heatmaps line up.

- Posture thresholds — set the sit/crouch height thresholds to your player’s real standing height.

- App-level passthrough — if your app toggles passthrough, wire
  OnPassthroughEnabled() / OnPassthroughDisabled(). (Guardian-boundary passthrough is captured
  automatically.)

That’s it — no per-object code for interactions, no manual tracker wiring.

---

## Uninstall (2 clicks)

Window ▸ Gossip Analytics ▸ Uninstall SDK → confirm. It removes all SDK components from your scenes,
the settings and instrumentation assets, the imported sample, and the package itself. **Your own
scenes, scripts, and other packages are left untouched.**

---

## Notes

- Active subscription required — data is collected and shown on the dashboard while your Gossip
  Analytics subscription is active.

- Image captures (scene / gaze / interaction snapshots that power image heatmaps) are uploaded
  only in the Production environment.

---

## License

The Gossip Analytics SDK is proprietary software owned by Gossip Analytics. You may integrate it
into Unity applications and use it to send data to the Gossip Analytics platform under the terms
of the [license](LICENSE.md). Redistribution, resale and reverse engineering are not permitted.
The license does not cover the Gossip Analytics platform, dashboard or AI models, which are
provided under Gossip Analytics’ terms of service.

---

## Support

- Dashboard & API keys: [app.gossipanalytics.com](https://app.gossipanalytics.com)
- Docs: [gossipanalytics.com/guide](https://gossipanalytics.com/guide)
- Issues / contact: support@gossipanalytics.com

---

*Privacy note: audio-reaction detection processes brief microphone samples *on-device* for emotion
signals; no audio recordings are stored or transmitted.*
