# User Guide (Online Edition) [English]

> Network Sketcher Online provides browser-based access to the design engine.
> A small Python web service hosts the engine, and you edit and export from any modern browser.
> The service has no user authentication, so running it on `localhost` (the default) is recommended.

For overview, features, requirements, and installation, see the
[README - Network Sketcher Online](https://github.com/cisco-open/network-sketcher#network-sketcher-online).
This page covers everything you need once the server is running.

## Using the Web UI

Click the <kbd>?</kbd> icons on the web page to view contextual help for each section and feature.
For features not covered in this User Guide, please refer to the [User Guide (Offline)](https://github.com/cisco-open/network-sketcher/wiki/User_Guide(Offline_Edition)%5BEN%5D).



[Demo video](https://github.com/user-attachments/assets/d376af22-e100-4647-83aa-e28cd7efefd8)





## Reference PDF

### [NS_Online_User_Guide_312_en.pdf](https://github.com/user-attachments/files/27783642/NS_Online_User_Guide_312_en.pdf)

## Server Management Scripts

| Script | Description |
| --- | --- |
| `python3 start_ns_online.py` | Start `ns_web_start.py` as a background process. Any already-running instance (including those started manually) is stopped first. Output is logged to `logs/server.log`. |
| `python3 stop_ns_online.py` | Stop all running `ns_web_start.py` processes, including those started outside of this script. |

Both scripts work on Windows, Mac OS, and Linux.

## External Communication

| Source | Target | Protocol |
| --- | --- | --- |
| Client PC | NS Online | HTTPS |
| Client PC | Configured LLM | HTTPS |

## Security

Network Sketcher Online has no user authentication or access control. Run it on `localhost` (the default) and use it from the same PC. If you change `host` in `ns_web_config.json` to `0.0.0.0` or a specific IP address, anyone who can reach the server can upload files, run commands, and view or change the master files of active sessions. Do this only on a trusted, isolated network and at your own risk.

## Third-Party Libraries (Online)

Network Sketcher Online includes the following third-party JavaScript libraries for in-browser file preview. These are bundled in `network-sketcher_online/static/` and require no additional installation.

| Library | Version | License | Purpose |
| --- | --- | --- | --- |
| [PptxViewJS](https://github.com/gptsci/pptxviewjs) | 1.1.0 | MIT | PowerPoint (.pptx) in-browser preview |
| [Chart.js](https://www.chartjs.org/) | 4.4.8 | MIT | Chart rendering (PptxViewJS dependency) |
| [JSZip](https://stuk.github.io/jszip/) | 3.10.1 | MIT or GPLv3 | ZIP / Office file parsing |
| [SheetJS (xlsx)](https://sheetjs.com/) | 1.15.0 | Apache-2.0 | Excel (.xlsx) in-browser preview |
