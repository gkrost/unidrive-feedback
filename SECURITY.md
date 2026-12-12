# Security policy

## Report a vulnerability privately

Please do not open a public issue for a security problem. Two ways reach us:

- GitHub's private vulnerability reporting: **Security** tab, then **Report a vulnerability**. The report and the discussion stay confidential until a fix is published.
- E-mail to unidrive@logic-arts.com. Do not put secrets in the mail. If you need to share sensitive details, say so and we arrange a way.

This policy covers the UniDrive apps for Windows: the app and the engine build that comes with it. The open-source command-line engine has its own policy and its own contact, in [its repository](https://github.com/gkrost/universal-drive-core/blob/main/SECURITY.md).

## Supported versions

The newest beta build. A fix ships in a later build.

## Especially welcome

- A way to get at the sign-in tokens of a cloud service, or at the keys that protect files: the vault that Windows Hello unlocks, and the keys of encrypted (X-TRA) files.
- A way to make UniDrive lose, damage or disclose files, including through the placeholders it shows in File Explorer.
- A way for another program on the PC to give commands to the engine through UniDrive.

## What to expect

UniDrive is maintained by one person. You get an answer as soon as possible, and a fix in a later build when the report confirms. Please give us reasonable time to ship that build before you publish details.
