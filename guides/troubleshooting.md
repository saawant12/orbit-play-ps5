# Troubleshooting Orbit Play

[All guides](../README.md#guides) · [First connection](getting-started.md) · [Account setup and recovery](account-setup.md)

Start with the message shown in Orbit Play. Keep the PS5 awake and logged into
the intended profile. The desktop app includes the matching helper; choose
**Start helper on PS5** to run it. Export diagnostics after a repeated failure,
before making more changes.

| Where you are stuck | Go to |
| --- | --- |
| The computer app will not open | [First launch](#the-computer-app-will-not-open) |
| Start helper on PS5 fails | [Starting the helper](#start-helper-on-ps5-does-not-work) |
| Find console cannot reach the PS5 | [Finding the console](#find-console-does-not-connect) |
| The code is rejected | [Trust code](#the-trust-code-does-not-work) |
| Pair locally fails | [Pairing](#the-ps5-rejects-pairing) |
| Setup is interrupted or unavailable | [Account setup](#remote-play-setup-is-interrupted-or-unavailable) |
| The PS5 asks for a login passcode | [Start playing](getting-started.md#6-start-playing) |
| Video works but controls do not | [Controls](#video-works-but-controls-do-not) |
| No haptics, or the microphone doesn't work | [Playback and controls](playback-and-controls.md#if-something-feels-wrong) |
| Scripts or an agent can't control the player | [Player control replies](player-control.md#replies) |
| The helper still reports an old version | [Updating the helper](#the-old-helper-version-is-still-running) |
| Play away from home doesn't connect | [Away from home](#play-away-from-home-does-not-connect) |
| You need to report a bug | [Diagnostics](#export-diagnostics) |

## The computer app will not open

Use the build for your operating system and architecture. Apple Silicon Mac
builds need macOS 15 or later; Intel Macs are outside this beta. Windows requires
the whole ZIP to be extracted, including files beside `OrbitPlay.exe`.
On Windows 11 on ARM, use the same x64 ZIP; it runs through Windows' built-in
emulation and has been tested with a PS5.

The Mac beta is not notarized and the Windows beta is not code-signed. Follow
the platform's first-launch steps in [installation](installation.md). On Linux,
make the AppImage executable; use the documented extraction mode if FUSE is
unavailable. A managed computer may restrict running the app.

## Start helper on PS5 does not work

Orbit Play tries Payload Manager on port 8084. If it is unavailable, it uses an ELF loader on port 9021.

- Load the jailbreak and open Payload Manager on the PS5, or enable your ELF
  loader, before choosing **Start helper on PS5**.
- If your loader uses other ports, enter them under **Profile & connection
  options**.
- If a launch could not be confirmed, Orbit Play checks whether the helper
  started. If it still cannot connect, check the PS5 and choose **Find console**
  before attempting another launch.
- If the app reports a different helper version, choose **Replace helper on
  PS5**; see
  [the old helper version is still running](#the-old-helper-version-is-still-running).

## Find console does not connect

1. Confirm the helper is running, or choose **Start helper on PS5**. The Media
   icon alone does not start it.
2. Read the current PS5 address from the helper. Enter just that address in the
   app, without `http://` or a port.
3. Keep both devices on the same trusted local network. Guest networks, Wi-Fi
   client isolation and VPN routing can prevent a connection.
4. On Windows, check that Orbit Play is allowed on your private network.
5. Away from home, Find console connects over the internet once
   [play away from home](play-away-from-home.md) is on; see
   [play away from home does not connect](#play-away-from-home-does-not-connect).

The helper control channel uses TCP port 34179. Keep it local; port forwarding
is not part of Orbit Play setup. After a PS5 reboot, reload the jailbreak and
helper before trying again.

## The trust code does not work

Use the **six-digit Orbit Play code** currently shown by the helper, not a
Remote Play PIN or a code from an older screenshot. Restarting the helper creates
a new code. Find the console again and enter the new code when asked.

From 0.8.0 the PS5 remembers each computer it trusted, so the code is needed
once. If Orbit Play asks again, someone may have chosen **Forget computers** on
the PS5's Orbit Play page, or the PS5 could not save this computer; the app says
when that happens.

If you can't see the PS5's screen, read the current code from
`/data/orbit-play/trust-code.txt` on the PS5 with a file or FTP app, such as
**Files** in Orbit Store (helper 0.7.0 and newer).

## The PS5 rejects pairing

Check the **PS5 profile** shown in the app. Keep that profile logged in during
pairing. If it is wrong, use [the profile-switching steps](#switch-ps5-profiles).

If Orbit Play offers **Set up Remote Play** or **Enable Remote Play**, complete
the reviewed [account setup flow](account-setup.md) before pairing. Profiles that
already have Remote Play ready do not need setup again.

On firmware 13.60, you can pair after initial setup without restarting the PS5.
Other firmware is untested; after account setup, restart the PS5 and reload the
jailbreak and helper before pairing. After restoring account settings, restart
the PS5 when the app asks, whatever the firmware.

If Orbit Play says to turn on **Enable Remote Play** under **Settings → System →
Remote Play**, do that on the PS5, then choose **Pair locally** again.

If pairing still fails, **export diagnostics** and report the exact error before
changing account settings again.

## Remote Play setup is interrupted or unavailable

If Orbit Play asks you to restore account settings, stop the stream and use
**Console setup → Profile & connection options → Restore account settings**.
Review the selected profile and follow [the recovery guide](account-setup.md#restore-account-settings).
Do not delete the profile or its backup as a troubleshooting step.

If the helper could not read all account settings, export diagnostics. That error
means setup stopped before changing them. If the app reports an incompatible
helper or a version mismatch, install the latest desktop app, stop the old helper
and start the included helper before retrying. See [the update steps](installation.md#update-the-app-and-helper-together).

Account setup does not remove parental restrictions or sign the profile into
PSN. For parental-control or game-access errors, record the exact message and
which profiles were logged in, then report the problem before making more account
changes.

## Switch PS5 profiles

1. Stop the current stream.
2. Log into the user you want on the PS5.
3. Choose **Console setup → Change console**, enter the same console address and
   find it again. Trust the computer if asked.
4. Check the displayed profile name. Pair that profile if it has not been paired
   before, then start playing.

Pairings are saved per console address and PS5 user. If the PS5 address changes,
find the new address and pair again. Orbit Play checks the active user before
connecting; it does not switch the PS5 user for you. Once the stream runs,
someone else can play on the PS5 with their own profile; see
[someone else playing on the PS5](playback-and-controls.md#someone-else-playing-on-the-ps5).

## The helper icon does not open

Choose **Start helper on PS5** in the desktop app first. The **Media** icon only
opens the running helper's page. After a reboot, load the jailbreak, open Payload
Manager or enable your ELF loader, then start the helper again from the app.
If the icon reports an error while the helper runs, record its exact text
and test whether the computer app can still find the helper.

## The old helper version is still running

Replacing or reinstalling the ELF does not stop the old process, and Orbit Play
checks for a running helper before sending another. When the app reports a
different helper version, the **Start helper on PS5** button becomes **Replace
helper on PS5**: choose it and confirm, then enter the new trust code.

- **Someone is streaming from this PS5:** a helper that trusts this computer
  doesn't stop during a stream or pairing. End that stream, or wait a minute
  after it stopped, and try again. A helper that doesn't trust this computer yet
  is stopped through Payload Manager, so check that nobody is streaming first.
- **Payload Manager isn't answering:** a helper from before 0.6.0 can only be
  stopped through Payload Manager. Stop the old helper in Payload Manager
  yourself, or fully restart the PS5 (**not Rest Mode**) and reload the
  jailbreak. Then choose **Start helper on PS5**.

Check the running app and helper versions under **Settings** on the main
menu. Follow [the update guide](installation.md#update-the-app-and-helper-together).

## Video works but controls do not

Click the player window to give it focus. Arrow keys navigate, Enter confirms
and Esc/Backspace goes back. Press F1 for [your current keys](playback-and-controls.md#keyboard-and-mouse).
If you changed keys under **Controls**, choose **Reset keys** there to go back
to the standard layout; for changed controller buttons, choose **Reset controller
buttons**. **Controls → Controller** shows whether your controller's presses
arrive at all. With mouse aiming on, click the video to capture
the mouse and press F2 to release it.

Connect a controller to the **computer**, before or during the stream. If it
disconnects, reconnect it: the player picks it up again within a second. If it
stops responding or leaves an input held, stop the stream, reconnect the
controller and start again. Report repeated input problems with diagnostics.

## The picture stutters or reconnect does not finish

Check that both devices and the helper are still awake and connected. Stop the
stream, lower the bitrate or resolution in **Playback**, save and try again. If
you chose HEVC, try H.264; if the picture shows glitches, try turning off
**Use hardware video decoding**. Press F in the player to see which decoder is
in use and the packet loss; packet loss that stays above zero means the network
drops part of the stream, so lower the bitrate.
Reconnect can make up to three attempts when enabled, but cannot start a stopped
helper or wake the console. If it does not retry or restore the stream, connect
manually and export diagnostics.

## Play away from home does not connect

- **"Your PS5 isn’t online for play away from home."** The PS5 is off, in Rest
  Mode, offline, or its helper isn't running. Someone at home must load the
  jailbreak and start the helper. With **Start the helper by itself on the PS5**
  turned on at home, Payload Manager starts it whenever the jailbreak loads.
- **"Orbit Link sees your PS5 but could not connect to it directly."** The
  network you're on, or your home router, blocks direct connections. Try another
  network or a phone hotspot, or turn on UPnP on your home router.
- **"Orbit Link could not reach its server."** Check this computer's internet
  connection. With your own server, check its address.
- **It takes a while to connect.** On strict networks such as phone hotspots,
  finding a direct connection can take up to about a minute.
- **"Another program on this computer is using a Remote Play port."** Quit other
  Remote Play apps on your computer, then try again. Away from home, Orbit Play
  uses TCP 34179 and 9295 and UDP 9295, 9296, 9297 and 9302 on this computer.
- **"This computer is no longer in your PS5’s Orbit Link network."** At home,
  turn **Play away from home** on again in **Console setup**.
- **"That away code didn’t work."** Get a new code on the PS5 (**Play away from
  home → Get a code**) and enter it within 30 minutes; each code works once.
- **"The PS5 could not join Orbit Link."** The PS5 can't reach the Orbit Link
  server. Check that it is connected to the internet. If you use NanoDNS to
  block updates, set the PS5's DNS to `127.0.0.1`, not `127.0.0.2`; updates
  stay blocked.
- **Turn on fails at home.** The PS5 needs an internet connection to set up
  play away from home. With your own server, check its address and code.

See [play away from home](play-away-from-home.md) for what the PS5 needs.

## Forget saved connections

**Console setup → Profile & connection options → Forget saved connections**
clears the computer's saved connections, for every saved PS5, and asks each PS5
that answers at home to forget this computer. It also turns off play away from
home on this computer. You will need to trust and pair again. To remove just one
PS5, use **Remove** beside it under **Saved consoles** instead.
It does not restore PS5 account settings or erase PS5 saves. Use the separate
recovery flow for account changes; do not use forgetting as a routine update step.

## Export diagnostics

1. Open **Console setup → Profile & connection options**.
2. Choose **Export diagnostics** after the error. Save the JSON file.
3. Open **Report a bug** from the [project README](../README.md). Include your operating system and architecture,
   jailbreak/loader, controller connection, exact error and steps to reproduce.
4. Review the export, then attach it. App, helper and PS5 firmware versions are
   recorded in the export and shown under **Settings** on the main menu.

From 0.8.0 the export also holds what happened in earlier runs of the app and
the PS5 helper's own log, so a problem that happened before a restart still
shows up.

![Profile and connection options, opened, with Export diagnostics](../assets/screenshots/0.8.0/29-connection-options.jpg)

*Export diagnostics is in the opened connection options.*

Diagnostics omit addresses, names, account IDs, PINs and pairing keys. Still
review attachments before posting. Keep real trust codes, away codes, account data and
console-side account-settings backups private. Crop or redact personal details
from screenshots you attach to a public issue.
