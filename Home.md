## Releasing a new SDK version

For the tag name, we follow the format `v{major}.{minor}.{patch}`. For example:
```
v1.0.0
v1.2.3-rc
v1.2.3-beta
```

To create tags:
```bash
$ git checkout master
$ git pull
$ git tag v1.0.0
$ git push --tags
```