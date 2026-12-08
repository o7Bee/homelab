# AD support scenario: a Windows client would not join the domain

*Completed during my October 2026 lab setup.*

[AD lab overview](active-directory.md) · [Home](../README.md)

## Symptom

The Windows client wouldn't join the lab domain. The join attempt returned **“ACCESS IS DENIED”**, even though I believed the password was correct.

## Investigation

The troubleshooting shifted from the password to the client's Windows edition and the requirements for joining an Active Directory domain.

A supported Windows edition is a prerequisite for domain join. Windows 11 Pro supports it; an access-denied message by itself doesn't establish that the password is wrong.

## Fix

I moved the client to Windows 11 Pro and repeated the domain-join operation.

## Verification

After moving the client to Windows 11 Pro, I repeated the join and the computer was added successfully.

| Before | After |
|---|---|
| Domain join returned “ACCESS IS DENIED” | The repeated join operation completed without issues |

That is the completed result recorded for this case. I haven't added a separate sign-in, secure-channel, or Group Policy test to this verification, because those results weren't recorded as part of this incident.

## What I learned

Check the client's prerequisites as well as the account and password. In this case, moving to a domain-capable edition was followed by a successful retry.

The saved notes preserve the symptom, edition change, and successful join report, but not the original edition-check output. I can't establish from those notes that the edition was the only contributing cause of the first error.

**Reference:** [Microsoft: joining a computer to a domain and client requirements](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/join-computer-to-domain)
