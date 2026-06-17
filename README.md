Zipped both the front-end and back-end glms containers for ease of upload and managing the number of files required to be uploaded
If execution is required, both files would have to be downloaded to the local workstation and unzipped for execution requirements
docker-compose.yml file is configered to execute the 3 containers
parent folder at development stage is - TechMoveLogistics (if this is required)
URLS used for demo-ing the application are as following:
  http://localhost:8080/api/health
  http://localhost:8080/swagger
  http://localhost:5174
Business rules applied for testing and demo'd in the application are as following as well
Contracts Rules:

Expired cannot return to Active.
Draft can become Active.
Active can become On Hold.
On Hold can become Active.

Service Request Rules:

Closed cannot reopen.
Open → Pending
Pending → Closed
