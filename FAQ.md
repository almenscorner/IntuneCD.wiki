## Frequently Asked Questions

#### Q: I get a "codec can't encode character " when running the backup.
**A:** This can happen on Windows when a script contains a BOM-char or a configurations has en emoji in the name for example. To work around this, set the following system environment variable in Windows: `PYTHONUTF8=1` 

***