# Active-Directory-Project

## Objective

For this project, I wanted to try Active Directory working in a simulated company setting.  The company would have 3 departments, each with their own access restrictions across the shared company folder.

<img width="1206" height="358" alt="Screenshot 2026-02-02 102955" src="https://github.com/user-attachments/assets/6464423a-204e-4107-b49c-116e24263fda" />

### Skills Learned

- Setting up Active Directory in Windows Server 2022
- Mapping a network drive.
- Changing permisions for groups.

### Tools Used

- Virtual Box
- Windows Server 2022
- Active Directory

## Steps

I began by setting up Windows Server 2022 as the domain controller. I added an Organizational Unit and a group for each department.  I also created a group for the whole company in case there was a folder that everyone needed access to.  For this project, each group only had one user with the only exception being the company group since it needed all three users.

*Groups and OU's*

<img width="1004" height="756" alt="Screenshot 2026-02-02 103039" src="https://github.com/user-attachments/assets/f58de15c-56bd-43fb-b609-a332870244eb" />

*The company group's three users*

<img width="734" height="310" alt="Screenshot 2026-02-02 103115" src="https://github.com/user-attachments/assets/bae27293-4eb3-43c4-867a-24a12e32f157" />

For the shared folder, I created a folder called "Company" that everyone had access to but inside, there was a folder for each department.  Security would only have access to the security folder and HR would only have access to the HR folder.  IT, on the other hand, would have access to all of the folders.

*Example permissions from the HR folder*

<img width="1004" height="730" alt="Screenshot 2026-02-02 103413" src="https://github.com/user-attachments/assets/b8445841-c711-4cc0-9b43-433e38a8bc1c" />

To demonstrate, I logged into Terry Smith's account (the HR user), mapped the shared folder to a drive, and attempted to access the IT folder.

*The mapped network drive*

<img width="917" height="479" alt="Screenshot 2026-02-02 103145" src="https://github.com/user-attachments/assets/aa6dc3ce-bdf5-427c-b646-af65f99428d1" />

*HR users are unable to access the IT folder*

<img width="890" height="601" alt="Screenshot 2026-02-02 103222" src="https://github.com/user-attachments/assets/cea7f384-6b4d-407d-bb20-29b7791a4bcf" />

While Terry wasn't able to access the IT or Security folder, he could access the HR folder.

*HR users can access the HR folder*

<img width="991" height="701" alt="Screenshot 2026-02-02 103255" src="https://github.com/user-attachments/assets/7ef76035-9158-450c-b1cd-c4f29d77ab22" />








