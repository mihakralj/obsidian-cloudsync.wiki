# CloudSync Plugin for Obsidian

CloudSync is an Obsidian plugin that leverages cloud object storage to maintain a synchronized copy of your vault in the cloud. By connecting to Azure Blob Storage, AWS S3, or Google Cloud Storage, the plugin enables three key capabilities: maintaining an always-current backup of your notes, seamlessly synchronizing your vault across multiple devices, and providing secure remote access to your notes when needed. Whether you're switching between devices, safeguarding your knowledge base, or accessing notes on the go, CloudSync handles the complexity of cloud synchronization while maintaining the security and integrity of your data.

## Table of Contents
- [[Installing CloudSync Plugin]]
  - [[Azure Blob Storage setup]]
  - [[AWS S3 Storage setup]]
  - [[GCP Cloud Storage setup]]
- [[How it works]]
- [[Security of data]]


## FAQ

**Q: Are my notes encrypted?**
A: The plugin uses transport encryption (TLS) and relies on cloud provider encryption at rest. Plugin is not encrypting files in local Obsidian Vault.

**Q: Where are my credentials stored?**
A: Credentials are stored locally in `data.json` in plugin directory of each Vault that has plugin installed.

**Q: Are my cloud credentials encrypted?**
A: Credentials in `data.json` are not encrypted, so user can find them and copy across different vaults.

**Q: What are the worst case scenarios?**
A: Leaked/exposed cloud credentials have no permissions beyond assigned storage account. The worst case scenarios:
- bad actor deletes all files from the storage account
- bad actor bloats the storage account with excessive data and causes financial damage
- bad actor uses leaked credentials to get access to synchronized files in storage account

**Q: Can the plugin developers access my data?**
A: No. The plugin connects directly to cloud storage. No data passes through third-party servers.
