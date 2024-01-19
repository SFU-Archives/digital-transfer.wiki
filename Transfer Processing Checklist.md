Use this checklist when the Archives receives a digital transfer. 

### Create a Project folder on your local machine
- The `Project folder` should include a sub-folder for `Reports`.

### Make a working copy of the Transfer package
- Download a copy from the `Deposit folder` on SFU Vault transfer to your `Project folder`.
- Transfers on detachable devices: copy `Transfer folder` from the `Deposit drive` to your `Project folder`.
- If the `Transfer package` is too large for your desktop, attach the `Deposit drive` to your machine and run the analysis tools directly on the drive contents.
- Use TeraCopy or [rsync](https://github.com/SFU-Archives/digital-repository-utilities/wiki/rsync) when copying from drives.

```
rsync --archive --verbose --checksum /path/to/source/ /path/to/destination/
```

### Run ClamAV virus scan
- Update the virus database definitions (`freshclam`) before running the virus scan.

```
clamscan -ri --log=/path/to/log-file.txt /path/to/target/folder
```

### Validate the Transfer folder as a bag
- If the transfer was packaged as a `Bag` (e.g. using SFU MoveIt or DART), use DART to validate the package.
- In DART select `Jobs` > `Validate a Bag`.

### Run Tree to capture directory structure
```
tree -d --charset=unicode > /path/to/tree.txt /path/to/transfer/folder
```

### Run Brunnhilde to analysis transfer contents
```
brunnhilde.py -nz /path/to/transfer/folder /path/to/output/folder
```
- The `output folder` you specify should NOT already exist: Brunnhilde will create it.
- e.g. use `/ProjectFolder/brunnhilde` and let the app create the `brunnhile` folder for the output.

### Upload Brunnhilde data to the AIS
- Open the AIS **Digital Transfer Tool** module.
- [AIS documentation here](https://github.com/SFU-Archives/ais-database/wiki) (forthcoming).

### Output reports from AIS

`Last updated: Jan 18, 2024`
