# Active Directory lab

I built this lab to practice the Windows administration tasks I'd expect to work with in an IT support role: domain accounts, Group Policy, and access to shared files.

It runs as a small set of Proxmox VMs on a separate virtual network.

[Home](../README.md) · [Network overview](network.md)

## Lab layout

| Guest | Role |
|---|---|
| LAB-RTR01 | Router VM connected to the home LAN and lab bridge |
| LAB-DC01 | Windows Server domain controller with AD DS and DNS |
| LAB-CL01 | Windows 11 workstation joined to the domain |
| LAB-FS01 | File-server lab guest for shared-folder and permissions practice |

The domain controller, client, and file server connect to `vmbr1`. The router has one adapter on `vmbr1` and another on the home-LAN bridge, `vmbr0`.

The lab bridge has no physical network port attached. The connection layout is shown in the [network diagram](network.md).

## What I've done

- Deployed Windows Server with Active Directory Domain Services and DNS.
- Joined a Windows 11 workstation to the domain.
- Created users, security groups, and organizational units.
- Configured a drive-mapping Group Policy.
- Used `gpresult` on the client to check policy application.
- Tested group-based access to shared folders.

## Checking file-share permissions

I tested both the access I wanted to allow and the access I wanted to deny.

| Test | Result |
|---|---|
| Write to a share with the intended group permissions | Successful |
| Attempt access without the required permissions | Access denied |

This gave me practice connecting a user's group membership to the access they actually received, rather than stopping once the share was created.

## Completed support scenario

[Windows client would not join the domain](ad-domain-join.md): the original access-denied error, the edition check, the move to Windows 11 Pro, and the successful join retry.

## Next steps

I want to add more short support scenarios around account access, Group Policy, and file permissions, with the symptom, checks, and result written down.

The completed exercises above are from my earlier lab work. The four lab VMs were powered off during the December 2026 inventory; I haven't rerun those exercises for this documentation update.
