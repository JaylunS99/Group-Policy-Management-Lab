# Group-Policy-Management-Lab
This lab demonstrates the creation, configuration, and testing of Group Policy Objects within an Active Directory environment using Windows Server and Hyper-V.



## Step 1: Creating and Configuring a Password Policy

I created a GPO using the Group Policy Management Console and linked it to my JayDirectory.local domain. The purpose of this policy is to enforce consistent password requirements and improve security within the domain.

I configured the following settings under Computer Configuration:

- Minimum password length: 12 characters
- Password complexity requirements: Enabled
- Minimum password age: 1 day
- Maximum password age: 90 days

I also changed the link order to give the Password Policy priority over the Default Domain Policy in the event of conflicting settings

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/004cd73e-9bff-4a9e-8bcf-e7d5de399281" />
<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/5493599e-3b2c-464d-90eb-bf3767546d49" />
