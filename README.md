# HR Knowledge Base Management & Article Publishing

## Overview
This repository demonstrates how a Human Resources knowledge base was configured, secured, and populated with a published knowledge article in ServiceNow. The focus is on managing knowledge roles, approval workflows, user criteria, article creation, and access validation.

This project simulates how a ServiceNow administrator and HR knowledge contributors collaborate to create, approve, publish, and restrict access to HR knowledge content.

## Use Case
As HR organizations scale, knowledge articles must be carefully controlled to ensure sensitive information is accessible only to appropriate employees. Knowledge contributors require authoring permissions, while managers must approve content before it is published.

In this scenario, an HR testing coordinator publishes an enrollment article to the Human Resources General Knowledge Base. The article follows an approval workflow and is restricted so that only Cloud Dimensions employees can access the content.

This project reflects a real-world HR knowledge management lifecycle from setup through validation.

## Features
- Knowledge role and group configuration
- HR knowledge base ownership and workflow setup
- Article creation through Word document import
- Approval-based publishing workflow
- User criteria-based access control
- Verification through user impersonation

## Technologies Used
- ServiceNow Platform
- Knowledge Management
- User and Group Administration
- Roles and User Criteria
- Approval Workflows
- HR Service Management

## Implementation Walkthrough

### Objective
Configure an HR knowledge base, publish an approved article, restrict access using user criteria, and validate visibility through impersonation.

### Step 1: Prepare the Instance for HR Knowledge Management
The primary company was verified as **Cloud Dimensions** to ensure consistent company-based access control.

An HR user was updated so their company association aligned with Cloud Dimensions, establishing the foundation for user criteria enforcement later in the process.

<img width="1890" height="202" alt="Screen Shot 2026-02-03 at 6 23 43 PM" src="https://github.com/user-attachments/assets/be25f484-cf9d-4e04-b05f-4acf27e709f2" />

<img width="1890" height="202" alt="Screen Shot 2026-02-03 at 6 31 26 PM" src="https://github.com/user-attachments/assets/f18be92c-2398-41c3-a114-93ba06eb67aa" />

### Step 2: Create the HR Knowledge Managers Group
A new group named **HR Knowledge Managers** was created to manage HR knowledge responsibilities.

The group was configured with a designated manager and description indicating responsibility for knowledge management activities.

HR users were added to the group to support article authoring and approval responsibilities.

<img width="1890" height="498" alt="Screen Shot 2026-02-03 at 6 37 16 PM" src="https://github.com/user-attachments/assets/a3483888-de44-4a04-9c9a-d50a9a1a4d81" />

### Step 3: Assign Knowledge Roles to the HR Knowledge Managers Group
The **knowledge_manager** and **approver_user** roles were assigned to the HR Knowledge Managers group.

This enabled group members to submit knowledge articles and participate in approval workflows without assigning roles directly to individual users.

<img width="1896" height="458" alt="Screen Shot 2026-02-03 at 6 39 16 PM" src="https://github.com/user-attachments/assets/47e25372-6089-4a76-8654-b80b1ec32d62" />

### Step 4: Configure the Human Resources General Knowledge Base
The **Human Resources General Knowledge** base was updated to reflect correct ownership and approval workflows.

The knowledge base owner was set to an HR manager, and approval-based publish and retire flows were enabled to enforce content review before publication.

This ensured all new articles required approval prior to becoming visible.

<img width="1896" height="223" alt="Screen Shot 2026-02-03 at 6 51 22 PM" src="https://github.com/user-attachments/assets/03f0ea64-929b-4eda-8956-79e7b77306b8" />

### Step 5: Define Contribution Permissions
Contribution permissions were configured so members of the HR Knowledge Managers group were allowed to submit articles.

This restricted content creation to authorized HR personnel while maintaining centralized approval control.

<img width="1876" height="195" alt="Screen Shot 2026-02-03 at 6 52 43 PM" src="https://github.com/user-attachments/assets/af8925fb-e54a-4fd2-867b-aab88c368d3b" />

### Step 6: Import a New HR Knowledge Article
An HR support user was impersonated to simulate a real contributor experience.

A Word document containing enrollment instructions was imported into the Human Resources General Knowledge Base using the Import Articles feature.

The imported article was reviewed to confirm successful creation and proper association with the HR knowledge base.

<img width="1894" height="422" alt="Screen Shot 2026-02-03 at 7 16 33 PM" src="https://github.com/user-attachments/assets/60ed9bff-bcc1-42d6-a3ec-3f9a1c60ca9c" />

<img width="1894" height="620" alt="Screen Shot 2026-02-03 at 7 17 20 PM" src="https://github.com/user-attachments/assets/2e167cab-8c64-42cc-995a-f31eb9613bde" />

### Step 7: Submit the Article for Approval
The imported article was edited and submitted for publishing.

Because approval workflows were enabled, the article entered a **Review** state rather than publishing immediately.

This confirmed the approval flow was functioning as expected.

<img width="1894" height="665" alt="Screen Shot 2026-02-03 at 7 18 47 PM" src="https://github.com/user-attachments/assets/b98858df-7fd3-49b1-b13a-fdef89f3bbdd" />

### Step 8: Approve the Knowledge Article
The HR knowledge manager was impersonated to review pending approvals.

The requested approval record was opened, the article content was reviewed, and the approval was granted.

The article transitioned from Review to Published status.

<img width="1894" height="404" alt="Screen Shot 2026-02-03 at 7 22 10 PM" src="https://github.com/user-attachments/assets/59083eda-8763-493d-8821-31d44157c9f8" />

<img width="1894" height="870" alt="Screen Shot 2026-02-03 at 7 22 22 PM" src="https://github.com/user-attachments/assets/dfb97ce0-79a3-4189-b63d-14aff75d754b" />

<img width="1894" height="529" alt="Screen Shot 2026-02-03 at 7 59 48 PM" src="https://github.com/user-attachments/assets/4c9dff38-319d-43f5-96f6-aca8d0171a5c" />

### Step 9: Confirm Article Visibility
The Self-Service Knowledge portal was accessed to confirm the published article appeared under the Human Resources General Knowledge Base.

The article was verified to be visible to authorized users.

<img width="1894" height="414" alt="Screen Shot 2026-02-03 at 8 01 55 PM" src="https://github.com/user-attachments/assets/fd1b7631-ec7d-4e98-bbdd-8b26b9c8df5a" />

<img width="1894" height="922" alt="Screen Shot 2026-02-03 at 8 03 05 PM" src="https://github.com/user-attachments/assets/6d622c09-d4df-4e87-b2d3-40b0d28f4edf" />

### Step 10: Create User Criteria for Cloud Dimensions Employees
A new User Criteria record named **Cloud Dimensions Employees** was created.

The criteria was configured to allow access only to users associated with the Cloud Dimensions company.

This established a security boundary for HR knowledge access.

<img width="1894" height="327" alt="Screen Shot 2026-02-03 at 8 06 51 PM" src="https://github.com/user-attachments/assets/3f1a64db-f5dd-42f9-8cbf-b55475c163e4" />

### Step 11: Apply User Criteria to the Knowledge Base
The Cloud Dimensions Employees user criteria was added to the **Can Read** section of the Human Resources General Knowledge Base.

This allowed article visibility to Cloud Dimensions employees.

<img width="1894" height="195" alt="Screen Shot 2026-02-03 at 8 09 38 PM" src="https://github.com/user-attachments/assets/8ba36074-6f82-496f-8acd-7b85fbcd8ff6" />

### Step 12: Validate Access Restrictions
A user who did not belong to Cloud Dimensions was impersonated.

The Self-Service Knowledge portal was accessed, and the Human Resources General Knowledge Base was confirmed to be unavailable.

This validated that access restrictions were working as intended.


## Lessons Learned
- Knowledge groups simplify role and permission management
- Approval workflows enforce content governance before publication
- Importing articles accelerates knowledge creation
- User Criteria provides granular access control for sensitive content
- Impersonation is essential for validating real-world access behavior
