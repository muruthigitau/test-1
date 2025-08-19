```mermaid
flowchart TD
    A["Visitor opens portal"] --> B["Choose: Register / Login"]
    B --> C{"Has Account?"}
    C -- No --> D["Select Role: Member or Volunteer"]
    D --> E["Sign Up Form: Personal, Contact, Role Details"]
    E --> F["Create Account - Pending/Inactive"]
    F -- Member --> G["Pay Membership Fee (M-PESA/Card)"]
    G --> H{"Payment Success?"}
    H -- Yes --> I["Activate Member Account"]
    H -- No --> J["Keep Status: Pending/Unpaid"]
    F -- Volunteer --> K["Submit for Review / Auto-Activate"]
    C -- Yes --> L["Login"]
    L --> M{"Role?"}
    M -- Member --> N["Member Dashboard: Membership, Expiry, Status"]
    N --> O["Renew Membership → Payment"]
    O --> I
    M -- Volunteer --> V["Volunteer Dashboard: Assignments, Events, Profile"]
    K --> V
    V --> V1["Profile Completion: Skills, Availability, Docs"]
    V1 --> V2["Verification: Email, ID, Phone"]
    V2 -- Pass --> V3["Screening / Background Check"]
    V2 -- Fail --> R1["Send Rejection Notification"]
    V3 -- Approved --> V4["Add to Volunteer Pool"]
    V4 --> V5["Assign Induction Course (LMS)"]
    V5 --> V6{"Pass Quiz/Assessments?"}
    V6 -- No --> V5
    V6 -- Yes --> V7["Certificate Issued"]
    V7 --> V8["Match Skills & Availability"]
    V8 --> V9["Deploy to Role / Event / Project"]
    V9 --> V10["Orientation & Supervisor Assigned"]
    V10 --> V11["Active Volunteer: Task Allocation & Effort Logging"]
    V11 --> V12["Attendance Tracking & Reporting"]
    V12 --> V13["Ongoing Communication & Updates"]
    V13 --> V14["Periodic Feedback Collection"]
    V14 --> V15["Skills & Experience Updates"]
    V9 -.-> X1["Expense Claim Submission"] & X2["Advance Request"]
    X1 --> X3["Supervisor Review & Approval"]
    X2 --> X3
    X3 --> X4{"Approved?"}
    X4 -- Yes --> X5["Disbursement (M-PESA / Finance System - Navision)"]
    X4 -- No --> X6["Notify Rejection"]
    V15 --> V16["Generate Certificates / Recognition Letters"]
    V16 --> V17["Performance Review"]
    V17 -- Continue --> V9
    V17 -- Exit --> R["Exit Process Initiated"]
    R --> R2["Final Feedback & Exit Interview"]
    R2 --> R3["Deactivate Account"]
    R3 --> R4["Archive Records for Reporting"]


```
