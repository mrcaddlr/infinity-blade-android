# Infinity Blade Android

Repository for investigating and developing an Android port of the PC release of Infinity Blade.

## Inspect the PC archive

1. Open the **Actions** tab.
2. Select **Inspect Infinity Blade archive**.
3. Press **Run workflow**.
4. Paste the Google Drive share link into the input and start the run.
5. When it finishes, download the **infinity-blade-archive-inspection** artifact.

The workflow downloads the archive temporarily on a GitHub-hosted runner, records its type, size, SHA-256, and file listing, then deletes the downloaded archive before publishing the report. **The game archive itself is never uploaded to this repository or attached to the artifact.**

The Drive file must be shared as **Anyone with the link**. Very large files may still hit Google Drive download quotas or GitHub runner disk/time limits.

## Scope

This workflow is only an archive-inspection bridge. The intended Android porting/build workflow remains on-device. It does not claim that a Windows executable can be directly recompiled for Android.
