# raPId documentation

raPId is a C++ Raspberry Pi racing dashboard, Windows telemetry companion and
MoTeC-compatible recorder.

## Use and install

- [Get started: flash, configure and demo](Get-Started)
- [AC1 / Content Manager demo guide](AC1-Demo-Guide)
- [Windows companion](Windows-Companion)
- [Portable setup](Portable-Setup)
- [Pi operations and recovery](Operations)
- [Qt touchscreen](Qt-Display)
- [Authenticated telemetry v4](Telemetry-v4)

## Develop and resume

- [Resume work](Resume-Work): current implementation, device state and next tasks.
- [Architecture](Architecture)
- [Testing](Testing) and [validation status](Validation-Status)
- [Wiki information audit](Wiki-Audit): corrections and remaining evidence gaps.
- [Development log](Development-Log): dated work and verification.
- [Historical development log](Development-History): earlier migration records.
- [Documentation workflow](Documentation-Workflow): keeping code, wiki and handoffs aligned.

The wiki is the canonical home for guides and development logs. The source
repository pins this wiki as the `wiki/` Git submodule. Clone everything with:

```sh
git clone --recurse-submodules https://github.com/2thgun/rapid.git
```

For an existing clone:

```sh
git submodule update --init --recursive
```

Read `HANDOFF.md` in the source repository before changing anything. Private keys,
device passwords, recordings and old local backups are not part of the wiki.
