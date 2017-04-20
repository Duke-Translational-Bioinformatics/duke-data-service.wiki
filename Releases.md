**API**  
Version 1.1 (2/15/17)  
* OAuth Implementation   

* Transfer ownership of a project - A transfer can be initiated and accepted, to change the permissions of a project. All existing permissions for the project are removed, project_viewer is granted to the transfer initiator, and project_admin is granted to the list of recipients.

3/1/17    
Registration of a new user

**Portal**  
Version 4.0.7791 (Mar 3, 2017)
Device Trust bug fix - when configuring device trust, we previously weren't picking domains that had underscores in them. We've now updated this so that underscores are allowed in domains.  
Resolved compatibility issues with Digital Guardian DLP product and Box Sync on Mac