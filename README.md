<div align="center">
  <h3 align="center">utils</h3>

  <p align="center">
    Small macOS deployment + maintenance helpers
    <br />
    <br />
    <a href="https://www.gnu.org/software/bash/manual"><img alt="Shell" src="https://img.shields.io/badge/Shell-000?logo=gnubash&logoColor=white"></a>
  </p>
</div>

## Deploy

#### [create-windows-install-usb.sh](deploy/create-windows-install-usb.sh)

Utility for creating a Windows bootable USB from a Windows installation ISO on a macOS host

Dependencies: brew, winlib, rsync *(installed automatically if not found)*

#### [macos-deploy-helper.zsh](deploy/macos-deploy-helper.zsh)

Commonly used macOS system configuration preferences

Dependencies: *none*

## Maintenance

#### [simclean](maintenance/simclean)

Utility for iOS Simulator disk usage analysis and cleanup

Dependencies: *none* (`jq` ships with macOS 15+)

## More Tools

- [brandonkthomas/Tinker](https://github.com/brandonkthomas/Tinker)
- [brandonkthomas/BulkFileOrganizer](https://github.com/brandonkthomas/BulkFileOrganizer)
