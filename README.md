# Windows Security Hardening Lab

This lab explores core Windows security concepts including local user and group management, NTFS file permissions, and network drive mapping.

## Objective

Configure a secure file system structure using Windows built-in tools — creating a restricted folder, assigning a custom security group, applying NTFS permissions, and verifying access through a mapped network share.

## Tools Used

- Windows 10/11
- Local Users and Groups (lusrmgr.msc)
- Windows File Explorer
- Command Prompt (`net use`)

## Lab Workflow

1. Created a directory called `362-662-ImportantDocuments` on the C: drive to simulate a restricted corporate folder.
2. Opened Local Users and Groups (`lusrmgr.msc`) and created a new security group called `362-662-admins`.
3. Applied NTFS permissions to the folder — granting `362-662-admins` Full Control and restricting broader access.
4. Created test files (`test1.txt`, `test2.txt`) inside the folder to validate access.
5. Mapped the folder as a network drive using: `net use X: \\localhost\C$\362-662-ImportantDocuments`
6. Verified access by listing directory contents from the mapped drive.

## Screenshots

### Creating the ImportantDocuments Folder
![Creating the restricted folder](screenshots/create-folder.png)

### Creating the 362-662-admins Group
![Creating the custom security group in Local Users and Groups](screenshots/create-group.png)

### Setting NTFS Permissions
![Applying permissions to the folder](screenshots/set-permissions.png)

### Folder with Test Files
![Folder containing test1.txt and test2.txt](screenshots/folder-with-files.png)

### Mapping the Network Drive
![Command Prompt showing net use mapping the share as drive X:](screenshots/map-network-drive.png)

## Key Findings

- Windows NTFS permissions allow granular control over who can read, modify, or execute files in a folder.
- The `net use` command successfully mapped the restricted share as a local drive, confirming network share functionality.
- Group-based access control is more scalable and manageable than assigning permissions to individual users.

## Lessons Learned

- Least-privilege access should always be the default when configuring file permissions.
- Testing permissions through the mapped network drive (not just locally) confirms share settings are working as intended.
- Group-based permission management is far more maintainable than per-user assignments in enterprise environments.
