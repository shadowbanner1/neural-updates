## Storage warnings and Notion import • Build 12

- Attachment panels and Workspace settings now warn at 75%, 90%, 95% and full capacity. Shared storage uses current upload space, which can be lower than the remaining file quota.
- In local mode choose **Pages → Backup & restore → Import from Notion**. Select a Notion **Markdown & CSV** ZIP exported with subpages and files. Review the counts, page titles and warnings before choosing **Create local Notion copy**.
- The copy stays on this device, unencrypted and separate from cloud sync. Return to the original workspace at any time. Reopen the last import from the same panel and keep a separate encrypted backup.
- CSV rows become pages with text properties. Check unresolved references and formatting. Permissions, comments, timestamps, formulas and views are not recreated. Keep your original export.
- The desktop plugin was tested with an isolated Codex client and synthetic notes. ChatGPT requires a compatible connected client.

Back up your work and wait for **Synced** before signing out. On Android choose **Workspace settings → Check for updates → Update app**. You can also import the signed file below. This update includes no workspace configuration.

SHA-256 of neural.update

`ad033220454a9bd7fd5fc7361201bbac77fd2f0839067451953a8ce0f8dcfe6e`

[Download signed Build 12 interface update](https://raw.githubusercontent.com/shadowbanner1/neural-updates/bd9e99607df019eb1c216952bc5a07acd6b679b3/neural.update)
