Use this checklist when the Archives receives a digital transfer.

1. **Create a Project folder on your local machine**
   - The `Project folder` should include a sub-folder for `Reports`.

1. **Make a working copy of the Transfer package**
   - SFU Vault transfer: Download the `Transfer package` from the `Deposit folder` on SFU Vault to the `Project folder`.
   - Detachable drive transfer: use TeraCopy or [rsync] to copy the `Transfer folder` from the `Deposit drive` to the `Project folder`.
   - rsync command:
   ```
   rsync --archive --verbose --checksum /path/to/source/ /path/to/destination/
   ```
   - If the `Transfer package` is too large for your desktop, attached the `Deposit drive` and run the analysis tools directly on the drive contents.

1. Run ClamAV virus scan

1. Run Tree to capture directory structure

1. Run Brunnhilde to analysis transfer contents

1. Upload Brunnhilde data to the AIS Digital Transfer Tool

1. Output reports from AIS Digital Transfer Tool

`Last updated: Jan 18, 2024`
