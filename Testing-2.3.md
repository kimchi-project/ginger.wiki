<style>
    blocker {
    background-color: rgb    ;
}
    minor {
    background-color: rgb    ;
}
    pass {
    background-color: rgb    ;
}
</style>

2.3 Release Text Matrix
=======================
Please, make sure to test on different browsers and also on mobile ones    

| Item                          | RHEL 7.2 | Fedora 24 | Ubuntu 16.04 | openSUSE 42.1 LEAP | CentOS 7 |
| ----------------------------- |:--------:|:---------:|:------------:|:-------------:|:--------:|
|         **Build/Install**         |
| autogen                       |      | OK |              |           | OK |
| make                          |      | OK |              |           | OK |
| make check                    |      |[#388](https://github.com/kimchi-project/ginger/issues/388)|              |           | [#388](https://github.com/kimchi-project/ginger/issues/388) |
| make rpm / make deb           |      |[#391](https://github.com/kimchi-project/ginger/issues/391)|              |           | OK |
| rpm / deb install             |      | OK |              |           | OK |
| rpm / deb uninstall           |      | OK |              |           | OK |
| autogen from dist tarball     |      | OK |              |           | OK |
| make from dist tarball        |      | OK |              |           | OK |
| make check from dist tarball  |      |[#388](https://github.com/kimchi-project/ginger/issues/388)|              |           | [#388](https://github.com/kimchi-project/ginger/issues/388) |
| make rpm from dist tarball    |      |[#392](https://github.com/kimchi-project/ginger/issues/392)|              |           | OK |
| service wokd start            |      |      |              |           | OK |
| **Network Tab** | **RHEL 7.2** | **Fedora 24** | **Ubuntu 16.04** | **openSUSE 42.1 LEAP** | **CentOS 7** |
| Global Network Configuration: Edit gateway       |      |      |              |           |    |
| Global Network Configuration: Add new DNS server |      |      |              |           |    |
| Global Network Configuration: Edit DNS server    |      |      |              |           |    |
| Global Network Configuration: Delete DNS server  |      |      |              |           |    |
| Network Configuration: View interfaces    |      |      |              |           |    |
| Network Configuration: Filter interfaces  |      |      |              |           |    |
| Network Configuration: Add BOND interface |      |      |              |           |    |
| Network Configuration: Add VLAN interface |      |      |              |           |    |
| Network Configuration: Edit interface settings |      |      |              |           |    |
| Network Configuration: Bring interface up      |      |      |              |           |    |
| Network Configuration: Bring interface down    |      |      |              |           |    |
| Network Configuration: Delete interface        |      |      |              |           |    |
| Network Configuration: Restart interface       |      |      |              |           |    |
| **Storage Tab** | **RHEL 7.2** | **Fedora 24** | **Ubuntu 16.04** | **openSUSE 42.1 LEAP** | **CentOS 7** |
| Volume Group: Details       |      |      |              |           |    |
| Volume Group: Add VG        |      |      |              |           |    |
| Volume Group: Resize VG     |      |      |              |           |    |
| Volume Group: Delete VG     |      |      |              |           |    |
| File Systems: Info          |      |      |              |           |    |
| File Systems: Mount         |      |      |              |           |    |
| File Systems: Unmount       |      |      |              |           |    |
| Swap Devices: Info          |      |      |              |           |    |
| Swap Devices: Add           |      |      |              |           |    |
| Swap Devices: Delete        |      |      |              |           |    |
| Storage Devices: Info       |      |      |              |           |    |
| SAN Adapters: Info          |      |      |              |           |    |
| iSCSI: Info                 |      |      |              |           |    |
| **System Services Tab** | **RHEL 7.2** | **Fedora 24** | **Ubuntu 16.04** | **openSUSE 42.1 LEAP** | **CentOS 7** |
| System Services: Details    |      |      |              |           |    |
| System Services: Start      |      |      |              |           |    |
| System Services: Stop       |      |      |              |           |    |
| System Services: Restart    |      |      |              |           |    |
| System Services: Autostart  |      |      |              |           |    |
| System Services: Autostart  |      |      |              |           |    |
| System Modules: Details     |      |      |              |           |    |
| System Modules: Load Modules |      |      |              |           |    |
| System Modules: Unload      |      |      |              |           |    |
| **Administration Tab** | **RHEL 7.2** | **Fedora 24** | **Ubuntu 16.04** | **openSUSE 42.1 LEAP** | **CentOS 7** |
| Audit Rules: Details     |      |      |              |           |    |
| Audit Rules: Load        |      |      |              |           |    |
| Audit Rules: Unload      |      |      |              |           |    |
| Audit Rules: Persist     |      |      |              |           |    |
| Audit Rules: Unpersist   |      |      |              |           |    |
| Configuration Backup: Generate Default Backup     |      |      |              |           |    |
| Configuration Backup: Generate Custom Backup     |      |      |              |           |    |
| Configuration Backup: Paths     |      |      |              |           |    |
| Configuration Backup: Download     |      |      |              |           |    |
| Configuration Backup: Remove     |      |      |              |           |    |
| User Management: Add User        |      |      |              |           |    |
| User Management: Remove User     |      |      |              |           |    |
| User Management: Change Password |      |      |              |           |    |
| **Server Tab** | **RHEL 7.2** | **Fedora 24** | **Ubuntu 16.04** | **openSUSE 42.1 LEAP** | **CentOS 7** |
| System Platform Management: Add Server |      |      |              |           |    |
| System Platform Management: Power On   |      |      |              |           |    |
| System Platform Management: Power Off  |      |      |              |           |    |
| System Platform Management: Update IPMI credentials |      |      |              |        |       |