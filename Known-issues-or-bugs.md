### [ZH_CN: 已知问题和漏洞](https://github.com/ElderDrivers/EdXposed/wiki/%E5%B7%B2%E7%9F%A5%E9%97%AE%E9%A2%98%E5%92%8C%E6%BC%8F%E6%B4%9E)

## Unsolved / Provisional solved

- [ ] May not be compatible with all ART devices.
- [ ] (Provisional solved, Use Magisk SEPolicy API to enable needed SELinux policies) File access services are not implemented yet
- [ ] (Provisional solved, [#386](https://github.com/ElderDrivers/EdXposed/issues/386)) SafetyNet and some app tripped EdXposed

## Fixed / Solved

- [x] (Solved) ~~Wait for Magisk sepolicy update~~
- [x] (Solved, not framework problem, solved by modules itself) ~~Some module cannot hook app, such as WeXposed~~
- [x] (Fixed, use EdXposed Manager v4.5.2 and newer) ~~Dynamic modules not work, caused by SELinux~~