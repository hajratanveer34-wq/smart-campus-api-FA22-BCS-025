\# Fixes



Hajra Tanveer - FA22-BCS-025



\## Bug 1: App did not start



\- File: src/models/ServiceRequest.js

\- Why it happened: A missing comma caused a syntax error and stopped the app from starting.

\- Fix: I added the missing comma.



\## Bug 2: Students could use admin routes



\- File: src/middleware/auth.js

\- Why it happened: The wrong operator (=) allowed every user to pass the admin check.

\- Fix: I replaced it with === to check the user's actual role.



\## Bug 3: Password hash returned in responses



\- File: src/models/User.js

\- Why it happened: The API was sending password hashes along with user information.

\- Fix: I added a toJSON function to hide passwords from responses.



\## Bug 4: Students could view other students' requests



\- File: src/routes/requests.js

\- Why it happened: There was no check to confirm who owned the request.

\- Fix: I added an ownership check so only the owner or an admin can view it.



\## Bug 5: Request status could skip steps



\- File: src/utils/workflow.js

\- Why it happened: Admins could move requests directly to later statuses.

\- Fix: I changed the condition to allow only the next step in the workflow.



\## Bug 6: Statistics counted closed requests



\- File: src/routes/requests.js

\- Why it happened: Closed requests were incorrectly included in unresolved statistics.

\- Fix: I updated the query to count only Submitted, Assigned and In Progress requests.



\## Bug 7: Error handler leaked details and returned wrong status codes



\- File: src/middleware/errorHandler.js

\- Why it happened: The error handler exposed internal details and returned incorrect status codes.

\- Fix: I removed stack traces and added proper status codes for different errors.



\## Warning: Duplicate Mongoose index



\- File: src/models/User.js

\- Why it happened: The email index was being created twice.

\- Fix: I removed the extra index declaration to avoid duplication.

