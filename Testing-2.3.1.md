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

This table is copied from 2.3. Please, make sure that old issues are solved.


| Item                          | RHEL 7.2 Server | Fedora 24 | Ubuntu 16.04 | openSUSE 42.1 LEAP | CentOS 7 |
| ----------------------------- |:--------:|:---------:|:------------:|:-------------:|:--------:|
|         **Build/Install**         |
| autogen                       | OK | OK | OK | OK | OK |
| make                          | OK | OK | OK | OK | OK |
| make check                    | [#388](https://github.com/kimchi-project/ginger/issues/388) |[#388](https://github.com/kimchi-project/ginger/issues/388)| [#388](https://github.com/kimchi-project/ginger/issues/388) |   [#411](https://github.com/kimchi-project/ginger/issues/411) [#412](https://github.com/kimchi-project/ginger/issues/412)        | [#493](https://github.com/kimchi-project/ginger/issues/493) |
| make rpm / make deb           | [#391](https://github.com/kimchi-project/ginger/issues/391) |[#391](https://github.com/kimchi-project/ginger/issues/391)| OK | OK | OK |
| rpm / deb install             | OK | OK | OK | [#413](https://github.com/kimchi-project/ginger/issues/413) | OK |
| rpm / deb uninstall           | OK | OK | OK | OK | OK |
| autogen from dist tarball     | OK | OK | OK | OK | OK |
| make from dist tarball        | OK | OK | OK | OK | OK |
| make check from dist tarball  | [#419](https://github.com/kimchi-project/ginger/issues/419) |[#388](https://github.com/kimchi-project/ginger/issues/388)| [#388](https://github.com/kimchi-project/ginger/issues/388) | [#411](https://github.com/kimchi-project/ginger/issues/411) [#412](https://github.com/kimchi-project/ginger/issues/412) | [#493](https://github.com/kimchi-project/ginger/issues/493) |
| make rpm from dist tarball    | [#391](https://github.com/kimchi-project/ginger/issues/391) |[#392](https://github.com/kimchi-project/ginger/issues/392)| OK | OK | OK |
| service wokd start            | OK | OK | OK | OK | [#494](https://github.com/kimchi-project/ginger/issues/494) |
| **Network Tab** | **RHEL 7.2 Server** | **Fedora 24** | **Ubuntu 16.04** | **openSUSE 42.1 LEAP** | **CentOS 7** |
| Global Network Configuration: Edit gateway       | OK | OK | OK | OK | OK |
| Global Network Configuration: Add new DNS server | [#370](https://github.com/kimchi-project/ginger/issues/370) | OK | OK | OK | OK |
| Global Network Configuration: Edit DNS server    | [#370](https://github.com/kimchi-project/ginger/issues/370) | OK | OK | OK | OK |
| Global Network Configuration: Delete DNS server  | OK | OK | OK | OK | OK |
| Network Configuration: View interfaces           | OK | OK | OK | OK | OK |
| Network Configuration: Filter interfaces         | OK | OK | OK | OK | OK |
| Network Configuration: Add BOND interface        | [#423] (https://github.com/kimchi-project/ginger/issues/423) |[#396] (https://github.com/kimchi-project/ginger/issues/396)| [#395] (https://github.com/kimchi-project/ginger/issues/395) | OK | OK |
| Network Configuration: Add VLAN interface        | OK | OK | [#395] (https://github.com/kimchi-project/ginger/issues/395) | OK | OK |
| Network Configuration: Edit interface settings   | [#422] (https://github.com/kimchi-project/ginger/issues/422) | OK | [#390] (https://github.com/kimchi-project/ginger/issues/390) | OK | OK |
| Network Configuration: Bring interface up        | [#421] (https://github.com/kimchi-project/ginger/issues/421) |[#397] (https://github.com/kimchi-project/ginger/issues/397)| [#393] (https://github.com/kimchi-project/ginger/issues/393) | OK | OK |
| Network Configuration: Bring interface down      | [#424] (https://github.com/kimchi-project/ginger/issues/424) | Depends on [#397] (https://github.com/kimchi-project/ginger/issues/397)| [#393] (https://github.com/kimchi-project/ginger/issues/393) | OK | OK |
| Network Configuration: Delete interface          | [#425] (https://github.com/kimchi-project/ginger/issues/425) | OK | [#394] (https://github.com/kimchi-project/ginger/issues/394) | OK | OK |
| Network Configuration: Restart interface         | [#420] (https://github.com/kimchi-project/ginger/issues/420) |Depends on [#397] (https://github.com/kimchi-project/ginger/issues/397)| [#393] (https://github.com/kimchi-project/ginger/issues/393) | OK | OK |
| **Storage Tab** | **RHEL 7.2 Server** | **Fedora 24** | **Ubuntu 16.04** | **openSUSE 42.1 LEAP** | **CentOS 7** |
| Volume Group: Details       | OK | OK | OK | OK | OK |
| Volume Group: Add VG        | OK |[#398] (https://github.com/kimchi-project/ginger/issues/398)|[#398] (https://github.com/kimchi-project/ginger/issues/398)| OK | [#495](https://github.com/kimchi-project/ginger/issues/495)   |
| Volume Group: Extend VG     | OK | OK | OK | OK | [#495](https://github.com/kimchi-project/ginger/issues/495) |
| Volume Group: Reduce VG     | OK | OK | OK | OK | OK |
| Volume Group: Delete VG     | OK | OK | OK | OK | OK |
| File Systems: Info          | OK | OK | OK | OK | OK |
| File Systems: Mount local   | OK | OK | OK* | OK | OK |
| File Systems: Mount NFS     | [#428] (https://github.com/kimchi-project/ginger/issues/428) | OK | OK* |  OK | OK |
| File Systems: Unmount       | OK | OK | OK* | OK | OK |
| Swap Devices: Info          | OK | OK |  OK | OK | OK |
| Swap Devices: Add           | OK | OK |  OK | OK | [#496](https://github.com/kimchi-project/ginger/issues/496)
| Swap Devices: Delete        | OK | OK |  OK | OK | OK |
| Storage Devices: Info       | OK |[#399] (https://github.com/kimchi-project/ginger/issues/399)|[#399] (https://github.com/kimchi-project/ginger/issues/399)| [#399] (https://github.com/kimchi-project/ginger/issues/399)|[#399](https://github.com/kimchi-project/ginger/issues/399) |
| Storage Devices: Create Partition  | [#429] (https://github.com/kimchi-project/ginger/issues/429) |   |   |   | [#399](https://github.com/kimchi-project/ginger/issues/399)   |
| SAN Adapters: Info          | OK | OK | OK | OK | OK |
| iSCSI: Info                 | [#400] (https://github.com/kimchi-project/ginger/issues/400) |[#400] (https://github.com/kimchi-project/ginger/issues/400)|[#400] (https://github.com/kimchi-project/ginger/issues/400)|[#400] (https://github.com/kimchi-project/ginger/issues/400)|[#400]|  (https://github.com/kimchi-project/ginger/issues/400)  |
| **System Services Tab** | **RHEL 7.2 Server** | **Fedora 24** | **Ubuntu 16.04** | **openSUSE 42.1 LEAP** | **CentOS 7** |
| System Services: Details    | OK |[#403] (https://github.com/kimchi-project/ginger/issues/403)| [#403] (https://github.com/kimchi-project/ginger/issues/403) | OK | OK |
| System Services: Start      | [#414](https://github.com/kimchi-project/ginger/issues/414) |Depends on [#403] (https://github.com/kimchi-project/ginger/issues/403)| Depends on [#403] (https://github.com/kimchi-project/ginger/issues/403) |Depends on [#414](https://github.com/kimchi-project/ginger/issues/414)| [#404](https://github.com/kimchi-project/ginger/issues/404) |
| System Services: Stop       | [#404](https://github.com/kimchi-project/ginger/issues/404) |Depends on [#403] (https://github.com/kimchi-project/ginger/issues/403)| Depends on [#403] (https://github.com/kimchi-project/ginger/issues/403) | [#414](https://github.com/kimchi-project/ginger/issues/414) | [#404](https://github.com/kimchi-project/ginger/issues/404) |
| System Services: Restart    | [#426](https://github.com/kimchi-project/ginger/issues/426) [#404](https://github.com/kimchi-project/ginger/issues/404) |Depends on [#403] (https://github.com/kimchi-project/ginger/issues/403)| Depends on [#403] (https://github.com/kimchi-project/ginger/issues/403) | [#404](https://github.com/kimchi-project/ginger/issues/404) | [#404](https://github.com/kimchi-project/ginger/issues/404) |
| System Services: Autostart  | OK |Depends on [#403] (https://github.com/kimchi-project/ginger/issues/403)| Depends on [#403] (https://github.com/kimchi-project/ginger/issues/403) | OK | OK |
| System Modules: Details     | [#427](https://github.com/kimchi-project/ginger/issues/427) | OK | OK | OK | OK |
| System Modules: Load Modules | OK | OK | OK | OK  | [#405](https://github.com/kimchi-project/ginger/issues/405) [#406](https://github.com/kimchi-project/ginger/issues/406)    |
| System Modules: Unload      | OK | OK | OK | OK | OK |
| **Administration Tab** | **RHEL 7.2 Server** | **Fedora 24** | **Ubuntu 16.04** | **openSUSE 42.1 LEAP** | **CentOS 7** |
| Audit Rules: Details     | OK | OK | [#407](https://github.com/kimchi-project/ginger/issues/407) | OK  | OK |
| Audit Rules: Load        | View only mode | View only mode | Depends on [#407](https://github.com/kimchi-project/ginger/issues/407) | View only mode | View only mode |
| Audit Rules: Unload      | View only mode | View only mode | Depends on [#407](https://github.com/kimchi-project/ginger/issues/407) | View only mode | View only mode |
| Audit Rules: Persist     | View only mode | View only mode | Depends on [#407](https://github.com/kimchi-project/ginger/issues/407) | View only mode | View only mode |
| Audit Rules: Unpersist   | View only mode | View only mode | Depends on [#407](https://github.com/kimchi-project/ginger/issues/407) | View only mode | View only mode |
| Configuration Backup: Generate Default Backup    | OK | OK | OK | OK | OK |
| Configuration Backup: Generate Custom Backup     | OK | OK | OK | OK | OK |
| Configuration Backup: Paths      | OK | OK | OK | OK | OK |
| Configuration Backup: Download   | OK | OK | OK | OK | OK |
| Configuration Backup: Batch Delete | OK | OK | OK | OK | OK |
| Power Options                    | OK | OK | OK | OK | OK |
| User Management: Add User        | OK | OK | OK | OK | OK |
| User Management: Remove User     | OK | OK | OK | OK | OK |
| User Management: Change Password | OK | OK | OK | OK | OK |
| **Server Tab** | **RHEL 7.2 Server** | **Fedora 24** | **Ubuntu 16.04** | **openSUSE 42.1 LEAP** | **CentOS 7** |
| System Platform Management: Add Server | [#408](https://github.com/kimchi-project/ginger/issues/408) [#409](https://github.com/kimchi-project/ginger/issues/409) | [#408](https://github.com/kimchi-project/ginger/issues/408) [#409](https://github.com/kimchi-project/ginger/issues/409) | [#408](https://github.com/kimchi-project/ginger/issues/408) [#409](https://github.com/kimchi-project/ginger/issues/409) | [#408](https://github.com/kimchi-project/ginger/issues/408) [#409](https://github.com/kimchi-project/ginger/issues/409)  | [#408](https://github.com/kimchi-project/ginger/issues/408) [#409](https://github.com/kimchi-project/ginger/issues/409) |
| System Platform Management: Power On   | Depends on [#409](https://github.com/kimchi-project/ginger/issues/409)|Depends on [#409](https://github.com/kimchi-project/ginger/issues/409)| Depends on [#409](https://github.com/kimchi-project/ginger/issues/409) | Depends on [#409](https://github.com/kimchi-project/ginger/issues/409)  | Depends on [#409](https://github.com/kimchi-project/ginger/issues/409)   |
| System Platform Management: Power Off  | Depends on [#409](https://github.com/kimchi-project/ginger/issues/409) |Depends on [#409](https://github.com/kimchi-project/ginger/issues/409)| Depends on [#409](https://github.com/kimchi-project/ginger/issues/409) |  Depends on [#409](https://github.com/kimchi-project/ginger/issues/409)  | Depends on [#409](https://github.com/kimchi-project/ginger/issues/409)   |
| System Platform Management: Update IPMI credentials | Depends on [#409](https://github.com/kimchi-project/ginger/issues/409) |Depends on [#409](https://github.com/kimchi-project/ginger/issues/409)| Depends on [#409](https://github.com/kimchi-project/ginger/issues/409) | Depends on [#409](https://github.com/kimchi-project/ginger/issues/409) | Depends on [#409](https://github.com/kimchi-project/ginger/issues/409)   |

* Tested with Fedora 23.