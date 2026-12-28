# Group-Policy-Management-Lab
This lab demonstrates the creation, configuration, and testing of Group Policy Objects within an Active Directory environment using Windows Server and Hyper-V.



## Step 1: Creating and Configuring a Password Policy

I created a GPO using the Group Policy Management Console and linked it to my JayDirectory.local domain. The purpose of this policy is to enforce consistent password requirements and improve security within the domain.

I configured the following settings under Computer Configuration:

- Minimum password length: 12 characters
- Password complexity requirements: Enabled
- Minimum password age: 1 day
- Maximum password age: 90 days

I also changed the link order to give the Password Policy priority over the Default Domain Policy in case of conflicting settings.

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/004cd73e-9bff-4a9e-8bcf-e7d5de399281" />
<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/5493599e-3b2c-464d-90eb-bf3767546d49" />


## Step 2: Creating and Configuring a Network Drive Mapping GPO

I created a shared folder on my domain controller and configured share permissions to give Domain Users read-only access. I also verified that the existing NTFS permissions allowed users to access the folder.

I also used the Group Policy Management Console to create a Drive Mapping GPO and linked it to my JayDirectory.local domain. Under User Configuration, I configured these drive mapping preferences:

- Action: Update
- Network path: `\\DC1\Shared Resources`
- Drive letter: E:
- Drive label: Shared Resources
- Reconnect: Enabled

The purpose of this GPO is to automatically map a network drive when domain users log in, and provide them with access to shared resources without having to manually map the drive.

<img width="359" height="449" alt="image" src="https://github.com/user-attachments/assets/f40c2e6a-6490-436f-ad5f-1ccf31cd3c2f" />
<img width="397" height="455" alt="image" src="https://github.com/user-attachments/assets/ca6e3e5d-6b9e-44ef-9cb0-6977561cfc74" />


## Step 3: Creating and Configuring a Desktop Wallpaper GPO

I created a Desktop Wallpaper GPO using the Group Policy Management Console and linked it to my JayDirectory.local domain.

I placed a wallpaper image in the shared folder created in the previous step so domain users could access the image over the network. Under User Configuration, I enabled the Desktop Wallpaper policy and configured the following settings:

- Wallpaper path: `\\DC1\Shared Resources\wallpaper.jpg`
- Wallpaper style: Fill

The purpose of this GPO is to provide domain users with the same desktop appearance and prevent users from changing the assigned wallpaper.

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/25f54149-fb51-4f2b-ae8c-3f57cc2aa3a8" />


## Step 4: Restricting Access to Control Panel and Windows Settings

I created a Control Panel Restriction GPO using the Group Policy Management Console and linked it to my JayDirectory.local domain.

Under User Configuration, I enabled the "Prohibit access to Control Panel and PC settings" policy to prevent domain users from accessing the Control Panel and Windows Settings.

The purpose of this GPO is to prevent users from making unauthorized changes to system settings and maintain a consistent environment across domain workstations.

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/8389b1ae-7879-42e0-8c73-59b39ad16ca4" />

## Step 5: Creating and Configuring a Removable Storage Restriction GPO

I used the Group Policy Management Console to create a Removable Storage Restriction GPO and linked it to my JayDirectory.local domain. Under Computer Configuration, I configured the following policy:

- All Removable Storage classes: Deny all access - Enabled

The purpose of this GPO is to prevent users from accessing removable storage devices and reduce the risk of unauthorized data transfers and malware affecting the network.

<img width="682" height="633" alt="image" src="https://github.com/user-attachments/assets/caba8e3b-2fa7-4cb6-b73f-5931f58e6a3a" />

## Step 6: Creating and Configuring an Account Lockout Policy GPO

I used the Group Policy Management Console to create an Account Lockout Policy GPO and linked it to my JayDirectory.local domain. Under Computer Configuration, I configured the following settings:

- Account lockout threshold: 5 invalid logon attempts
- Account lockout duration: 15 minutes
- Reset account lockout counter after: 15 minutes
- Allow Administrator account lockout: Enabled

I also adjusted the link order to give the Account Lockout Policy priority over the Default Domain Policy.

The purpose of this GPO is to protect user accounts against brute-force attacks by temporarily locking accounts after multiple failed login attempts.

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/8cfb901d-7435-4d2b-aab4-41e3b24e674e" />
<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/935a5a4f-7278-4913-bcbd-761c36d5677e" />

## Step 7: Testing and Verifying Group Policy Objects

After configuring and linking the GPOs to my JayDirectory.local domain, I logged into my Windows 11 client machine to verify that the policies were being applied correctly.

I used the following commands to verify the Group Policy settings:

- `gpupdate /force` - Refresh Group Policy settings.
- `gpresult /r` - View applied user GPOs.
- `gpresult /r /scope computer` - View applied computer GPOs.
- `net accounts /domain` - Verify domain password and account lockout settings.

I confirmed that the network drive was automatically mapped and that access to the Control Panel was restricted. I also verified that the Desktop Wallpaper and Removable Storage Restriction GPOs were applied.

The purpose of this step was to verify that the configured Group Policy Objects were being applied to domain users and computers.

<img width="1017" height="868" alt="image" src="https://github.com/user-attachments/assets/6855b1a9-63af-475e-94c6-0755d069acb3" />
<img width="1026" height="861" alt="image" src="https://github.com/user-attachments/assets/3587ba44-ed8b-405f-b191-064a7e4ba9f4" />
<img width="1022" height="871" alt="image" src="https://github.com/user-attachments/assets/98793fec-3b01-4836-a1d4-a43ba4f67bdf" />
<img width="1021" height="868" alt="image" src="https://github.com/user-attachments/assets/8347c678-589b-4f1f-b36a-28844971b7c8" />
<img width="1020" height="867" alt="image" src="https://github.com/user-attachments/assets/d28ddd0f-8191-4c88-97b1-8f27cc3eaf42" />




