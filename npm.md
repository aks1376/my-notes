## Enable detailed installation logs

Displaying detailed information when installing packages run this command

```bash
npm config set loglevel verbose
```

### Check current setting

```bash
npm config get loglevel
```

### Restore default setting
```bash
npm config delete loglevel
```
## Download only package without installing it into your project

To download package run
```bash
npm pack <package-name>
```

Download a specific version
```bash
npm pack <package-name>@5.3.2
```

This downloads a `.tgz` file into your current directory

To extract it
```bash
tar -xzf <package-name>.tgz
```
