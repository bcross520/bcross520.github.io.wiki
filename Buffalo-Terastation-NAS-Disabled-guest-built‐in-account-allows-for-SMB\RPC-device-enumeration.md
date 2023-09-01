Write up was sent to security@buffaloamericas.com on April 20th, 2023 requesting validation of intended functionality. Support replied to email after several attempts to contact them with the solution to change the minimum negotiation version from default SMBv1 to SMBv2-SMBv3. This does nothing to prevent an attacker to authenticate to the NAS with the built-in guest user account even if it is disabled in the UI. An attacker can then enumerate the host. 

**Update** - On July 27, 2023, Buffalo America engineering team confirmed the disabled guest account useability is unintended functionality. Buffalo plans to address this issue in a future firmware release around October 2023.

On September 1, 2023, Mitre assigned CVE-2023-39620 to this vulnerability.  

The following was tested on firmware version: 5:00-0.07 using a Buffalo Terastation TS5410R. Other models may be affected, no idea how far back in firmware versions this extends.

![image](https://github.com/bcross520/bcross520.github.io/assets/140003950/abb88559-9aad-43db-896b-3febe2c99f49)

1. When you have the built-in guest account disabled, you can still authenticate to the device and enumerate information off the NAS.

![1](https://github.com/bcross520/bcross520.github.io/assets/140003950/75d0c20a-c60d-484f-b7b7-a46746fed974)

2. Enumerate all Shares via smbclient using the guest account (even though it’s disabled). Using the built admin account or local user accounts do not allow for this same access.

![2](https://github.com/bcross520/bcross520.github.io/assets/140003950/0d76701a-3284-4178-9480-a29325f105c1)

3. You can use the disabled guest account to login via rpc. Once you have a session you have a ton more options to enumerate the device with. Connecting with rpcclient using the guest account. No other accounts allow this connection.

![3](https://github.com/bcross520/bcross520.github.io/assets/140003950/28505f98-290d-4053-b9aa-4ff4a8c7df9c)

4. Showing I’m authenticated as the guest user.

![4](https://github.com/bcross520/bcross520.github.io/assets/140003950/0ff59a69-bbbc-43ef-a096-69196f4bd9c9)

5. Now an attacker can enumerate user accounts, then attempt to brute force the password to those user accounts.

![5](https://github.com/bcross520/bcross520.github.io/assets/140003950/4eba2228-f16e-429a-8024-6016e4c6276b)

6. An attacker can enumerate user groups configured on the NAS.

![6](https://github.com/bcross520/bcross520.github.io/assets/140003950/8804be6f-3d6e-49ff-a7d4-dd43c4a2c719)

7. An attacker can enumerate network shares configured on the NAS which disclose file system paths.

![7](https://github.com/bcross520/bcross520.github.io/assets/140003950/3aca7b59-355d-481a-8e11-da832b8d2a4d)

8. An attacker can acquire share information, which shows file system path location, users with access, DACL information.

![8](https://github.com/bcross520/bcross520.github.io/assets/140003950/58f5f21e-275f-4ba6-9f91-40f9c5782243)

So if the builtin guest user account is disabled in the UI of the NAS, that should also mean the guest account cannot be used for enumeration. No other accounts allow for this access. The built-in admin account or any manually created local user accounts do not allow for authentication using smbclient or rpcclient applications.

While the guest account and SMBv1 are default settings, the vendor has acknowledged disabling the guest account in the web application UI still allows authentication. The vendor's solution was to disable SMBv1, which still doesn't address the vulnerability. 

The current disabled guest functionality violates the following MITRE ATT&CK framework Techniques:

Initial Access

        T1078.001 Default Accounts

Account Discovery

        T1087.001 Local Account
        T1087.002 Domain Account

File and Directory Discovery

       T1083 

Network Share Discovery

        T1135

Permission Groups Discovery

        T1069.001 Local Groups
        T1069.002 Domain Groups

Current mitigating controls would be to segment the NAS on your network behind a firewall limiting access to SMB/RPC ports from the masses. 




 

