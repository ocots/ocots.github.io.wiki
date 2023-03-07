Connect to the VM
```bash
ssh dacota.irit.fr
```

Then, clone the repo.
```bash
git clone https://github.com/ocots/dacota.git
```

Copy all env files (these files are private) into associated directories.
```bash
scp backend_django/env ocots@dacota.irit.fr:dacota/backend_django
scp db/env ocots@dacota.irit.fr:dacota/db
scp ms-smith-python/env ocots@dacota.irit.fr:dacota/ms-smith-python
```


