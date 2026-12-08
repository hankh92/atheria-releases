# Atheria Studio releases

Builds of Atheria Studio and their update feeds. This repository holds no source.

- `tester.json` and `tester.json.minisig`: the tester channel's update feed and its minisign signature. The apps read
  them from this branch and take a feed only when its signature checks with the key built into them.
- The packages are the assets of each release `build-N`.
- `manual/`: the user manual for Windows and Android (`manual/index.html` with its pictures in `manual/img/`).
