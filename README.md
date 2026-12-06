hiii

script includes::
1. FSNOCPublicUserContext 
2. FSNOCDemoAuthentication(login verification)
3. AggregationManagementUtils


Required Client Scripts
#	Client Script	Type	Purpose
1	Role-Based Form Initialization	onLoad	Identify the active Demo User and restrict Request Category options based on their role.
2	Request Category Handler	onChange (u_request_category)	Show/hide fields according to the selected category and load the relevant Request Subtype choices.
3	Asset Type Handler	onChange (u_asset_type)	Show only the matching asset reference field for Utility Maintenance.
