This checklist gives a summary of all actions, with a link to the detailed guidelines.

[[1.1 Initiate or receive request to transfer|1. Pre-transfer#1-initiate-or-receive-request-to-transfer]]
- Can be initiated by producer or archivist.

[[1.2 Accept or reject request|1. Pre-transfer#2-accept-or-reject-request]]
- See [Transfer Validation Checklist](https://github.com/SFU-Archives/digital-transfer/blob/master/downloads/digital-transfer-validation-checklist.pdf).

[[1.3 Determine transfer method|1. Pre-transfer#3-determine-transfer-method]]
- Use detachable `Deposit drive` if transfer is large (>3GB); otherwise SFU Vault.

[[1.4 Create Accession record|1. Pre-transfer#4-create-accession-record]]
- AIS [Archives module](https://github.com/SFU-Archives/ais-database/wiki) > Accessions.

[[1.5 Prepare deposit folder or drive|1. Pre-transfer#5-prepare-deposit-folder-or-drive]]
- Create a `Deposit folder` on SFU Vault or prepare / deliver an detachable `Deposit drive`.

[[1.6 Send authorization notice|1. Pre-transfer#6-send-authorization-notice]]
- Include `Accession number` and link to `Deposit folder` on SFU Vault (if applicable).

[[2.1 Create a project folder|2. Transfer#1-create-a-project-folder]]
- Include a sub-folder for `reports`.

[[2.2 Advise on creation of transfer package|2. Transfer#2-advise-on-creation-of-transfer-package]]
- See support documentation for DART (forthcoming).

[[2.3 Receive notice of deposit|2. Transfer#3-receive-notice-of-deposit]]
- SFU Vault will send notification of activity on the `Deposit folder`.

[[2.4 Copy transfer package to project folder|2. Transfer#4-copy-transfer-package-to-project-folder]]
- If using [rsync] for copying from `Deposit drive`:
```
rsync --archive --verbose --checksum /path/to/source/ /path/to/destination/
```

[[3.1 Scan for viruses|3. Validation#1-scan-for-viruses]]
- Run ClamAV in Terminal window; update virus definitions before running scan (`freshclam`)

```
clamscan -ri --log=/path/to/log-file.txt /path/to/target/folder
```

[[3.2 Validate Bag|3. Validation#2-validate-bag]]
- Use DART > `Jobs > Validate a Bag`

[[3.3 Document directory structure|3. Validation#3-document-directory-structure]]
- Run Tree in Terminal window

```
tree -d --charset=unicode > /path/to/tree.txt /path/to/transfer/folder
```

[[3.4 Analyze files|3. Validation#4-analyze-files]]
- Run Brunnhilde in Terminal window.

```
brunnhilde.py -nz /path/to/transfer/folder /path/to/output/folder
```

[[3.5 Create analysis reports|3. Validation#5-create-analysis-reports]]
- Upload Brunnhilde data to the AIS Digital Transfer Tool to generate reports.

[[3.6 Accept or reject the transfer|3. Validation#6-accept-or-reject-the-transfer]]
- See [Transfer Validation Checklist](https://github.com/SFU-Archives/digital-transfer/blob/master/downloads/digital-transfer-validation-checklist.pdf)

[[3.7 Upload Bag data to the AIS Accession record|3. Validation#7-upload-bag-data-to-the-ais-accession-record]]
- AIS script from the Accessions table.

[[4.1 Upload Transfer package to staging server|4. Ingest#1-upload-transfer-package-to-staging-server]]
- Use `scp` to copy validated `Transfer package` to the Archives' bastion host.

[[4.2 Determine whether restrictions apply|4. Ingest#2-determine-whether-restrictions-apply]]
- If in doubt, assume transfers includes restricted information.

[[4.3 Ingest Transfer package to Archivematica|4. Ingest#3-ingest-transfer-package-to-archivematica]]

[[4.4 Register Backlog AIP in the AIS|4. Ingest#4-register-backlog-aip-in-the-ais]]
- Copy entry from Archivematica Dashbord for import to AIS.

[[5.1 Send Completion notice to producer|5. Completion#1-send-completion-notice-to-producer]]

[[5.2 Delete transitory copies of the Transfer package|5. Completion#2-delete-transitory-copies-of-the-transfer-package]]

[[5.3 Update the Accession record|5. Completion#3-update-the-accession-record]]

[[5.4 File documentation on the Collection file|5. Completion#4-file-documentation-on-the-collection-file]]

`Last updated: Jan 18, 2024`
