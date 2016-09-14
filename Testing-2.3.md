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
| autogen                       |      | OK | OK |           | OK |
| make                          |      | OK | OK |           | OK |
| make check                    |      |[#388](https://github.com/kimchi-project/ginger/issues/388)| [#388](https://github.com/kimchi-project/ginger/issues/388) |           | [#388](https://github.com/kimchi-project/ginger/issues/388) |
| make rpm / make deb           |      |[#391](https://github.com/kimchi-project/ginger/issues/391)| OK |           | OK |
| rpm / deb install             |      | OK | OK |           | OK |
| rpm / deb uninstall           |      | OK | OK |           | OK |
| autogen from dist tarball     |      | OK | OK |           | OK |
| make from dist tarball        |      | OK | OK |           | OK |
| make check from dist tarball  |      |[#388](https://github.com/kimchi-project/ginger/issues/388)| [#388](https://github.com/kimchi-project/ginger/issues/388) |           | [#388](https://github.com/kimchi-project/ginger/issues/388) |
| make rpm from dist tarball    |      |[#392](https://github.com/kimchi-project/ginger/issues/392)| OK |           | OK |
| service wokd start            |      | OK | OK |           | OK |
| **Network Tab** | **RHEL 7.2** | **Fedora 24** | **Ubuntu 16.04** | **openSUSE 42.1 LEAP** | **CentOS 7** |
| Global Network Configuration: Edit gateway       |      | OK | OK |    |    |
| Global Network Configuration: Add new DNS server |      | OK | OK |    |    |
| Global Network Configuration: Edit DNS server    |      | OK | OK |    |    |
| Global Network Configuration: Delete DNS server  |      | OK | OK |    |    |
| Network Configuration: View interfaces           |      | OK | OK |    |    |
| Network Configuration: Filter interfaces         |      | OK | OK |    |    |
| Network Configuration: Add BOND interface        |      |[#396] (https://github.com/kimchi-project/ginger/issues/396)| [#395] (https://github.com/kimchi-project/ginger/issues/395) |    |    |
| Network Configuration: Add VLAN interface        |      | OK | [#395] (https://github.com/kimchi-project/ginger/issues/395) |    |    |
| Network Configuration: Edit interface settings   |      | OK | [#390] (https://github.com/kimchi-project/ginger/issues/390) |    |    |
| Network Configuration: Bring interface up        |      |[#397] (https://github.com/kimchi-project/ginger/issues/397)| [#393] (https://github.com/kimchi-project/ginger/issues/393) |    |    |
| Network Configuration: Bring interface down      |      | Depends on [#397] (https://github.com/kimchi-project/ginger/issues/397)| [#393] (https://github.com/kimchi-project/ginger/issues/393) |    |    |
| Network Configuration: Delete interface          |      | OK | [#394] (https://github.com/kimchi-project/ginger/issues/394) |    |    |
| Network Configuration: Restart interface         |      |Depends on [#397] (https://github.com/kimchi-project/ginger/issues/397)| [#393] (https://github.com/kimchi-project/ginger/issues/393) |    |    |
| **Storage Tab** | **RHEL 7.2** | **Fedora 24** | **Ubuntu 16.04** | **openSUSE 42.1 LEAP** | **CentOS 7** |
| Volume Group: Details       |      | OK | OK |           |    |
| Volume Group: Add VG        |      |[#398] (https://github.com/kimchi-project/ginger/issues/398)|[#398] (https://github.com/kimchi-project/ginger/issues/398)|           |    |
| Volume Group: Resize VG     |      |Depends on [#398] (https://github.com/kimchi-project/ginger/issues/398)|[#398] (https://github.com/kimchi-project/ginger/issues/398)|           |    |
| Volume Group: Delete VG     |      |Depends on [#398] (https://github.com/kimchi-project/ginger/issues/398)|              |           |    |
| File Systems: Info          |      | OK | OK |           |    |
| File Systems: Mount         |      |      |              |           |    |
| File Systems: Unmount       |      |      |              |           |    |
| Swap Devices: Info          |      | OK |  OK |           |    |
| Swap Devices: Add           |      |      |              |           |    |
| Swap Devices: Delete        |      |      |              |           |    |
| Storage Devices: Info       |      |[#399] (https://github.com/kimchi-project/ginger/issues/399)|[#399] (https://github.com/kimchi-project/ginger/issues/399)|           |    |
| SAN Adapters: Info          |      | OK | OK |           |    |
| iSCSI: Info                 |      |[#400] (https://github.com/kimchi-project/ginger/issues/400)|[#400] (https://github.com/kimchi-project/ginger/issues/400)|           |    |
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