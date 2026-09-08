# Storage and Backups


Site metadata and snapshots use IndexedDB on the OpenStation origin, partitioned by installation/user. Working files use a per-site OPFS directory on the runtime origin, within the browser's storage partition. Each running site holds a Web Lock to prevent another tab from editing the same files.

New sites mount storage after installation. Existing sites mount storage before boot using Playground’s existing-files mode, which reconstructs runtime-owned SQLite integration without downloading a fresh WordPress tree or rerunning the setup recipe. Missing saved files stop startup with an error instead of silently reinstalling WordPress. Saved runtimes flush after PHP requests, explicit operations, periodic saves, and before a normal native-window close. Minimized windows keep running. Force teardown or closing the browser cannot await an asynchronous final save.

Browser storage can be cleared or evicted. Checkpoints in the same browser are not external backups. Download or explicitly back up anything important. Recess does not automatically upload or synchronize sites.

OpenStation's desktop file storage must be configured as private on the host, including its documented nginx deny rule where applicable. Recess uses the existing authenticated upload/download API; it does not put snapshots in the Media Library.
