hiii

script includes::
1. FSNOCPublicUserContext 
2. FSNOCDemoAuthentication(login verification)
3. FSNOCActiveDemoUser
4. FSNOCActiveDemoUser


Roles:
1.	x_2335532_field_0.ufs_requester
2.	x_2335532_field_0.ufs_request_agent
3.	x_2335532_field_0.ufs_admin
4.	x_2335532_field_0.ufs_crew_member
5.	x_2335532_field_0.ufs_head_officer
6.	x_2335532_field_0.ufs_crew_head
7.	x_2335532_field_0.fsnoc_demo_users_user

Groups:
•	Substation teams
•	Gandhi Nagar Crew Team
•	Ramapuram Crew Team
•	Proddatur Crew Team
•	Head Officers Team
•	Request Checking Team

Users:
1. FSNOC Requester 2
2. Proddatur Crew Member 1
3. FSNOC Admin
4. Gandhi Nagar Crew Member 1
5. Gandhi Nagar Crew Head
6. Ramapuram Crew Member 1
7. Ramapuram Crew Head
8. Proddatur Crew Head
9. Head Officer 1
10. Request Agent 1
11. FSNOC Requester 1


Agents:
1. Complaint Analysis Agent(working)
2. Priority Value Agent(Testign)
3. Crew Recommendation Agent(not yet Completed)


Record producers:
1. FSNOC - Role Based Power Outage Report(working)
2. FSNOC - Role Based Utility Service Request(working)


Service Portals Dashbaords:
1. Field Service Network Operations Center –fsnoc(suffix)
Pages:
1. fsnoc_login
2. fsnoc_officer_dashboard
3. fsnoc_crew_dashboard
4. fsnoc_requester_dashboard
5. fsnoc_field_dashboard
6. fsnoc_admin_dashboard
7. smartgrid_home
8. fsnoc_home




Required Client Scripts
#	Client Script	Type	Purpose
1	Role-Based Form Initialization	onLoad	Identify the active Demo User and restrict Request Category options based on their role.
2	Request Category Handler	onChange (u_request_category)	Show/hide fields according to the selected category and load the relevant Request Subtype choices.
3	Asset Type Handler	onChange (u_asset_type)	Show only the matching asset reference field for Utility Maintenance.
