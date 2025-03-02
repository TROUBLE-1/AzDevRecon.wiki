# Welcome to the AzDevRecon wiki!

<p align="center">
   <img src="https://github.com/user-attachments/assets/a8b4f15a-37d3-4e91-a40c-4624480f3f8d" width="300px" alt="ROADtools logo" />
</p>

## What is AzDevRecon
AzDevRecon is a web-based Azure DevOps enumeration tool designed for offensive security professionals, red teamers, and penetration testers. It helps identify misconfigurations, exposed secrets, and security gaps by leveraging Personal Access Tokens (PATs) and Access Tokens (with aud=499b84ac-1321-427f-aa17-267ca6975798, also obtainable via Managed Identity) for reconnaissance and data extraction.

## Key Capabilities
- Token-Based Enumeration – Supports enumeration using Azure DevOps Personal Access Tokens (PATs) and Access Tokens from Managed Identity authentication.
- Project & Repository Discovery – Identify accessible projects and repositories that may contain sensitive data.
- Pipeline & Build Analysis – Analyze Azure Pipelines and Build artifacts for security flaws and misconfigurations.
- Secrets & Credential Hunting – Detect hardcoded secrets, API keys, and exposed tokens that could lead to privilege escalation.
- User & Permission Analysis – Map roles, permissions, and potential privilege escalation paths to assess security risks.
- Web-Based UI – Intuitive interface for efficient and streamlined enumeration.
- By leveraging discovered tokens, AzDevRecon allows security teams to enumerate and analyze Azure DevOps instances, helping organizations proactively identify and mitigate security risks before attackers can exploit them.

## Walkthrough & Use Case
### Login & Registration
AzDevRecon provides a web-based UI for easy authentication and management. The first step is to register and log in to access its functionalities.

**Registration Page**
- Navigate to the AzDevRecon web interface.
- Fill in the required details.
- Click Register to create an account.
![image](https://github.com/user-attachments/assets/5cdce361-de4e-4d0c-9e3a-4c14fab10f19)

**Login Page**
- Once registered, enter your username and password to log in.
- Click Login to access the main dashboard.
![image](https://github.com/user-attachments/assets/db9c7af4-abf5-4495-8635-0df114482279)

Once logged in, you will be redirected to the dashboard, where you can start the enumeration process.
![image](https://github.com/user-attachments/assets/09f6ee7b-e726-49da-83f9-6b2dfd1bc2be)

when Clicked on view you will see list of projects and the list users within the organization.
![image](https://github.com/user-attachments/assets/539efade-7628-46ee-8193-2bc6c1fc50f1)

Now click on view of the desired project.
![image](https://github.com/user-attachments/assets/3504a3ab-c01b-44ab-89fa-6d1c4d223d61)

To List the repos click on Files.
![image](https://github.com/user-attachments/assets/4d4f0cde-7ed9-4a31-80fa-b49594964e9b)

### Below are some of the Screenshots.
Repo Branches
![image](https://github.com/user-attachments/assets/9fe5a2a4-a5d5-4978-a1e2-775ea74d5910)

Pipelines YAML 
![image](https://github.com/user-attachments/assets/f0ee48ee-1eb5-4a6b-a918-ef0d264becc4)

Pipeline Varibales
![image](https://github.com/user-attachments/assets/4e75ea15-d2be-4559-9e4b-4d2069be04df)

Project Permissions
![image](https://github.com/user-attachments/assets/9b5fa3b5-d465-40ec-9c84-c93729fd4aa2)
