This checklist gives a summary of all actions, with a link to the detailed guidelines.

| Action | Command / note |
|---|---|
| 1.1 Initiate or receive request to transfer | Can be initiated by producer or archivist |
| 1.2 Accept or reject request | See Transfer Validation Checklist |
| 1.3 Determine transfer method | SFU Vault or detachable drive for large transfers (>3GB) |
| 1.4 Create Accession record | AIS > Accession |
| 1.5 Prepare deposit folder or drive |  |
| 1.6 Send authorization notice |  |
| 2.1 Create a project folder | Include a sub-folder for `reports` |
| 2.2 Advise on creation of transfer package |  |
| 2.3 Receive notice of deposit |  |
| 2.4 Copy transfer package to project folder | ```rsync --archive --verbose --checksum /path/to/source/ /path/to/destination/``` |
| 3.1 Scan for viruses: run ClamAV | `freshclam` (update virus definitions); `clamscan -ri --log=/path/to/log-file.txt /path/to/target/folder` |
| 3.2 Validate Bag: DART | DART > Jobs > Validate a Bag |
| 3.3 Document directory structure: run Tree | `tree -d --charset=unicode > /path/to/tree.txt /path/to/transfer/folder` |
| 3.4 Analyze files: run Brunnhilde | `brunnhilde.py -nz /path/to/transfer/folder /path/to/output/folder` |
| 3.5 Create analysis reports: AIS Digital Transfer Tool | AIS > Digital Transfer Tool |
| 3.6 Accept or reject the transfer | See Transfer Validation Checklist |
| 3.7 Upload Bag data to the AIS Accession record |  |
| 4.1 Upload Transfer package to staging server |  |
| 4.2 Determine whether restrictions apply |  |
| 4.3 Ingest Transfer package to Archivematica | Use processing config |
| 4.4 Register Backlog AIP in the AIS | Copy entry from Archivematica |
| 5.1 Send Completion notice to producer | Generate from Accession record |
| 5.2 Delete transitory copies of the Transfer package |  |
| 5.3 Update the Accession record |  |
| 5.4 File documentation on the Collection file |

`Last updated: Jan 18, 2024`
