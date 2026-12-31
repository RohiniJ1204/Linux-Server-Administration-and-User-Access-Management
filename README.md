# Linux Server Administration and User Access Management

## 📌 Project Overview

This project demonstrates practical Linux Server Administration and User Access Management using Ubuntu Server in Oracle VirtualBox.

The project simulates a company environment with multiple departments, including HR, Finance, IT, and Administration. It focuses on managing users, groups, directories, file ownership, permissions, and Access Control Lists (ACL) to maintain secure and controlled access to company resources.

## 🎯 Project Objectives

- Create and manage Linux user accounts.
- Create department-based groups.
- Assign users to appropriate groups.
- Create and organize department directories.
- Manage file and directory ownership.
- Configure permissions using `chmod`.
- Manage ownership using `chown`.
- Implement ACL using `setfacl` and `getfacl`.
- Configure shared directory access.
- Test authorized and unauthorized access.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Ubuntu Server | Operating System |
| Oracle VirtualBox | Virtualization Platform |
| Linux | Server Administration |
| chmod | Permission Management |
| chown | Ownership Management |
| setfacl | Configure ACL |
| getfacl | View ACL Permissions |

## 🏢 Company Environment

The project simulates a company with four departments:

1. HR
2. Finance
3. IT
4. Administration

Each department has its own users, group, directory, and files. A separate shared directory is provided for common company resources.

## 📂 Project Directory Structure

```text
/company
│
├── HR
│   └── employee_records.txt
│
├── finance
│   └── budget.txt
│
├── IT
│   └── technical_docs.txt
│
├── administration
│   └── admin_records.txt
│
└── shared
    └── company_policy.txt
```

## ⚙️ Project Implementation

### 1. User Management

Created separate Linux user accounts for department employees and the system administrator.

Commands used:

```bash
sudo useradd -m username
sudo passwd username
id username
whoami
```

### 2. Group Management

Created department-based groups to manage user permissions efficiently.

Commands used:

```bash
sudo groupadd groupname
sudo usermod -aG groupname username
groups username
id username
```

### 3. Directory Management

Created separate directories for each department and a common shared directory.

Commands used:

```bash
sudo mkdir -p /company/HR
sudo mkdir -p /company/finance
sudo mkdir -p /company/IT
sudo mkdir -p /company/administration
sudo mkdir -p /company/shared
```

### 4. File Ownership Management

Used `chown` to assign appropriate owners and group ownership to company files and directories.

Example:

```bash
sudo chown root:HR /company/HR/employee_records.txt
```

### 5. File and Directory Permissions

Used `chmod` to configure read, write, and execute permissions based on departmental requirements.

Examples:

```bash
sudo chmod 640 employee_records.txt
sudo chmod 660 budget.txt
sudo chmod 664 technical_docs.txt
sudo chmod 644 company_policy.txt
```

### 6. Access Control Lists (ACL)

Implemented ACL to provide additional permissions to specific users without changing the existing file ownership.

Commands used:

```bash
sudo apt install acl
sudo setfacl -m u:username:r filename
getfacl filename
```

### 7. Shared Directory Management

Created `/company/shared` to provide common access to company resources for authorized users from multiple departments.

Used ACL to assign access permissions to selected users.

### 8. Access Verification and Testing

Performed access testing using different user accounts to verify the configured permissions.

Example:

```bash
sudo -u sysadmin cat /company/HR/employee_records.txt
```

Tested unauthorized access:

```bash
sudo -u finance_user cat /company/HR/employee_records.txt
```

Verified that authorized users could access permitted resources and unauthorized users were denied access.

## 📸 Project Screenshots

### 1. Department User Creation

![Department Users](screenshots/department-users.png)

### 2. Department Group Creation

![Department Groups](screenshots/department-groups.png)

### 3. Directory Ownership

![Directory Ownership](screenshots/directory-ownership.png)

### 4. Directory Permissions

![Directory Permissions](screenshots/directory-permissions.png)

### 5. File Ownership and Permissions

![File Ownership Permissions](screenshots/file-ownership-permissions.png)

### 6. ACL Configuration

![ACL Configuration](screenshots/acl-configuration.png)

### 7. ACL Access Verification

![ACL Access Verification](screenshots/acl-access-verification.png)

### 8. Shared Directory Access

![Shared Directory Access](screenshots/shared-directory-access.png)

## 📚 Key Learnings

Through this project, I gained practical experience in:

- Linux user administration.
- Linux group administration.
- Directory structure management.
- File and directory ownership.
- Linux file permissions.
- `chmod` and `chown`.
- Access Control Lists (ACL).
- Shared directory access management.
- Troubleshooting permission-denied errors.
- Authorized and unauthorized access testing.

## ✅ Project Outcome

Successfully implemented a simulated company Linux server environment with department-based user management, file ownership, permission management, ACL configuration, and shared resource access.

This project helped develop practical knowledge of Linux System Administration and basic server access control.

---

**Project Type:** Linux System Administration  
**Operating System:** Ubuntu Server  
**Virtualization:** Oracle VirtualBox  
**Author:** Rohini
