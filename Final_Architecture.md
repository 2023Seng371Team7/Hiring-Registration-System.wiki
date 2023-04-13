![Final_Architecture drawio](https://user-images.githubusercontent.com/55336018/230511063-97e0d0c2-d2e8-4120-ac2a-f0f56b2c1f89.png)

# Description
The three user groups (Applicants, HR Managers, and Admins) can be seen on the right. They primarily access the system through the frontend portal. The frontend portal uses API calls to the Django server. This contains several modules: the Auth system, Job Listing system and Smart Search. The database is set up on MongoDB, which houses the application's data in clusters (JobApplications, Job Postings and credentials) as seen on the right. 