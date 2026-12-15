# Sales Express - Windows installer releases

Installer releases only. The source lives in `SalesExpress-Windows`; this repository exists so the
Windows till can download an update through `se-push` /download, which reads the manifest at
https://se-push.salesexpress05.workers.dev/latest?app=com.salesexpress.windows

A release here must be one asset: `SalesExpress-Setup-<version>.exe`. The manifest's `url` points at
`https://github.com/salesexpress05-crypto/SalesExpress-Windows-Releases/releases/download/<tag>/SalesExpress-Setup-<version>.exe`,
and the acceptance is the three-line check in the push-worker repo's DEPLOYS.md: fetch the installer
through the URL the till calls, land it on disk, and match sha256 and size against the manifest.

This file exists because GitHub cannot tag an empty repository, and a release needs a tag.
