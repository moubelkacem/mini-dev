# MiniDev Privacy Policy

- **Effective date:** December 16, 2026
- **Applies to:** MiniDev 0.1.0 and later for Windows
- **Project:** <https://github.com/moubelkacem/mini-dev>

MiniDev is a free desktop app for reading and editing Markdown, YAML, JSON and HTML files on your own computer. It is built to work offline and to keep your files private.

## Summary

- MiniDev does **not** collect, store or send any personal data to the developer or to anyone else.
- There are **no accounts, ads, analytics, telemetry or crash reports** in the app.
- Your documents stay on your computer. MiniDev only reads and writes the files you choose.

## Information stored on your computer

MiniDev keeps a small amount of information on your PC so it can work. It never leaves your device:

| What | Why | Where | How to remove it |
| --- | --- | --- | --- |
| Up to 10 recently opened file paths | The Home screen and sidebar lists | The app's data folder (`%APPDATA%\dev.moubelkacem.markdownviewer`) | Home → **Clear list**, or remove entries one by one |
| Display settings (theme, text size, sidebar, preferences) | To remember your choices | The app's WebView2 data folder (`%LOCALAPPDATA%\dev.moubelkacem.markdownviewer`) | Change them in Settings |

Both folders are deleted when you uninstall the Microsoft Store version. For the downloadable installer, tick **Delete the application data** in the uninstaller to remove them.

**Clipboard:** MiniDev reads or writes your clipboard only when you choose **Cut**, **Copy** or **Paste**. Clipboard contents are not stored or sent anywhere.

## When MiniDev connects to the internet

MiniDev works fully offline. It connects to the internet only in these cases, each started by you:

- **Images from the internet** (off by default). If you turn on *Settings → Load images from the internet*, images that a document links to on websites are downloaded when the document is shown. Like any web request, this lets those websites see your IP address and that the image was requested. Images are requested without a referrer.
- **Links.** Clicking a web or e-mail link in a document opens it in your default browser or e-mail app. Those apps and websites apply their own privacy policies.
- **Open in browser.** For HTML documents, this opens the saved file in your default browser, where the browser's rules apply. Inside MiniDev, scripts in HTML files never run, and pages cannot contact the internet except for images, when you allowed them.
- **Donate.** The Donate button opens PayPal in your browser. Donations are optional, handled entirely by PayPal under [PayPal's privacy statement](https://www.paypal.com/myaccount/privacy/privacyhub), and do not change anything in the app. The developer receives only the information PayPal shares with a payee.

## Third parties

- **Microsoft Store.** If you install MiniDev from the Microsoft Store, Microsoft handles installation, updates and any store statistics under the [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement). The developer may see the aggregated, anonymous statistics that Microsoft provides to app publishers.
- **Microsoft Edge WebView2.** MiniDev displays documents with the WebView2 component that is part of Windows. If it is missing, the installer downloads it from Microsoft. WebView2 is covered by Microsoft's privacy terms. MiniDev turns off WebView2's developer tools and remote debugging.
- **Open-source components.** MiniDev includes open-source libraries (listed in *Settings → Third-party notices*). They run inside the app and do not send data anywhere.

## Children

MiniDev collects no information from anyone, including children under 13 (or the equivalent minimum age in your country).

## Security

All file access is checked by the app: it can only open files you chose (through the Open dialog, drag and drop, Windows "Open with", or links you click), and it saves files in a crash-safe way. See the project's documentation for details.

## Changes to this policy

If this policy changes, the new version will be published in the project repository with a new effective date, and the app's built-in copy will be updated in the next release.

## Contact

Questions or requests about privacy: open an issue at <https://github.com/moubelkacem/mini-dev/issues>.
