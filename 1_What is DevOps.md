> ⚠️ **Best Viewing Experience:** Please open this file in **Microsoft Edge** for the best Mermaid diagram rendering experience.

# What is DevOps?

- There are two terms:
  1. Dev = Developmen (process of building software applications)
     > developer's primary responsibility is to build and improve the application.
  2. Ops = Operations (is about running and maintaining software applications.)
     1. Deploying applications to servers.
     2. Managing servers and infrastructure.
     3. Configuring networks.
     4. Monitoring application performance.
     5. Managing security.
     6. Handling application failures.
        > The operations team's responsibility is to ensure applications run reliably.
- Why did we need DevOps?
  > ***Assume:***  
  >  The development team builds an application and says:  
  >  "Our application works perfectly on our computers. We've completed development. Deploy it!"
  >  The operations team deploys it, but problems appear:
  > - Server configuration is incorrect.
  > - The application crashes.
  > - Difficult rollback when something breaks.
  > - No proper monitoring or feedback.
    > Both Teams have to meet for issues or bugs, if it resolve there might be chance for new errors, again they have to scheduale meeting and discuss the issues which take time efforts and more important client/user satisfaction so, we needed a better way for development and operations to work together.  
    > ➡️ That's where ***DevOps*** comes in.
- **_DevOps is a combination of practices, cultural principles, and tools that bring Development and Operations teams together to build, test, deploy and maintain software faster and more reliably._**

    | DevOps Practice                  | Description                                         |
    | -------------------------------- | --------------------------------------------------- |
    | Culture                        | Teams collaborate instead of working in isolation.  |
    | Automation                     | Reduce repetitive manual work.                      |
    | Continuous Integration         | Frequently integrate and validate code changes.     |
    | Continuous Delivery/Deployment | Make software releases more reliable and efficient. |
    | Monitoring                     | Observe application health and performance. |

### Without Automation (Manual Workflow)

```mermaid
flowchart TD
    A["1. Write Code"] --> B["2. Test Application"]
    B --> C["3. Upload Code to Server"]
    C --> D["4. Install Dependencies"]
    D --> E["5. Configure Server"]
    E --> F["6. Start Application"]
    F --> G["7. Check Whether Everything Works"]
```

### With DevOps (Automated Workflow)

```mermaid
flowchart TD
    A["1. PLAN<br/>Decide what to develop"] --> B["2. CODE<br/>Write application code"]
    B --> C["3. BUILD<br/>Prepare application"]
    C --> D["4. TEST<br/>Automatically run tests"]
    D --> E["5. DEPLOY<br/>Release application to server"]
    E --> F["6. OPERATE<br/>Keep application running"]
    F --> G["7. MONITOR<br/>Observe errors and performance"]

    G -.->|"Feedback for improvements"| A
```

## Simplified DevOps Automation Pipeline

```mermaid
flowchart LR
    A["Developer"] --> B["Git / GitHub"]
    B --> C["CI/CD Pipeline"]
    C --> D["Build"]
    D --> E["Automated Testing"]
    E --> F["Deployment"]
    F --> G["Production Server"]
    G --> H["Monitoring"]

    H -.->|"Feedback"| A
```

> DevOps doesn't simply mean making developers and operations teams work together.
> It also involves:
> - Automating repetitive tasks.
> - Standardizing environments.
> - Improving deployment processes.
> - Monitoring applications.
> - Continuously improving software delivery.

## What Tools Are Used in DevOps? (Basic Tools)

```mermaid
mindmap
  root((DevOps Tools))
    Version Control
      Git
      GitHub
    Operating Systems
      Linux
    Cloud Computing
      AWS
      Azure
    Containers
      Docker
    Container Orchestration
      Kubernetes
    CI/CD
      Jenkins
      GitHub Actions
    Basic Foundations
      Linux Commands
      Networking
      Command Line
```

## Traditional Software Development vs DevOps

1. Traditional approach

    ```mermaid
    flowchart LR
        A["Developer"] -->|"Handover"| B["Operations Team"]

        style A fill:#2563eb,color:#ffffff,stroke:#ffffff
        style B fill:#16a34a,color:#ffffff,stroke:#ffffff
    ```

    > What problems could happen?
    > - Developers and operations teams communicate poorly.
    > - Deployment is mostly manual.
    > - Deployment takes a long time.
    > - Problems are discovered late.
    > - Responsibility for failures becomes unclear.
    > For example, developers might release a new feature, but operations might not know what server configuration needs to change.

2. DevOps approach

    ![alt text](./images/image-3.png)
    > Instead of treating deployment as something that happens only after development is finished, teams work together continuously.

```mermaid
flowchart TD
    A["Developer writes application code"]
    B["Push code to GitHub"]
    C["CI/CD Pipeline starts"]
    D["Build Application"]
    E["Run Automated Tests"]
    F["Deploy Application"]
    G["Monitor Application"]
    H["Feedback to Developer"]

    A --> B --> C --> D --> E --> F --> G --> H

    subgraph DevOps["DevOps Engineer Responsibilities"]
        C
        D
        E
        F
        G
    end

    style A fill:#2563eb,color:#ffffff
    style B fill:#2563eb,color:#ffffff
    style C fill:#16a34a,color:#ffffff
    style D fill:#16a34a,color:#ffffff
    style E fill:#16a34a,color:#ffffff
    style F fill:#16a34a,color:#ffffff
    style G fill:#16a34a,color:#ffffff
    style H fill:#2563eb,color:#ffffff
```

### Understanding the Roles

- **Developer:** Writes application code and pushes it to GitHub.
- **DevOps Engineer:** Automates building, testing, deployment, infrastructure, and monitoring.
- **Feedback:** Monitoring results help developers identify and fix problems.

### Important

DevOps doesn't mean developers stop handling operations or that DevOps engineers only start after coding. Both teams collaborate throughout the software lifecycle.

Imagine a company is starting a new web application project.

  1. Project starts: Developers and DevOps engineers begin working together.

  2. DevOps prepares infrastructure: Sets up GitHub repository integration, servers, cloud environments, and deployment requirements.

  3. DevOps writes CI/CD pipeline: Creates a pipeline using GitHub Actions, Jenkins, etc.

  4. Developer writes application code: Pushes code to GitHub.

  5. Pipeline triggers automatically: Builds, tests, and potentially deploys the application.

## 1. What is CI/CD?

CI/CD stands for:

- **CI = Continuous Integration**
- **CD = Continuous Delivery / Continuous Deployment**

CI/CD is a set of practices that helps development teams automate the process of integrating code changes, testing applications, preparing releases and deploying applications.

Let's understand each concept separately.

---

## 2. Continuous Integration (CI)

Imagine you're working on a team of three developers.

All three developers are working on the same application, but each developer is responsible for a different feature.

### Three Developers Working on One Project

| Developer | Responsibility |
|---|---|
| Developer 1 | Login Feature |
| Developer 2 | Chat Feature |
| Developer 3 | Profile Feature |

All developers work on their respective features and push their code changes to a shared Git repository.

### How Continuous Integration (CI) Works

```mermaid
flowchart TD
    A["Shared Application Project"]

    A --> B["Developer 1<br/>Login Feature"]
    A --> C["Developer 2<br/>Chat Feature"]
    A --> D["Developer 3<br/>Profile Feature"]

    B --> E["Push Code to GitHub"]
    C --> E
    D --> E

    E --> F["Shared Git Repository"]
    F --> G["Automated CI Pipeline"]

    G --> H["Build Application"]
    H --> I["Run Automated Tests"]
    I --> J["Validate Changes"]

    J --> K{"All Checks Passed?"}

    K -->|"Yes"| L["Changes Successfully Integrated"]
    K -->|"No"| M["Report Errors to Developers"]

    M -.->|"Fix and Push Again"| E

    style A fill:#64748b,color:#ffffff
    style F fill:#2563eb,color:#ffffff
    style G fill:#16a34a,color:#ffffff
    style L fill:#16a34a,color:#ffffff
    style M fill:#dc2626,color:#ffffff
```

### What happens in this workflow?

1. **Developers work on different features:** Each developer works on a separate part of the application.
2. **Push code to GitHub:** Developers commit and push their changes to the shared repository.
3. **CI pipeline starts:** Whenever new code is pushed, an automated CI pipeline can start.
4. **Build application:** The pipeline prepares the application for testing.
5. **Run automated tests:** Tests check whether the new changes work correctly.
6. **Validate changes:** The pipeline checks whether the changes introduce problems.
7. **Report results:** If tests fail, developers receive feedback and fix the problems.

### Why do we need CI?

Imagine:

- Developer 1 changes the login functionality.
- Developer 2 changes the registration functionality.
- Developer 1 accidentally introduces a bug that breaks registration.

Without automated testing, this problem might remain unnoticed until someone manually tests the application.

With Continuous Integration, automated tests can detect this problem early.

**Remember:** Continuous Integration helps developers integrate code frequently and detect problems early instead of waiting until the entire application is finished.

---

## 3. Continuous Delivery (CD)

Now imagine the CI pipeline has successfully built and tested your application.

What's next?

You need to prepare the application for deployment.

### What happens in Continuous Delivery?

1. Build the application.
2. Run automated tests.
3. Prepare the release.
4. Store or publish the release artifact.
5. Keep the application ready for production deployment.

Continuous Delivery means that the application is always kept in a deployable state.

The production deployment can require manual approval or a manual release trigger.

### Continuous Delivery vs Continuous Deployment

```mermaid
flowchart TD
    A["Developer Writes Code"]
    B["Push Code to GitHub"]
    C["CI Pipeline Starts"]
    D["Build Application"]
    E["Run Automated Tests"]
    F{"All Tests Passed?"}

    A --> B --> C --> D --> E --> F

    F -->|"No"| X["Fix Errors and Push Again"]
    X --> B

    F -->|"Yes"| G["Prepare Release"]

    G --> H["Continuous Delivery"]
    G --> I["Continuous Deployment"]

    H --> J["Manual Approval Required"]
    J --> K["Deploy to Production"]

    I --> L["Automatic Deployment"]
    L --> M["Deploy to Production"]

    style H fill:#2563eb,color:#ffffff
    style I fill:#16a34a,color:#ffffff
    style J fill:#d97706,color:#ffffff
    style L fill:#16a34a,color:#ffffff
    style K fill:#16a34a,color:#ffffff
    style M fill:#16a34a,color:#ffffff
    style X fill:#dc2626,color:#ffffff
```

---

## 4. Continuous Deployment (CD)

Continuous Deployment takes automation one step further.

Once code successfully passes the required automated checks, it is automatically deployed to production without requiring manual release approval.

### What happens in Continuous Deployment?

1. Developer pushes code to GitHub.
2. CI/CD pipeline starts automatically.
3. Application is built.
4. Automated tests are executed.
5. If all required checks pass, deployment starts automatically.
6. The new application version becomes available in production.

### Delivery vs Deployment

| Continuous Delivery | Continuous Deployment |
|---|---|
| Automatically prepares releases. | Automatically releases to production. |
| Production release may require approval. | No manual production approval is required. |
| Human can control release timing. | Successful changes are released automatically. |

### Important

- **Continuous Delivery:** The application is ready for production, but a human may need to approve or trigger the release.
- **Continuous Deployment:** The application is automatically released to production after successfully passing the required checks.

**Remember:** Continuous Deployment is a further level of automation beyond Continuous Delivery.

---

## 5. CI/CD Tools and Their Responsibilities

Different tools help us implement CI/CD.

Each tool has a different responsibility.

### Tools Used in CI/CD

```mermaid
mindmap
  root((CI/CD Tools))
    Version Control
      Git
      GitHub
    CI/CD Automation
      GitHub Actions
      Jenkins
    Containerization
      Docker
```

### Understanding the Tools

**1. Git**
- Tracks changes in source code.
- Helps developers manage different versions of their code.
- Allows developers to create branches and merge changes.

**2. GitHub**
- Hosts Git repositories.
- Allows developers to collaborate on projects.
- Stores application source code.

**3. GitHub Actions**
- Automates development workflows.
- Can automatically build and test applications.
- Can automate application deployment.

**4. Jenkins**
- An automation server used for CI/CD.
- Executes automated build, testing, and deployment jobs.
- Supports different plugins and integrations.

**5. Docker**
- Packages applications and their dependencies into containers.
- Helps applications run consistently across different environments.
- Can be integrated into CI/CD pipelines.

---

## 6. Complete CI/CD Workflow

Now let's connect everything we have learned into one practical workflow.

### Complete CI/CD Workflow

```mermaid
flowchart TD
    A["Developer Writes Code"] --> B["Git: Track Changes"]
    B --> C["GitHub: Push Code"]
    C --> D["CI/CD Tool: GitHub Actions or Jenkins"]
    D --> E["Build Application"]
    E --> F["Run Automated Tests"]
    F --> G{"Tests Passed?"}

    G -->|No| H["Report Errors"]
    H --> A

    G -->|Yes| I["Prepare Release"]
    I --> J{"Release Strategy"}

    J -->|Continuous Delivery| K["Manual Approval"]
    K --> L["Deploy to Production"]

    J -->|Continuous Deployment| M["Automatic Deployment"]
    M --> L

    L --> N["Production Environment"]
    N --> O["Monitor Application"]

    style D fill:#2563eb,color:#ffffff
    style G fill:#d97706,color:#ffffff
    style K fill:#d97706,color:#ffffff
    style M fill:#16a34a,color:#ffffff
    style N fill:#16a34a,color:#ffffff
    style O fill:#16a34a,color:#ffffff
```

### Understanding the Complete Workflow

1. **Developer writes code:** Developer creates or modifies application features.
2. **Git tracks changes:** Git tracks modifications and manages code versions.
3. **Push code to GitHub:** Developer pushes changes to the remote repository.
4. **CI/CD tool starts:** GitHub Actions or Jenkins detects the configured event and starts the pipeline.
5. **Build application:** The application is prepared for execution.
6. **Run automated tests:** The pipeline checks whether the application works correctly.
7. **Check test results:** If tests fail, errors are reported to developers. If tests pass, the workflow continues.
8. **Prepare release:** The application is prepared for deployment.
9. **Choose release strategy:**
   - Continuous Delivery: Release may require manual approval.
   - Continuous Deployment: Release happens automatically.
10. **Deploy application:** The application is deployed to the production environment.
11. **Monitor application:** The team monitors application performance, errors, and availability.

**Note:** Docker can be integrated into the build and deployment stages to package applications into containers. However, Docker is optional; CI/CD does not require it.

---

## 7. Important Concepts to Remember

| Concept | Main Responsibility |
|---|---|
| CI | Frequently integrate and test code changes. |
| Continuous Delivery | Keep the application ready for production release. |
| Continuous Deployment | Automatically release successful changes to production. |
| Git | Track and manage code changes. |
| GitHub | Host and collaborate on Git repositories. |
| GitHub Actions | Automate CI/CD workflows. |
| Jenkins | Automate build, testing, and deployment processes. |
| Docker | Package applications into containers. |

### Final Summary

- **CI:** Integrate code frequently and test it automatically.
- **Continuous Delivery:** Prepare releases so they are ready for production deployment.
- **Continuous Deployment:** Automatically deploy successful changes to production.
- **CI/CD Tools:** Help automate building, testing, and deploying applications.

**The main goal of CI/CD is to reduce manual work, detect problems early, and deliver software more reliably and efficiently.**

> - Continuous Delivery: Code is automatically built, tested, and prepared for production, but a human may need to approve the production release.
> - Continuous Deployment: Code is automatically built, tested, and deployed to production without manual approval.
**The main difference:** Delivery keeps the application ready to deploy; Deployment automatically deploys it to production.

### Game Update CI/CD Workflow

```mermaid
flowchart TD
    A["Developers Create Features"]

    A --> B["Develop New Theme"]
    A --> C["Develop New Skins"]

    B --> D["Push Code to GitHub"]
    C --> D

    D --> E["CI: Build Application & Run Automated Tests"]

    E --> F{"Build and Tests Passed?"}

    F -->|"No"| G["Report Errors to Developers"]
    G --> A

    F -->|"Yes"| H["CD: Deploy to Test Environment"]

    H --> I["QA Team Performs Manual Testing"]

    I --> J{"QA Tests Passed?"}

    J -->|"No"| K["Report Bugs to Developers"]
    K --> A

    J -->|"Yes"| L["Approval for Production Release"]

    L --> M["Deploy to Production"]

    M --> N["Players Receive Game Update"]

    style E fill:#2563eb,color:#ffffff
    style H fill:#f59e0b,color:#000000
    style M fill:#16a34a,color:#ffffff
    style N fill:#16a34a,color:#ffffff
    style G fill:#dc2626,color:#ffffff
    style K fill:#dc2626,color:#ffffff
```

# DevOps Lifecycle

```mermaid
flowchart TD
    A["1. PLAN<br/>Decide what needs to be developed"]
    B["2. CODE<br/>Write application code"]
    C["3. BUILD<br/>Prepare runnable application"]
    D["4. TEST<br/>Check application for bugs"]
    E["5. RELEASE<br/>Prepare and approve release"]
    F["6. DEPLOY<br/>Make application available"]
    G["7. OPERATE & MONITOR<br/>Run application and observe its health"]

    A --> B --> C --> D --> E --> F --> G
    G -.->|"Feedback and improvements"| A

    style A fill:#2563eb,color:#ffffff
    style B fill:#2563eb,color:#ffffff
    style C fill:#0891b2,color:#ffffff
    style D fill:#0891b2,color:#ffffff
    style E fill:#d97706,color:#ffffff
    style F fill:#16a34a,color:#ffffff
    style G fill:#16a34a,color:#ffffff
```

## DevOps Lifecycle and Tools

```mermaid
flowchart TD
    A["1. PLAN<br/>Jira"]
    B["2. CODE<br/>VS Code, Git"]
    C["3. BUILD<br/>Maven, npm"]
    D["4. TEST<br/>Jest, Selenium"]
    E["5. RELEASE<br/>Jenkins, GitHub Actions"]
    F["6. DEPLOY<br/>Docker, Kubernetes"]
    G["7. OPERATE<br/>AWS"]
    H["8. MONITOR<br/>Prometheus, Grafana"]

    A --> B --> C --> D --> E --> F --> G --> H
    H -.->|"Feedback"| A

    style A fill:#2563eb,color:#ffffff
    style B fill:#2563eb,color:#ffffff
    style C fill:#0891b2,color:#ffffff
    style D fill:#0891b2,color:#ffffff
    style E fill:#d97706,color:#ffffff
    style F fill:#16a34a,color:#ffffff
    style G fill:#16a34a,color:#ffffff
    style H fill:#16a34a,color:#ffffff
```

**Important notes:**

- The lifecycle is continuous, not a one-time process.
- Monitoring provides feedback that helps teams plan improvements.
- Tools can overlap across multiple stages. For example, Jenkins and GitHub Actions can support building, testing, and deployment.

# How Git Works Internally

Before learning Git commands, we need to understand four important concepts:
- Working Directory
- Staging Area
- Local Repository
- Remote Repository

1. Working Directory
  The Working Directory is the folder on your computer where you create and modify project files.
  For example:
  ```bash
  chat-app/
├── server.js
├── package.json
└── README.md
  ```

> When you create or modify these files, you're working in the Working Directory.
2. Staging Area
  The Staging Area is where you select the changes you want to include in your next commit.
  For example, imagine you modified three files:
  - server.js
  - package.json
  - README.md
  But you only want to save changes to `server.js` and `package.json`. You can select those two files for staging. Think of staging as preparing changes before saving to VCS.
4. Local Repository
  The Local Repository stores your committed changes and their history on your computer.
  A commit is essentially a saved snapshot of your project at a particular point in time.
  ```bash
  Commit 1: Initial project
  Commit 2: Added authentication
  Commit 3: Added Socket.IO
  Commit 4: Fixed login bug
  ```
5. Remote Repository
  A Remote Repository is a Git repository hosted somewhere else, usually on a platform such as GitHub.
  It allows developers to share code and collaborate.
  Your computer 🔜 GitHub repository.
> **Git** manages and tracks code changes. **GitHub** hosts your Git repositories. **CI/CD** tools can monitor those repositories and automatically execute build and test processes when developers push code.

# How Git Connects with CI/CD

You're developing your chat application using Node.js.
You make a change to `server.js` and push your code to GitHub.
What happens next?
Without CI/CD, you might have to manually:
1. Download the updated code.
2. Install dependencies.
3. Run tests.
4. Deploy the application.

With CI/CD, we can automate these steps.

#### Which tool performs this automation?

`GitHub Actions` allows you to automate workflows directly inside your GitHub repository.

You can configure it to:
- Run whenever you push code.
- Install project dependencies.
- Run tests.
- Build your application.
- Deploy your application.

```yaml
on:
  push:
    branches:
      - main
```

This means:
> Whenever someone pushes code to the main `branch`, the workflow starts.

**Next Topic:** [Linux](https://github.com/MuhammadMusabYaqoob/DevOps-Notes/blob/main/2_OS(Linux)_part_1.md)
