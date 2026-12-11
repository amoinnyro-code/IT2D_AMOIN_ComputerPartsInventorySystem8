# System Process & Program Flowchart
**Project:** Computer Parts Inventory System  
**Source:** `master` branch of this repository  
**Implementation reviewed:** `Main.java`, `Authentication.java`, `AdminMenu.java`, `DatabaseInitializer.java`, `DatabaseConnection.java`, and `ActivityLogDao.java`.

> **Accuracy note:** The current repository version does not yet implement computer-part CRUD, stock-in/stock-out, inventory reports, low-stock alerts, or separate Inventory Staff/Manager workflows. The flowchart below documents only the execution paths that exist in the committed Java source. Do not present the missing inventory functions as implemented.

## Flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Main.main]
    B --> C[DatabaseInitializer.initializeDatabase]
    C --> D[Open SQLite connection]
    D --> E[Create users table if not exists]
    E --> F[Create activity_logs table if not exists]
    F --> G{Database initialization successful?}
    G -- Yes --> H[Print initialization success]
    G -- No --> I[Catch SQLException and print error]
    H --> J[Create Authentication]
    I --> J
    J --> K[Authentication.start]
    K --> L[Display main menu: Login / Register / Exit]
    L --> M{Input is an integer?}
    M -- No --> N[Print invalid input; clear line]
    N --> L
    M -- Yes --> O{Selected option}
    O -- 1 Login --> P[Prompt for username and password]
    O -- 2 Register --> R[Prompt for username and password]
    O -- 3 Exit --> S[Print goodbye]
    S --> T([Terminate application])
    O -- Other --> U[Print invalid option]
    U --> L

    P --> V{Credentials equal hardcoded admin/admin123?}
    V -- Yes --> W[Print admin login success]
    W --> X[ActivityLogDao.logAction: ADMIN LOGIN]
    X --> Y[Create AdminMenu]
    Y --> Z[AdminMenu.displayAuditLogMenu]
    V -- No --> AA[Authentication.authenticateUserFromDb]
    AA --> AB[Query users by username and password]
    AB --> AC{Matching user found?}
    AC -- No --> AD[Print invalid credentials]
    AD --> L
    AC -- Yes --> AE{User status is APPROVED?}
    AE -- No --> AF[Print account status; approval required]
    AF --> L
    AE -- Yes --> AG[Print user login success]
    AG --> AH[ActivityLogDao.logAction: USER LOGIN]
    AH --> L

    R --> AI[Insert user with role USER and status PENDING]
    AI --> AJ{Insert successful?}
    AJ -- No --> AK[Print registration failure]
    AK --> L
    AJ -- Yes --> AL[Read generated user ID]
    AL --> AM[Print registration success and PENDING status]
    AM --> AN[ActivityLogDao.logAction: REGISTER]
    AN --> L

    Z --> AO[Display admin control panel]
    AO --> AP{Menu input is an integer?}
    AP -- No --> AQ[Print invalid input; clear line]
    AQ --> AO
    AP -- Yes --> AR{Admin menu choice}
    AR -- 1 View all logs --> AS[ActivityLogDao.getAllLogs]
    AS --> AT[SELECT activity_logs ordered by timestamp DESC]
    AT --> AU[Render log table or no-logs message]
    AU --> AO
    AR -- 2 Filter logs --> AV[Prompt for User ID]
    AV --> AW{User ID is an integer?}
    AW -- No --> AX[Print invalid User ID]
    AX --> AO
    AW -- Yes --> AY[ActivityLogDao.getLogsByUserId]
    AY --> AZ[SELECT activity_logs WHERE user_id = ?]
    AZ --> BA[Render filtered log table or no-logs message]
    BA --> AO
    AR -- 3 Approve pending accounts --> BB[AdminMenu.approvePendingUsers]
    BB --> BC[Query pending users]
    BC --> BD{Pending-user query succeeds?}
    BD -- No --> BE[Catch SQLException and print error]
    BE --> AO
    BD -- Yes --> BF{Any pending users?}
    BF -- No --> BG[Print no pending accounts]
    BG --> AO
    BF -- Yes --> BH[Display pending users; prompt for ID or 0]
    BH --> BI{Valid integer?}
    BI -- No --> AO
    BI -- Yes --> BJ{Entered ID is 0?}
    BJ -- Yes --> AO
    BJ -- No --> BK[Update selected pending user to APPROVED]
    BK --> BL{Rows updated?}
    BL -- Yes --> BM[Print approval success]
    BM --> BN[ActivityLogDao.logAction: USER_APPROVED]
    BN --> AO
    BL -- No --> BO[Print invalid ID or already approved]
    BO --> AO
    AR -- 4 Logout --> BP[ActivityLogDao.logAction: ADMIN LOGOUT]
    BP --> BQ[Print logging out]
    BQ --> L
    AR -- Other --> BR[Print invalid option]
    BR --> AO
```

## Execution notes

1. **Application entry:** `Main.main()` initializes the SQLite tables, then starts the authentication menu.
2. **Database setup:** The initializer creates only `users` and `activity_logs`. The SQLite file is `computer_parts_inventory.db`.
3. **Authentication:** The administrator path is hardcoded as username `admin` and password `admin123`. Other users are checked against the `users` table and can proceed only when their status is `APPROVED`.
4. **Registration:** New accounts are inserted with role `USER` and status `PENDING`; successful registration attempts to write a `REGISTER` audit entry.
5. **Admin menu:** The implemented options are viewing all activity logs, filtering logs by user ID, approving pending accounts, and logging out.
6. **Audit logging:** `ActivityLogDao.logAction()` inserts parameterized values into `activity_logs`. The DAO also provides methods to retrieve all logs or logs for one user.

## Important code issues found in the current repository

These issues affect whether some branches complete successfully; they are not assumptions added to the diagram:

- `DatabaseInitializer` creates `users.id`, but `AdminMenu.approvePendingUsers()` selects and updates `users.user_id`. That column is not created by the initializer, so the pending-user query/approval path can fail with an SQL error.
- The hardcoded administrator audit calls use user ID `1`; the current initializer does not insert a guaranteed administrator row.
- `DatabaseConnection.getConnection()` does not enable SQLite foreign-key enforcement, and the current `activity_logs` table definition does not declare a foreign key.
- A normal approved user is logged in, but the current code returns to the authentication menu; it does not route to an inventory-user menu.
- No computer-part inventory table or inventory operation appears in the current committed Java source.

## Source files reviewed

- `src/main/java/com/inventory/Main.java`
- `src/main/java/com/inventory/ui/Authentication.java`
- `src/main/java/com/inventory/ui/AdminMenu.java`
- `src/main/java/com/inventory/dao/DatabaseInitializer.java`
- `src/main/java/com/inventory/dao/DatabaseConnection.java`
- `src/main/java/com/inventory/dao/ActivityLogDao.java`
- `src/main/java/com/inventory/model/User.java`
- `src/main/java/com/inventory/model/ActivityLog.java`
