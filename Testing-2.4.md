2.4 Release Text Matrix
=======================
Please, make sure to test on different browsers and also on mobile ones    

| Item                          | Fedora 25 | Ubuntu 16.10 | openSUSE 42.2 LEAP | CentOS 7 |
| ----------------------------- |:---------:|:------------:|:-------------:|:--------:|
|         **Build/Install**         |
| autogen                       | OK | OK | OK | OK |
| make                          | OK | OK | OK | OK |
| make check                    |[#388](https://github.com/kimchi-project/ginger/issues/388)| [#388](https://github.com/kimchi-project/ginger/issues/388) |   [#411](https://github.com/kimchi-project/ginger/issues/411) [#412](https://github.com/kimchi-project/ginger/issues/412)        | [#493](https://github.com/kimchi-project/ginger/issues/493) |
| make check without sudo       |    |    |    |   |
| make rpm / make deb           | OK | OK | OK | OK |
| rpm / deb install             | OK | OK | [#413](https://github.com/kimchi-project/ginger/issues/413) | OK |
| rpm / deb uninstall           | OK | OK | OK | OK |
| autogen from dist tarball     | OK | OK | OK | OK |
| make from dist tarball        | OK | OK | OK | OK |
| make check from dist tarball  |[#388](https://github.com/kimchi-project/ginger/issues/388)| [#388](https://github.com/kimchi-project/ginger/issues/388) | [#411](https://github.com/kimchi-project/ginger/issues/411) [#412](https://github.com/kimchi-project/ginger/issues/412) | [#493](https://github.com/kimchi-project/ginger/issues/493) |
| make rpm from dist tarball    | OK | OK | OK | OK |
| service wokd start            | OK | OK | OK | [#494](https://github.com/kimchi-project/ginger/issues/494) |
| **Network Tab** | | **Fedora 25** | **Ubuntu 16.10** | **openSUSE 42.2 LEAP** | **CentOS 7** |
| Global Network Configuration: Edit gateway       | OK | OK | OK | OK |
| Global Network Configuration: Add new DNS server | OK | [#370](https://github.com/kimchi-project/ginger/issues/370) | OK | OK |
| Global Network Configuration: Edit DNS server    | OK | [#370](https://github.com/kimchi-project/ginger/issues/370) | OK | OK |
| Global Network Configuration: Delete DNS server  | OK | OK | OK | OK |
| Network Configuration: View interfaces           | OK | OK | OK | OK |
| Network Configuration: Filter interfaces         | OK | OK | OK | OK |
| Network Configuration: Add BOND interface        | OK | [#395](https://github.com/kimchi-project/ginger/issues/395) | OK | OK |
| Network Configuration: Add VLAN interface        | OK | [#395](https://github.com/kimchi-project/ginger/issues/395) | OK | OK |
| Network Configuration: Edit interface settings   | OK | [#390](https://github.com/kimchi-project/ginger/issues/390) | OK | OK |
| Network Configuration: Bring interface up        | OK | OK | OK | OK |
| Network Configuration: Bring interface down      | OK | OK | OK | OK |
| Network Configuration: Delete interface          | OK | [#394](https://github.com/kimchi-project/ginger/issues/394) | OK | OK |
| Network Configuration: Restart interface         | OK | OK | OK | OK |
| **Storage Tab** | **Fedora 25** | **Ubuntu 16.10** | **openSUSE 42.2 LEAP** | **CentOS 7** |
| Volume Group: Details       | OK | OK | OK | OK |
| Volume Group: Add VG        | OK | OK | [#495](https://github.com/kimchi-project/ginger/issues/495)   |
| Volume Group: Extend VG     | OK | OK | OK | [#495](https://github.com/kimchi-project/ginger/issues/495) |
| Volume Group: Reduce VG     | OK | OK | OK | OK |
| Volume Group: Delete VG     | OK | OK | OK | OK |
| File Systems: Info          | OK | OK | OK | OK |
| File Systems: Mount local   | OK | [#503](https://github.com/kimchi-project/ginger/issues/503) | OK | OK |
| File Systems: Mount NFS     | OK |  |  OK | OK |
| File Systems: Unmount       | OK | OK | OK | OK |
| Swap Devices: Info          | OK |  OK | OK | OK |
| Swap Devices: Add           | OK |  OK | OK | [#496](https://github.com/kimchi-project/ginger/issues/496)
| Swap Devices: Delete        | OK |  OK | OK | OK |
| Storage Devices: Info       |[#501](https://github.com/kimchi-project/ginger/issues/501)| [#501](https://github.com/kimchi-project/ginger/issues/501) | [#501](https://github.com/kimchi-project/ginger/issues/501) |[#399](https://github.com/kimchi-project/ginger/issues/399) |
| Storage Devices: Create Partition  | OK  | Depends on [#501](https://github.com/kimchi-project/ginger/issues/501) |   | [#399](https://github.com/kimchi-project/ginger/issues/399)   |
| SAN Adapters: Info          | OK | OK | OK | OK |
| iSCSI: Info                 | OK | OK | [#400](https://github.com/kimchi-project/ginger/issues/400)|[#400](https://github.com/kimchi-project/ginger/issues/400)  |
| **System Services Tab** | **Fedora 25** | **Ubuntu 16.10** | **openSUSE 42.2 LEAP** | **CentOS 7** |
| System Services: Details    | OK | OK | OK | OK |
| System Services: Start      | OK | [#404](https://github.com/kimchi-project/ginger/issues/404) [#502](https://github.com/kimchi-project/ginger/issues/502) |Depends on [#414](https://github.com/kimchi-project/ginger/issues/414)| OK |
| System Services: Stop       | OK | [#404](https://github.com/kimchi-project/ginger/issues/404) [#502](https://github.com/kimchi-project/ginger/issues/502) | [#414](https://github.com/kimchi-project/ginger/issues/414) | OK |
| System Services: Restart    | OK | OK | [#404](https://github.com/kimchi-project/ginger/issues/404) | OK |
| System Services: Autostart  | OK | OK | OK | OK |
| System Modules: Details     | OK | OK | OK | OK |
| System Modules: Load Modules | OK | [#532](https://github.com/kimchi-project/ginger/issues/532) [#533](https://github.com/kimchi-project/ginger/issues/533) | OK  | OK |
| System Modules: Unload      | OK | OK | OK | OK |
| **Administration Tab** | **Fedora 25** | **Ubuntu 16.10** | **openSUSE 42.1 LEAP** | **CentOS 7** |
| Audit Rules: Details     | OK | (disabled) | OK  | OK |
| Audit Rules: Load        | View only mode | (disabled) | View only mode | View only mode |
| Audit Rules: Unload      | View only mode | (disabled) | View only mode | View only mode |
| Audit Rules: Persist     | View only mode | (disabled) | View only mode | View only mode |
| Audit Rules: Unpersist   | View only mode | (disabled) | View only mode | View only mode |
| Configuration Backup: Generate Default Backup    | OK | OK | OK | OK |
| Configuration Backup: Generate Custom Backup     | OK | OK | OK | OK |
| Configuration Backup: Paths      | OK | OK | OK | OK |
| Configuration Backup: Download   | OK | OK | OK | OK |
| Configuration Backup: Batch Delete | OK | OK | OK | OK |
| Power Options                    | OK | (disabled) | OK | OK |
| User Management: Add User        | OK | OK | OK | OK |
| User Management: Remove User     | OK | [#534](https://github.com/kimchi-project/ginger/issues/534) | OK | OK |
| User Management: Change Password | OK | OK | OK | OK |
| User Management: Refresh         |    | [#535](https://github.com/kimchi-project/ginger/issues/535) |    |    |
| **Server Tab** | **Fedora 25** | **Ubuntu 16.10** | **openSUSE 42.1 LEAP** | **CentOS 7** |
| System Platform Management: Add Server | (disabled) | (disabled) | [#408](https://github.com/kimchi-project/ginger/issues/408) [#409](https://github.com/kimchi-project/ginger/issues/409)  | [#408](https://github.com/kimchi-project/ginger/issues/408) [#409](https://github.com/kimchi-project/ginger/issues/409) |
| System Platform Management: Power On   | (disabled) | (disabled) | Depends on [#409](https://github.com/kimchi-project/ginger/issues/409)  | Depends on [#409](https://github.com/kimchi-project/ginger/issues/409)   |
| System Platform Management: Power Off  | (disabled) | (disabled) |  Depends on [#409](https://github.com/kimchi-project/ginger/issues/409)  | Depends on [#409](https://github.com/kimchi-project/ginger/issues/409)   |
| System Platform Management: Update IPMI credentials | (disabled) | (disabled) | Depends on [#409](https://github.com/kimchi-project/ginger/issues/409) | Depends on [#409](https://github.com/kimchi-project/ginger/issues/409)  |