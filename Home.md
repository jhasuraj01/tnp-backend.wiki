## Features

### Job Management
- **Create New Job**
  - Endpoint: POST /api/job/
  - Allows the creation of a new job with specified details.

- **List All Jobs**
  - Endpoint: GET /api/job/
  - Retrieves a list of all available jobs.

- **Delete Job**
  - Endpoint: DELETE /api/job/52
  - Deletes a job with the specified ID (e.g., /api/job/52).

- **Update Job Details**
  - Endpoint: PUT /api/job/
  - Allows updating job details using a specified JSON payload.

### Student Management
- **Register New Students**
  - Endpoint: POST /api/students/
  - Registers new students with the provided information.

- **List All Students**
  - Endpoint: GET /api/students/
  - Retrieves a list of all registered students.

- **Update Students Detail**
  - Endpoint: PUT /api/students/
  - Updates student details based on the provided JSON payload.

- **List All Students by Company**
  - Endpoint: GET /api/students/byCompany
  - Retrieves a list of students filtered by company.

- **List All Students by Companies**
  - Endpoint: GET /api/students/byCompanies
  - Retrieves a list of students filtered by multiple companies.

### Staff Management
- **Register New Staffs**
  - Endpoint: POST /api/staffs/
  - Registers new staff members with the provided information.

- **List All Staffs**
  - Endpoint: GET /api/staffs/
  - Retrieves a list of all registered staff members.

- **Update Staffs Detail**
  - Endpoint: PUT /api/staffs/
  - Updates staff details based on the provided JSON payload.

### Company Management
- **Register New Companies**
  - Endpoint: POST /api/companies/
  - Registers new companies with the provided information.

- **List All Companies**
  - Endpoint: GET /api/companies/
  - Retrieves a list of all registered companies.

- **Update Company Detail**
  - Endpoint: PUT /api/companies/
  - Updates company details based on the provided JSON payload.

### Application Management
- **List All Applications**
  - Endpoint: GET /api/applications/
  - Retrieves a list of all job applications.

- **Apply (Create New Application)**
  - Endpoint: POST /api/applications/
  - Submits a new job application with the specified details.

- **Delete Application**
  - Endpoint: DELETE /api/applications/
  - Deletes one or more job applications based on the provided JSON payload.

- **List All Applications by Job**
  - Endpoint: GET /api/applications/job/53
  - Retrieves a list of job applications for a specific job ID.

- **List All Applications by Student**
  - Endpoint: GET /api/applications/student/4
  - Retrieves a list of job applications for a specific student ID.

- **List All Applications by Company and Student**
  - Endpoint: GET /api/applications/company/:companyId/student/:studentId
  - Retrieves a list of job applications filtered by company and student.

- **List All Applications by Company**
  - Endpoint: GET /api/applications/company/2
  - Retrieves a list of job applications filtered by company ID.

- **Update Application Status**
  - Endpoint: PUT /api/applications/status
  - Updates the status of a job application based on the provided JSON payload.