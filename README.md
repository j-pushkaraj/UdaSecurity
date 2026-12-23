<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=soft&color=0:090a0f,55:111827,100:1e293b&height=175&section=header&text=UdaSecurity&fontSize=38&fontColor=f8fafc&fontAlignY=42&desc=Modular%20Java%2017%20Home%20Security%20and%20AWS%20Rekognition%20Platform&descColor=94a3b8&descAlignY=66&descSize=15&animation=fadeIn" width="100%" alt="UdaSecurity Banner" />

  <br/>

  <!-- Tech Stack Badges -->
  <a href="https://openjdk.org/"><img src="https://img.shields.io/badge/Java-17_JPMS-1E293B?logo=openjdk&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="Java 17 JPMS" /></a>
  <a href="https://maven.apache.org/"><img src="https://img.shields.io/badge/Maven-Multi--Module-1E293B?logo=apachemaven&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="Maven Multi-Module" /></a>
  <a href="https://aws.amazon.com/rekognition/"><img src="https://img.shields.io/badge/AWS_Rekognition-SDK_2.20-1E293B?logo=amazonaws&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="AWS Rekognition" /></a>
  <a href="https://junit.org/junit5/"><img src="https://img.shields.io/badge/JUnit_5_%26_Mockito-29_Tests-1E293B?logo=junit5&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="JUnit 5 & Mockito" /></a>
  <img src="https://img.shields.io/badge/JaCoCo_Coverage-100%25-1E293B?logo=checkmarx&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="100% Coverage" />
  <img src="https://img.shields.io/badge/SpotBugs-0_Defects-1E293B?logo=bugsnag&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="SpotBugs 0 Bugs" />

  <br/>

  <!-- GitHub Dynamic Badges -->
  <a href="https://github.com/j-pushkaraj/UdaSecurity/stargazers"><img src="https://img.shields.io/github/stars/j-pushkaraj/UdaSecurity?logo=github&style=flat-square&labelColor=090A0F&logoColor=E2E8F0&color=1E293B" alt="GitHub Stars" /></a>
  <a href="https://github.com/j-pushkaraj/UdaSecurity/network/members"><img src="https://img.shields.io/github/forks/j-pushkaraj/UdaSecurity?logo=github&style=flat-square&labelColor=090A0F&logoColor=E2E8F0&color=1E293B" alt="GitHub Forks" /></a>
  <img src="https://img.shields.io/github/repo-size/j-pushkaraj/UdaSecurity?logo=files&style=flat-square&labelColor=090A0F&logoColor=E2E8F0&color=1E293B" alt="Repo Size" />
  <img src="https://img.shields.io/github/last-commit/j-pushkaraj/UdaSecurity?logo=git&style=flat-square&labelColor=090A0F&logoColor=E2E8F0&color=1E293B" alt="Last Commit" />

  <br/><br/>

  <p>
    <a href="#overview"><b>Overview</b></a> •
    <a href="#features"><b>Features</b></a> •
    <a href="#architecture"><b>Architecture</b></a> •
    <a href="#screenshots"><b>Screenshots</b></a> •
    <a href="#testing-coverage"><b>Testing & Quality</b></a> •
    <a href="#tech-stack"><b>Tech Stack</b></a> •
    <a href="#getting-started"><b>Getting Started</b></a> •
    <a href="#structure"><b>Structure</b></a>
  </p>
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="overview"></a>
## Executive Overview

**UdaSecurity** (Catpoint Security System) is a modular **Java 17** enterprise desktop security platform that monitors physical sensors (`DOOR`, `WINDOW`, `MOTION`), analyzes live camera feeds for feline intrusions via **AWS Rekognition** (with a local offline `FakeImageService` fallback), and orchestrates real-time alarm state transitions through a Swing/MigLayout GUI.

Originally a monolithic application, the codebase was refactored into a **Maven Multi-Module Architecture** (`catpoint-parent` managing decoupled `image` and `security` submodules) enforced by **Java Platform Module System (`module-info.java`)** boundaries, hardened against **SpotBugs 4.8.6** static analysis rules (**0 High/Medium defects**), validated with **29 JUnit 5 & Mockito tests** achieving **100% coverage** on `SecurityService`, and packaged into a self-contained executable fat JAR.

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="features"></a>
## Key Features Matrix

| Pillar | Capability | Technical Implementation |
| :--- | :--- | :--- |
| 🧩 **JPMS Modularity** | Strict Module Encapsulation | `com.udacity.catpoint.image` exports only the `ImageService` contract; `com.udacity.catpoint.security` opens `data` strictly to Gson |
| 👁️ **AI Camera Scanning** | Cloud & Local Cat Detection | `AwsImageService` wraps AWS Rekognition SDK v2.20 (`imageContainsCat` @ 50% confidence) with a zero-credential `FakeImageService` |
| 🚨 **Deterministic State Machine** | Alarm & Arming Orchestration | Clean transitions across `DISARMED`, `ARMED_HOME`, `ARMED_AWAY` and `NO_ALARM`, `PENDING_ALARM`, `ALARM` with observer notifications |
| 🖥️ **Interactive Swing GUI** | Real-Time Sensor & Camera Console | Built with Swing + MigLayout (`CatpointGui`, `ControlPanel`, `DisplayPanel`, `ImagePanel`, `SensorPanel`) |
| 🧪 **100% Core Test Coverage** | Exhaustive JUnit 5 + Mockito Suite | 26 unit/parameterized tests + 3 integration tests verifying all 11 security requirements with JaCoCo `0.8.15` |
| 🛡️ **Zero-Defect Static Hygiene** | SpotBugs 4.8.6 Compliance | Resolved `CT_CONSTRUCTOR_THROW`, `SE_BAD_FIELD_STORE`, static write races, and `ConcurrentModificationException` hazards |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="architecture"></a>
## Modular Architecture & State Machine

### Maven Multi-Module & JPMS Dependency Graph

```mermaid
flowchart TD
    Parent["catpoint-parent (Maven POM)"] --> ImgMod["image module (com.udacity.catpoint.image)"]
    Parent --> SecMod["security module (com.udacity.catpoint.security)"]

    SecMod -->|requires - JPMS| ImgMod
    ImgMod --> ImgSvc["ImageService Interface"]
    ImgSvc --> AwsImg["AwsImageService (AWS Rekognition SDK 2.20)"]
    ImgSvc --> FakeImg["FakeImageService (Local Mock)"]

    SecMod --> App["CatpointApp & CatpointGui (Swing + MigLayout)"]
    App --> Service["SecurityService (Core State Machine)"]
    Service --> Repo["PretendDatabaseSecurityRepositoryImpl (Java Prefs + Gson)"]
    Service -->|notifies| Listeners["StatusListener Panels (Display, Control, Sensor, Image)"]

    style Parent fill:#0f172a,stroke:#64748b,stroke-width:1.5px,color:#f8fafc
    style ImgMod fill:#111827,stroke:#818cf8,stroke-width:1.5px,color:#f8fafc
    style SecMod fill:#1e293b,stroke:#94a3b8,stroke-width:1.5px,color:#f8fafc
    style ImgSvc fill:#0b1120,stroke:#38bdf8,stroke-width:1.5px,color:#f8fafc
    style AwsImg fill:#171c2b,stroke:#a5b4fc,stroke-width:1.5px,color:#f8fafc
    style FakeImg fill:#0f172a,stroke:#64748b,stroke-width:1.5px,color:#f8fafc
    style App fill:#111827,stroke:#818cf8,stroke-width:1.5px,color:#f8fafc
    style Service fill:#1e293b,stroke:#94a3b8,stroke-width:1.5px,color:#f8fafc
    style Repo fill:#0b1120,stroke:#38bdf8,stroke-width:1.5px,color:#f8fafc
    style Listeners fill:#171c2b,stroke:#a5b4fc,stroke-width:1.5px,color:#f8fafc
```

### Module & JPMS Breakdown

| Module | JPMS Module Name | Exported / Opened Packages | Responsibilities |
| :--- | :--- | :--- | :--- |
| **`image`** | `com.udacity.catpoint.image` | `exports com.udacity.catpoint.image` | Reusable image classification library encapsulating `ImageService`, `AwsImageService`, and `FakeImageService` |
| **`security`** | `com.udacity.catpoint.security` | `opens com.udacity.catpoint.data to com.google.gson` | Core `SecurityService`, `SecurityRepository`, sensor models, Swing GUI panels, and executable JAR assembly |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="screenshots"></a>
## Visual Showcase & Runtime Demos

| Intrusion Alert (`ARMED_HOME` + Cat Detected) | All Clear (`NO_ALARM` — No Cats Detected) |
| :---: | :---: |
| <img src="gui_1.png" alt="UdaSecurity GUI - Danger Cat Detected" width="420" /> | <img src="gui_2.png" alt="UdaSecurity GUI - No Cats Detected" width="420" /> |
| *Camera scan detects a cat while `Armed - At Home`, immediately triggering `Awooga!` (`ALARM`)* | *Camera scan clears with no cats detected, maintaining `Cool and Good` (`NO_ALARM`)* |

### Standalone Executable Fat JAR Launch

<div align="center">
  <img src="executable_jar.png" alt="Executable JAR Launching Swing GUI" width="850" />
  <br/>
  <em>Launching the packaged executable fat JAR directly from the command line to start the Swing desktop console.</em>
</div>

<details>
<summary><b>🔍 View Additional Visual Assets (Brand Emblem & Coverage Inspection Reference)</b></summary>
<br/>

| Project Emblem | Coverage Metrics Inspector | Gutter Coverage Reference |
| :---: | :---: | :---: |
| <img src="UdaSecurity.png" alt="UdaSecurity Shield Logo" width="160" /> | <img src="code_coverage_1.png" alt="IDE Coverage Table Reference" width="320" /> | <img src="code_coverage_2.png" alt="IDE Line Coverage Gutter Reference" width="320" /> |
| *UdaSecurity Shield Emblem* | *IntelliJ coverage breakdown reference* | *Line-level branch coverage inspection* |

</details>

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="testing-coverage"></a>
## Testing, 100% Coverage & SpotBugs Compliance

### Test Suite Breakdown (29 Total Tests)

| Test Class | Tests | Scope |
| :--- | :---: | :--- |
| `SecurityServiceTest` | **26** | Isolated JUnit 5 + Mockito unit & `@ParameterizedTest` suite validating every state transition and edge case |
| `SecurityServiceIntegrationTest` | **3** | End-to-end integration tests wiring `SecurityService` with `FakeSecurityRepository` and `FakeImageService` |

### 11 Core Security Requirements Verified
1. **Sensor Activation (Armed)** — Armed system + sensor activated → `PENDING_ALARM`.
2. **Double Trigger Escalation** — Armed system + sensor activated while `PENDING_ALARM` → `ALARM`.
3. **Sensor Deactivation Recovery** — `PENDING_ALARM` + all sensors inactive → `NO_ALARM`.
4. **Active Alarm Lock** — While `ALARM` is active, sensor toggles do not reset alarm status.
5. **Redundant Activation** — Already-active sensor re-activated during `PENDING_ALARM` → `ALARM`.
6. **Inactive Idempotency** — Deactivating an already-inactive sensor triggers no state transition.
7. **Cat Intrusion (Armed Home)** — Cat detected while `ARMED_HOME` → instant `ALARM`.
8. **Cat Cleared Recovery** — No cat detected + all sensors inactive → `NO_ALARM`.
9. **Disarming Reset** — Transitioning to `DISARMED` → immediate `NO_ALARM`.
10. **Arming Sensor Reset** — Arming (`ARMED_HOME` / `ARMED_AWAY`) safely resets all sensors to inactive using a defensive set copy.
11. **Pre-Detected Cat on Arming** — Switching to `ARMED_HOME` when a cat is already in frame → instant `ALARM`.

### JaCoCo Coverage & Static Analysis Hardening

| Metric / Quality Gate | Result | Hardening Highlights |
| :--- | :---: | :--- |
| **`SecurityService` Class / Method Coverage** | **100%** (21/21) | Full coverage across constructors, getters, listeners, and private state handlers |
| **`SecurityService` Line / Branch Coverage** | **100%** (66/66 lines · 33/33 branches) | Simplified nested conditionals in `changeSensorActivationStatus` to eliminate dead branches |
| **`SecurityService` Instruction Coverage** | **100%** (253/253) | Verified via `jacoco-maven-plugin` `0.8.15` |
| **SpotBugs 4.8.6.0 (`mvn site`)** | **0 High / 0 Medium** | Marked `AwsImageService` & `PretendDatabaseSecurityRepositoryImpl` `final` (`CT_CONSTRUCTOR_THROW`), marked Swing singletons `transient` (`SE_BAD_FIELD_STORE`), synchronized static AWS client init, and fixed sensor collection copy concurrency |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="tech-stack"></a>
## Technology Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Language & Modules** | ![Java 17](https://img.shields.io/badge/Java-17_JPMS-1E293B?logo=openjdk&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) | Core runtime with strict `module-info.java` boundaries |
| **Cloud AI** | ![AWS Rekognition](https://img.shields.io/badge/AWS_Rekognition-2.20.0-1E293B?logo=amazonaws&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) | Image label detection for feline intrusion alerts |
| **Desktop UI** | ![Swing](https://img.shields.io/badge/Java_Swing-MigLayout_5.3-1E293B?logo=java&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) | Responsive desktop control console & sensor dashboard |
| **Persistence & Utils** | ![Gson & Guava](https://img.shields.io/badge/Gson_2.9.1-Guava_31.1-1E293B?logo=google&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) | JSON serialization into `java.util.prefs.Preferences` & collection helpers |
| **Logging** | ![SLF4J](https://img.shields.io/badge/SLF4J-1.7.36-1E293B?style=flat-square&labelColor=090A0F) | Lightweight facade & simple logging binding |
| **Testing & Mocking** | ![JUnit 5](https://img.shields.io/badge/JUnit_5.8.2-Mockito_5.3.1-1E293B?logo=junit5&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) | Unit, parameterized, and integration testing |
| **Quality & Coverage** | ![SpotBugs](https://img.shields.io/badge/SpotBugs_4.8.6-JaCoCo_0.8.15-1E293B?style=flat-square&labelColor=090A0F) | Static bytecode defect detection & HTML coverage reporting |
| **Build & Packaging** | ![Maven](https://img.shields.io/badge/Maven-Assembly_Plugin_3.3.0-1E293B?logo=apachemaven&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) | Multi-module orchestration & fat executable JAR assembly |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="getting-started"></a>
## Getting Started

### Prerequisites
- **Java JDK 17+**
- **Apache Maven 3.6+**

### 1. Clone the Repository
```bash
git clone https://github.com/j-pushkaraj/UdaSecurity.git
cd UdaSecurity
```

### 2. Build & Run Full Test Suite
Compiles both JPMS modules (`image` and `security`) and executes all 29 JUnit 5 tests with Surefire `--add-opens` flags:
```bash
mvn clean test
```

### 3. Generate JaCoCo Coverage & SpotBugs Site Reports
```bash
mvn clean verify
mvn site
```
- **JaCoCo Report:** `security/target/site/jacoco/index.html`
- **SpotBugs Report:** `security/target/site/spotbugs.html`

### 4. Package & Launch the Executable Fat JAR
```bash
mvn clean package
java -jar security/target/security-1.0-SNAPSHOT.jar
```

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="structure"></a>
## Project Structure

```text
UdaSecurity/
├── pom.xml                                            # Parent Maven POM (dependencyManagement & SpotBugs)
├── spotbugs-exclude.xml                               # Root SpotBugs filter rules
├── LICENSE.md                                         # License terms
├── gui_1.png / gui_2.png / executable_jar.png         # Verified GUI & executable JAR screenshots
├── image/                                             # Submodule 1: Reusable Image Recognition Library
│   ├── pom.xml
│   ├── spotbugs-exclude.xml
│   └── src/main/java/
│       ├── module-info.java                           # Exports com.udacity.catpoint.image
│       └── com/udacity/catpoint/image/
│           ├── ImageService.java                      # Decoupled service interface
│           ├── AwsImageService.java                   # AWS Rekognition v2 implementation
│           └── FakeImageService.java                  # Offline mock image classifier
└── security/                                          # Submodule 2: Core Security Service & Swing GUI
    ├── pom.xml                                        # Fat JAR assembly, JaCoCo 0.8.15, Surefire JPMS args
    ├── spotbugs-exclude.xml
    └── src/
        ├── main/java/
        │   ├── module-info.java                       # Requires image module; opens data to Gson
        │   └── com/udacity/catpoint/
        │       ├── application/                       # CatpointApp, CatpointGui, Control/Display/Image/Sensor panels
        │       ├── data/                              # AlarmStatus, ArmingStatus, Sensor, SensorType, Repository
        │       └── service/                           # SecurityService & StyleService
        └── test/java/com/udacity/catpoint/service/
            ├── SecurityServiceTest.java               # 26 JUnit 5 + Mockito unit tests
            ├── SecurityServiceIntegrationTest.java    # 3 integration tests
            └── FakeSecurityRepository.java            # In-memory test double
```

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

## Author & License

<div align="center">

Crafted with ❤️ by **[Pushkaraj Joshi](https://github.com/j-pushkaraj)**

[![GitHub Profile](https://img.shields.io/badge/GitHub-j--pushkaraj-1E293B?logo=github&style=flat-square&labelColor=090A0F&logoColor=E2E8F0)](https://github.com/j-pushkaraj)

Licensed under the terms in [`LICENSE.md`](LICENSE.md).

<br/>

<img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/footer.svg" width="100%" alt="Footer Wave" />
</div>
