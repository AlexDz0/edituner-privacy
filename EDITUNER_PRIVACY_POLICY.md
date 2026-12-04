# EdiTuner Privacy Policy

**Last updated 4 December 2026**

This policy covers EdiTuner 1.6.0 and 1.7.0. Where a feature behaves differently, the version is stated below.

This policy explains how EdiTuner, a Windows app for controlling compatible Bluetooth speakers and analysing audio, handles information. EdiTuner is published by Alexandre Dzodzuashvili.

## Audio and microphone

The Real-time Monitor can analyse audio playing through a Windows output or audio from an input you select, such as a microphone. EdiTuner processes the audio on your PC to display levels and the frequency spectrum. The app does not save raw audio recordings or send audio to the publisher or to a cloud service.

- **1.6.0:** Opening the Monitor page can resume analysis of the saved source, including a microphone. Use **Stop analysis** or choose a playback output to stop using the input.
- **1.7.0:** EdiTuner asks for approval the first time you use a microphone or other audio input. Choosing **Allow** can start analysis immediately while the Monitor is visible and the input you approved is still selected. Choose **Cancel** to dismiss the request without starting. EdiTuner stops an active input session when you leave Monitor, minimize the window, or hide it in the tray. Use **Start analysis** to start a new session after returning to Monitor. EdiTuner remembers your approval locally. **Reset all settings** clears it.

Windows microphone permissions apply in both versions. **Stop analysis** ends a running session, and selecting a playback output lets you monitor Windows sound without using a microphone.

If you export a spectrum snapshot, EdiTuner saves the chart or frequency data to the location you choose. This export contains analysis results rather than the original audio.

## Auto EQ and app-aware profiles

Auto EQ is optional and is off by default for a fresh installation.

- **1.6.0:** Auto EQ uses information Windows provides about what is playing, such as the player, media type and genre. It can also check which app is in the foreground or full screen to choose a preset.
- **1.7.0:** **Auto (experimental)** analyses the sound going to the default Windows playback device in memory and uses its frequency levels to adjust the equalizer. It can run while EdiTuner is minimized or in the tray. When upgrading from 1.6.0, EdiTuner asks you to approve playback analysis before it can enable this mode. It saves that choice locally. To stop the analysis, choose a different EQ preset. **Reset all settings** turns Auto EQ off and clears its approval. EdiTuner discards the raw audio after processing. It keeps the resulting EQ settings locally and applies them to the selected EQ destination, such as the speaker or Equalizer APO.

If you enable app-aware profiles, EdiTuner compares running process names with the app names in the rules you saved and applies the matching sound profile. It can show names of apps with open windows when you add a rule. The full process list stays in memory. A local diagnostic log may record a matched process name and the profile it activated.

## Speaker control and saved preferences

EdiTuner uses Bluetooth to find and control the speaker you select. It can read device information such as the speaker name, Bluetooth identifier or address, firmware version, and supported settings. It exchanges control messages with the selected speaker to read or change settings such as volume, sound mode, and equalisation.

EdiTuner stores preferences, saved profiles, and selected device and audio source information locally so it can remember your setup. It requires no EdiTuner account. The app does not send this information to the publisher and does not include advertising or usage analytics.

For the volume overlay, EdiTuner checks which display has the active window and where Windows panels such as Notification Centre are positioned. This is used to place the overlay on screen.

## Diagnostic logs and exports

EdiTuner writes diagnostic logs to help troubleshoot connection and audio problems. Logs may contain device or audio endpoint names and identifiers, timestamps, error details, and Bluetooth command and response data, depending on the logging level. Logs are local text files. EdiTuner checks for logs older than 14 days when it starts and removes them where possible.

You can open the data and log folders from **Settings** to view the files. Close EdiTuner before deleting its local files. Deleting settings or profiles may remove saved preferences, and any copies you exported remain in the locations where you saved them. Exported logs and profiles may contain device information. Review them before sharing.

## Microsoft Store and this policy page

Microsoft handles Microsoft Store downloads, trials, purchases, and payment details under its own [Privacy Statement](https://privacy.microsoft.com/privacystatement). EdiTuner does not collect payment card details.

GitHub hosts this policy. GitHub processes information about visits as described in the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Your choices and rights

You can control Bluetooth and microphone access through Windows settings and manage your local files as described above. The publisher does not receive your local app data and cannot access or delete it on your behalf. If you have a question about information Microsoft or GitHub handles, use the contact options in the relevant privacy statement above. You can also lodge a complaint with your local data protection authority where applicable.

We will update this policy when EdiTuner's data handling changes and revise the date above.
