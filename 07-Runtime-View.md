**Runtime View for Compass App**

**Motivation:**
Understanding how the building blocks of the Compass App perform their jobs and communicate at runtime is essential. This runtime view helps communicate the architecture to stakeholders who may find static models (such as the building block view or deployment view) less accessible. By capturing and documenting representative scenarios, we illustrate the concrete behavior and interactions of the system’s components.

**Important Use Cases:**

1. **Track Time (Use Case 01):**
    - **Scenario:** Participant or social worker tracks time.
    - **Steps:**
        1. Participant or social worker fills out the time tracking form on the frontend (React/Next.js).
        2. Frontend sends the time entry data to the backend (Java Spring Boot) via a REST API.
        3. Backend validates the data.
            - If validation fails, backend returns an error message to the frontend.
            - If validation succeeds, backend saves the data to the PostgreSQL database.
        4. Backend returns a success response to the frontend.
        5. Frontend updates the UI to reflect the new time entry.
    - **Diagram:** Sequence diagram illustrating the time tracking process.

![track_time_01](https://github.com/ZHAW-PM4-Compass/compass/assets/100800711/94c40035-4956-45b3-bf96-584b1917f0f7)

2. **Confirm Tracked Time (Use Case 02):**
    - **Scenario:** Social worker or admin confirms a participant's tracked time.
    - **Steps:**
        1. Social worker or admin views unconfirmed time entries on the frontend.
        2. Social worker or admin selects a time entry and confirms it.
        3. Frontend sends the confirmation action to the backend via a REST API.
        4. Backend updates the time entry status in the PostgreSQL database.
        5. Backend returns a success response to the frontend.
        6. Frontend updates the UI to reflect the confirmed status.
    - **Diagram:** Sequence diagram illustrating the confirmation process.

![confirm_time_02](https://github.com/ZHAW-PM4-Compass/compass/assets/100800711/7be7ddaf-af94-47c7-8392-03e21f44df21)

**Interactions at Critical External Interfaces:**

1. **Integration with Auth0:**
    - **Scenario:** User authentication via Auth0.
    - **Steps:**
        1. User attempts to log in on the frontend.
        2. Frontend redirects the user to Auth0 for authentication.
        3. User enters credentials and Auth0 verifies them.
        4. Auth0 returns an authentication token to the frontend.
        5. Frontend uses the token for subsequent API requests to the backend.
    - **Diagram:** Sequence diagram illustrating the authentication process.

![auth_03](https://github.com/ZHAW-PM4-Compass/compass/assets/100800711/b0d22975-a3dc-4962-9318-91de5ba6d896)

**Operation and Administration:**

1. **Launch and Start-Up:**
    - **Scenario:** Starting the Compass App.
    - **Steps:**
        1. Docker containers for the frontend and backend are launched using Kubernetes.
        2. Kubernetes orchestrates the creation of pods for each container.
        3. Backend connects to the PostgreSQL database.
        4. Frontend connects to the backend services.
        5. Application health checks are performed.
        6. Application is marked as ready and accessible to users.
    - **Diagram:** Activity diagram illustrating the start-up process.

![start_04](https://github.com/ZHAW-PM4-Compass/compass/assets/100800711/fb2c4d06-a2fe-4161-b5f4-b94625e9c25e)

2. **Stop:**
    - **Scenario:** Stopping the Compass App.
    - **Steps:**
        1. Kubernetes sends termination signals to the frontend and backend pods.
        2. Pods gracefully shut down, completing any in-progress requests.
        3. Docker containers are stopped.
        4. System resources are freed.
    - **Diagram:** Activity diagram illustrating the stop process.

![stop_05](https://github.com/ZHAW-PM4-Compass/compass/assets/100800711/1cebe56e-4aac-4adc-ad72-ca9c0e53f14b)

**Error and Exception Scenarios:**

1. **Database Connection Failure:**
    - **Scenario:** Backend fails to connect to PostgreSQL database.
    - **Steps:**
        1. Backend attempts to connect to the PostgreSQL database.
        2. Connection fails due to network issues or database unavailability.
        3. Backend logs the error and retries the connection after a predefined interval.
        4. If the issue persists, backend raises an alert and notifies the admin.
        5. Admin investigates and resolves the database issue.
        6. Backend successfully reconnects and resumes normal operations.
    - **Diagram:** Sequence diagram illustrating the error handling process.

![db_06](https://github.com/ZHAW-PM4-Compass/compass/assets/100800711/d3d46a3f-6268-4e91-b396-aba7ace95ff3)

By documenting these representative scenarios, we provide a clear understanding of how the Compass App’s building blocks interact at runtime, ensuring a comprehensive grasp of the system's behavior for all stakeholders.