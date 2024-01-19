Use this checklist when the Archives receives a digital transfer.

### Create a Project folder on your local machine
- The `Project folder` should include a sub-folder for `Reports`.

### Make a working copy of the Transfer package
- Download a copy from the `Deposit folder` on SFU Vault transfer to your `Project folder`.
- Transfers on detachable devices: copy `Transfer folder` from the `Deposit drive` to your `Project folder`.
- If the `Transfer package` is too large for your desktop, attach the `Deposit drive` to your machine and run the analysis tools directly on the drive contents.
- Use TeraCopy or [rsync](https://github.com/SFU-Archives/digital-repository-utilities/wiki/rsync) when copying.

```
rsync --archive --verbose --checksum /path/to/source/ /path/to/destination/
```


### Run ClamAV virus scan

### Run Tree to capture directory structure

### Run Brunnhilde to analysis transfer contents

### Upload Brunnhilde data to the AIS Digital Transfer Tool

### Output reports from AIS Digital Transfer Tool

`Last updated: Jan 18, 2024`
