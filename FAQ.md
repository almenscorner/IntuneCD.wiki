## Frequently Asked Questions

#### Q: I get a "codec can't encode character " when running the backup.
**A:** This can happen on Windows when a script contains a BOM-char or a configurations has en emoji in the name for example. To work around this, set the following system environment variable in Windows: `PYTHONUTF8=1` 

***

#### Q: Does IntuneCD support multi-tenancy?
**A:** You can target as many tenants as you want with IntuneCD. If you want to use the same App Registration, just make sure it's configured for multi-tenancy. You can then set up pipelines/actions for each tenant you want to update or back up. An example would be to have one repository that is the baseline which the downstream tenants checks out and compares against.

Another option is to setup [IntuneCD Monitor](https://github.com/almenscorner/intunecd-monitor) and manage all your tenants from there.

***

#### Q: I do not want IntuneCD to always install the latest version in my automated backup, can I lock the version I want to run until I'm ready to upgrade?
**A:** Yes, when running the `pip install` just add the version you want to always run, `pip install IntuneCD==x.x.x`.