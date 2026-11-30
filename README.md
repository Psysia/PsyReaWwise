<p align="center">
  <a href="https://github.com/Psysia/PsyReaSFX">
    <img src="assets/brand/psyreasfx-hero.png" alt="Psysia REAPER Tools" width="100%">
  </a>
</p>

# PsyReaWwise WebView

**English** · [简体中文](README_zh-CN.md)

Edit Wwise audio in REAPER, then replace the selected Originals with renders from the matching regions. Review the routing, choose a REAPER render preset, and optionally sync the same WAVs to the REAPER project's `Samples` folder.

[0.2.0 Beta 6 release notes](https://github.com/Psysia/PsyReaSFX/releases/tag/psyreawwise-v0.2.0-beta6) · [Windows x64 ZIP](https://github.com/Psysia/PsyReaSFX/releases/download/psyreawwise-v0.2.0-beta6/PsyReaWwise-WebView-0.2.0-beta6-win64.zip) · [PsyReaSFX (PRS)](https://github.com/Psysia/PsyReaSFX)

## Install

**Requirements** Windows x64, REAPER 7 with region selection APIs (tested on 7.86), and ReaWwise 1.0.4 or later for WAAPI. Enable WAAPI in Wwise User Preferences and open your project. PRW defaults to `127.0.0.1:8080`. [ReaWwise](https://github.com/audiokinetic/ReaWwise)

1. In REAPER, open **Extensions → ReaPack → Import repositories** and add the PRS subscription. If you already subscribe to PRS, start at step 2.

   ```text
   https://raw.githubusercontent.com/Psysia/PsyReaSFX/main/index.xml
   ```

2. Run **Synchronize packages** and install **PsyReaWwise WebView**. The WebView panel and ReaWebAPI runtime are included.
3. Run `PsyReaWwise_WebView.lua` from the Action List. A compatible loaded ReaWebAPI is reused. On a fresh setup, the action prepares the bundled runtime and prompts you to restart REAPER once.

For an offline install, extract the entire ZIP and load `PsyReaWwise_WebView.lua` through **Action List → New action → Load ReaScript**. The legacy 0.1.0 edition remains available as a separate package. [0.1.0 release](https://github.com/Psysia/PsyReaSFX/releases/tag/psyreawwise-v0.1.0)

### Float and minimize the panel

Use the title bar to minimize the floating WebView. With js_ReaScriptAPI loaded, the window has a taskbar entry like PRS. Click its taskbar entry or run the same action to restore it. When docked, the panel follows REAPER's docker. [Window behavior helper](lib/window.lua)

## Replace Wwise WAVs

1. **Select the audio.** Select regions in REAPER and their target WAVs in Wwise Media Pool, or select the corresponding Wwise sources or Sounds. For region render matrix projects, assign one output to each region you plan to pair. The matrix can point to a track or the master.
2. **Preview the routes.** Open **Transfer to Wwise → Preview transfer**. Unique matching names connect automatically, ignoring case and the `.wav` extension. Drag from a region's socket to each WAV that should use its audio. You can also click the region and then the WAV. Connecting a new region to a WAV reroutes that target. Use **×** next to a WAV or select a cable and press **Delete** to disconnect it. **Disconnect all** clears the preview's routes.
3. **Review render settings.** Open **Render settings** to use a preset saved as **All settings** in REAPER. Review the sample rate, channels, WAV depth, normalization, limiter, fades, and tail. The selected regions and matrix supply the source and bounds.
4. **Render and replace.** Each destination uses its existing Wwise WAV filename and source GUID. For a region with one destination, PRW syncs the region name to the target WAV's basename after verifying the replacement. A region with multiple destinations keeps its shared edit name. REAPER can undo all the region renames from one batch together.

**Sync to Samples** is enabled by default. It writes the same WAV next to the current `.rpp` in `Samples`, or to an export folder you choose. The preview shows whether each Samples file will be added or replaced.

## Replace WAVs from multiple project tabs

1. Open **Multi-project replace**. The list shows all open REAPER project tabs. Filter by project or region name and check the regions to render.
2. Select the target WAVs in Wwise and click **Preview transfer**. Matching names connect automatically when the pair is unique. Drag cables for the remaining routes and check the export path on each destination.
3. Choose **Project Samples** to use `Samples` beside each region's `.rpp` or that project's configured export folder. Choose **Shared folder** to put all render copies in a folder you select. Turn off **Export render copies** for Wwise-only replacement.
4. Click **Render and replace**. Each region uses its project's routing. PRW stages the renders before replacing the Wwise WAVs and restores the original active project tab.

Use **Refresh projects** after opening or closing tabs or editing a region's bounds or matrix. The preview flags duplicate names that would write to the same export path. For an unsaved project, use a chosen export folder or save the project to use its default Samples path.

### Presets and output

Choose a preset with one WAV output for Wwise replacement. A secondary format is rendered to staging. With a preset, each connected region is rendered once. PRW defaults use the target WAV's sample rate and channel count, so destinations with the same format share one render per region. If SWS is loaded, PRW can also apply preset render speed, resampling mode, and the internal project-rate option. PRW restores the render settings and region selection after the batch.

## More workflows

| I want to | In PsyReaWwise |
| --- | --- |
| Bring Wwise audio into REAPER | In **Import into REAPER**, read the Wwise selection and import working copies. You can also create regions or bind an existing item or region to a Wwise source. |
| Update a bound item or region | In **Update existing sources**, select the bound items or regions, preview the targets, and publish. Assigned region matrix outputs are used when configured. |
| Send files using the current REAPER render range | With no regions selected, choose a Wwise source, Sound, or container as the destination reference. Preview **Same level / Inside container** or **One level up** and render to that destination. |

Staged renders and backups are saved in `PsyReaWwise/Transfers` under the REAPER media directory. The result reports how many Wwise files were verified and how many Samples copies were synchronized.

## Use with PsyReaSFX

Find, audition, and organize local sound effects in **PsyReaSFX (PRS)**. Its REAPER workspace includes waveform audition, UCS browsing, and similarity search. Once the sound is in your session, use PsyReaWwise to send the finished audio to Wwise. Both tools are available through the same PRS ReaPack subscription. [Explore PsyReaSFX and its REAPER tools](https://github.com/Psysia/PsyReaSFX)

## Runtime and verification

Use **中文 / EN** in the header to switch PsyReaWwise's interface language while keeping the current preview and routes. PsyReaWwise remembers its own choice. On first launch it uses the PRS language preference, then the Windows display language if no preference is set.

The package ships ReaWebAPI 0.3.9.30-prs.3 under LGPL-3.0-or-later and includes the corresponding source and license notices. [Runtime lock](runtime/reawebapi/runtime-lock.json) · [ReaWebAPI](https://github.com/Psysia/ReaWebAPI)

The bilingual routing panel passed headless Chromium tests. Isolated REAPER 7.86 and WwiseConsole tests verified one-to-many replacement, matrix track isolation across project tabs, preset formats, peak normalization, and exports to both folder modes. Separate native tests verified restoring a minimized floating panel. Native docking acceptance is pending.
