# Manual_Testing

# Software Testing – Interview Questions & Answers  
This document contains:
- Clear technical explanation  
- Simple interview-speaking answers you can say directly to the interviewer  

---

# ✅ SECTION 1 — Basics of Software Testing (Q1–10)

---

## **1. What is Software Testing?**

### **Technical Explanation**
- Process of evaluating software functionality.
- Identifies defects and ensures requirements are met.
- Helps deliver a quality, stable, and reliable product.
- Reduces chances of failures in production.

### **How to say in the interview**
"Software testing is the process of checking whether the software works as expected. I verify the functionality, find defects, and ensure the product is reliable before release."

---

## **2. Why is Software Testing important?**

### **Technical Explanation**
- Detects defects early.
- Reduces cost of fixing issues later.
- Improves software quality and performance.
- Ensures user satisfaction.
- Prevents business and financial risks.

### **How to say in the interview**
"Testing is important because it helps us catch defects early, reduces risks, and ensures we deliver a high-quality and stable product to users."

---

## **3. What are the objectives of Software Testing?**

### **Technical Explanation**
- Find and prevent defects.
- Verify software meets requirements.
- Improve overall product quality.
- Reduce post-release failures.
- Build confidence in the product.

### **How to say in the interview**
"The main objective is to find defects, ensure the software meets the requirements, reduce risks, and improve product quality so users get a reliable application."

---

## **4. Why do we say testing is context dependent?**

### **Technical Explanation**
- Testing approach changes based on project domain.
- Banking apps need security; gaming apps need performance.
- Tools, techniques, and priorities depend on system complexity.
- No one-size-fits-all approach.

### **How to say in the interview**
"Testing is context dependent because every project is different. A banking app needs strict security testing, while an e-commerce app focuses more on usability. So the testing approach always depends on the project."

---

## **5. What are some causes of software defects?**

### **Technical Explanation**
- Misunderstood or vague requirements.
- Wrong coding logic.
- Poor communication between teams.
- Incomplete testing.
- Time pressure and shortcuts.
- Environment or configuration issues.
- Integration mismatches.

### **How to say in the interview**
"Defects usually happen due to misunderstandings in requirements, coding mistakes, communication gaps, time pressure, or environment and integration issues."

---

## **6. What are the different levels of Software Testing?**

### **Technical Explanation**
1. **Unit Testing** – Testing individual components.  
2. **Integration Testing** – Testing combined modules.  
3. **System Testing** – Testing the entire application.  
4. **Acceptance Testing** – Validation by client/end user.

### **How to say in the interview**
"There are four levels: unit testing, integration testing, system testing, and acceptance testing. Each level increases in scope and checks correctness at different stages."

---

## **7. What is Unit Testing?**

### **Technical Explanation**
- Tests individual modules/functions.
- Done mostly by developers.
- Detects logical or code-level bugs.
- Ensures each small unit works correctly.
- Tools: JUnit, NUnit, PyTest.

### **How to say in the interview**
"Unit testing means testing small pieces of code individually to ensure each function works correctly before integrating it with others."

---

## **8. What is Integration Testing?**

### **Technical Explanation**
- Tests interactions between modules.
- Ensures correct data flow and communication.
- Identifies interface issues.
- Performed after unit testing.
- Approaches: Big-Bang, Incremental, Top-Down, Bottom-Up.

### **How to say in the interview**
"Integration testing checks whether different modules work properly together. The focus is on interfaces and data flow between components."

---

## **9. What is System Testing?**

### **Technical Explanation**
- End-to-end testing of the entire application.
- Validates both functional and non-functional requirements.
- Performed by the QA team.
- Includes usability, performance, security, compatibility.

### **How to say in the interview**
"System testing checks the complete application as a whole to ensure it meets all functional and non-functional requirements."

---

## **10. What is Acceptance Testing?**

### **Technical Explanation**
- Final testing phase.
- Performed by client, end user, or business team.
- Ensures software meets business requirements.
- Approves the product for release.

### **How to say in the interview**
"Acceptance testing is done by the client or end users to verify the software meets real business needs. If they approve it, the product is ready for release."

---

# ✅ SECTION 2 — Integration & System Testing Concepts (Q11–20)

---

## **11. Difference between Unit Testing and Integration Testing**

### **Technical Explanation**
**Unit Testing:**
- Tests individual functions or modules.
- Detects logic-level bugs.
- Fast, done early by developers.

**Integration Testing:**
- Tests communication between modules.
- Detects interface and data flow issues.
- Done after unit testing by QA/dev.

### **How to say in the interview**
"Unit testing checks individual functions, while integration testing checks how those functions or modules work together. Unit testing finds coding issues, and integration testing finds interface issues."

---

## **12. What are the different approaches of Integration Testing?**

### **Technical Explanation**
1. **Big-Bang** – All modules integrated at once and tested together.  
2. **Top-Down** – Testing starts from top-level modules, moving downward.  
3. **Bottom-Up** – Testing starts from lower modules and moves upward.  
4. **Hybrid/Sandwich** – Mix of top-down and bottom-up.  
5. **Incremental** – Modules integrated and tested step-by-step.

### **How to say in the interview**
"Integration testing can be done using approaches like Big-Bang, Top-Down, Bottom-Up, Hybrid, and Incremental. The goal is to check how modules interact once they are connected."

---

## **13. What is Big-Bang Integration Testing?**

### **Technical Explanation**
- All modules are integrated at once.  
- Entire system tested in one go.  
- No stubs or drivers required.  
- Difficult to debug because everything comes together suddenly.  
- Best for small systems.

### **How to say in the interview**
"Big-Bang means integrating all modules at the end and testing everything together. It’s simple but debugging is difficult because all modules come together at once."

---

## **14. Advantages & Disadvantages of Big-Bang Testing**

### **Technical Explanation**
**Advantages:**
- Simple approach.  
- No need for stubs or drivers.  
- Good for small projects.

**Disadvantages:**
- Hard to identify the exact source of defect.  
- Testing starts very late.  
- Risky for large applications.  
- Many critical issues may appear together.

### **How to say in the interview**
"The advantage of Big-Bang is that it’s simple and requires no stubs. The disadvantage is debugging becomes difficult, testing starts late, and it's not suitable for large systems."

---

## **15. What is Incremental Integration Testing?**

### **Technical Explanation**
- Modules integrated one-by-one.  
- Testing is performed after each addition.  
- Easier to detect which module caused the defect.  
- Supports early testing.  
- More controlled and effective.

### **How to say in the interview**
"Incremental integration means adding modules step-by-step and testing after each integration. It helps isolate defects more easily because you test after every addition."

---

## **16. Advantages & Disadvantages of Incremental Testing**

### **Technical Explanation**
**Advantages:**
- Easy debugging because defects are isolated.  
- Testing starts early.  
- Lower risk.  
- Better control over the testing process.

**Disadvantages:**
- Requires stubs or drivers.  
- More planning and effort needed.  
- Can take longer compared to Big-Bang.

### **How to say in the interview**
"The advantage is that debugging becomes easier because we test in stages. The disadvantage is that it requires stubs/drivers and can take more effort and time."

---

## **17. Difference between Integration Testing and System Testing**

### **Technical Explanation**
| Integration Testing | System Testing |
|---------------------|----------------|
| Tests module interactions | Tests complete system |
| Focus on data flow/interface | Focus on functional + non-functional requirements |
| Mid-level testing | High-level testing |
| Performed after unit testing | Performed after integration testing |

### **How to say in the interview**
"Integration testing checks how modules work together, while system testing checks the entire application end-to-end to ensure all requirements are met."

---

## **18. Difference between System Testing and Acceptance Testing**

### **Technical Explanation**
**System Testing:**  
- Done by QA team.  
- Validates system behavior and requirements.  
- Technical perspective.

**Acceptance Testing:**  
- Done by client or end-users.  
- Validates business requirements.  
- Business perspective.

### **How to say in the interview**
"System testing is done by QA to verify the whole system, while acceptance testing is done by the client to confirm the software meets real business needs."

---

## **19. Types of Acceptance Testing**

### **Technical Explanation**
- **UAT (User Acceptance Testing):** Performed by end-users.  
- **OAT (Operational Acceptance Testing):** Checks operational readiness.  
- **Contract Acceptance Testing:** Confirms contract requirements.  
- **Regulation Acceptance Testing:** Ensures legal/regulatory compliance.  
- **Compliance Testing:** Verifies adherence to standards.

### **How to say in the interview**
"There are many types of acceptance testing like UAT, operational acceptance, contract acceptance, and compliance testing. They ensure the system meets user and business needs."

---

## **20. What is User Acceptance Testing (UAT)?**

### **Technical Explanation**
- Conducted by actual users or clients.  
- Ensures software supports real business workflows.  
- Final testing phase before production.  
- Determines whether product is ready for deployment.

### **How to say in the interview**
"UAT is done by the client or end-users to verify that the software works according to real business requirements. If UAT is approved, the product is ready for release."

---

# ✅ SECTION 3 — Functional Testing Concepts (Q21–30)

---

## **21. What is Functional Testing?**

### **Technical Explanation**
- Validates whether the system functions according to requirements.
- Focuses on what the system does.
- Based on user requirements and business needs.
- Includes UI testing, boundary testing, smoke testing, etc.

### **How to say in the interview**
"Functional testing checks whether the application behaves as expected according to the requirements. It focuses on what the system should do."

---

## **22. Types of Functional Testing**

### **Technical Explanation**
Common types include:
- **Smoke Testing:** Basic checks to ensure stability.
- **Sanity Testing:** Verify specific functionalities after fixes.
- **Regression Testing:** Ensures unchanged areas still work.
- **Integration Testing:** Tests module interaction.
- **System Testing:** Entire system validation.
- **UAT:** Client-level testing.

### **How to say in the interview**
"The main types include smoke, sanity, regression, integration, system testing, and UAT. Each type focuses on validating functionality at different levels."

---

## **23. What is Smoke Testing?**

### **Technical Explanation**
- Initial check of major functionalities.
- Ensures the build is stable enough for deeper testing.
- Also called “Build Verification Testing.”
- Saves time by identifying broken builds early.

### **How to say in the interview**
"Smoke testing is a quick check to ensure the major functionalities are working and the build is stable for further testing."

---

## **24. What is Sanity Testing?**

### **Technical Explanation**
- Narrow and deep testing of specific functionality.
- Done after receiving minor builds or bug fixes.
- Ensures a particular section works correctly.
- Faster than full regression.

### **How to say in the interview**
"Sanity testing is done after a bug fix to check whether the specific functionality is working correctly without detailed testing."

---

## **25. Difference between Smoke and Sanity Testing**

### **Technical Explanation**
| Smoke Testing | Sanity Testing |
|---------------|----------------|
| Broad and shallow | Narrow and deep |
| Checks build stability | Checks specific functionality |
| Done on new builds | Done after bug fixes |
| Ensures app is testable | Ensures specific module works |

### **How to say in the interview**
"Smoke testing checks whether the build is stable, while sanity testing checks whether specific functionality works after a fix."

---

## **26. What is Regression Testing?**

### **Technical Explanation**
- Ensures new changes do not impact existing functionality.
- Performed after bug fixes, enhancements, or new features.
- Prevents unexpected side effects.
- Usually automated for large systems.

### **How to say in the interview**
"Regression testing ensures that new changes haven't broken existing features. We test previously working functionality again to confirm nothing is impacted."

---

## **27. When do we perform Regression Testing?**

### **Technical Explanation**
- After bug fixes.
- After adding new features.
- After code enhancements.
- Before major releases.
- During continuous integration.

### **How to say in the interview**
"We perform regression testing whenever there's a code change—like bug fixes, new features, or enhancements—to ensure the existing functionality still works."

---

## **28. What is Retesting?**

### **Technical Explanation**
- Testing a specific defect after it has been fixed.
- Confirms whether the reported bug is resolved.
- Done only on the failed test cases.
- Mandatory after every bug fix.

### **How to say in the interview**
"Retesting means checking the defect again after the developer fixes it to confirm it is resolved."

---

## **29. Difference between Regression Testing and Retesting**

### **Technical Explanation**
| Retesting | Regression Testing |
|-----------|---------------------|
| Tests a specific fix | Tests entire existing functionality |
| Mandatory | Optional but recommended |
| Performed on failed test cases | Performed on passed test cases |
| Ensures bug is fixed | Ensures no side effects |

### **How to say in the interview**
"Retesting checks whether a specific bug is fixed, while regression testing checks whether that fix has impacted any other part of the application."

---

## **30. What is Exploratory Testing?**

### **Technical Explanation**
- Testing without pre-written test cases.
- Tester learns the application and tests simultaneously.
- Useful when documentation is missing.
- Relies heavily on tester’s domain knowledge.

### **How to say in the interview**
"Exploratory testing means learning and testing the application at the same time without predefined test cases. It’s based on the tester’s experience and intuition."
---

# ✅ SECTION 4 — Test Design, Test Cases & Bug Lifecycle (Q31–40)

---

## **31. What is Ad-hoc Testing?**

### **Technical Explanation**
- Informal testing without planning or documentation.
- Tester uses intuition, experience, and creativity.
- Purpose is to find defects quickly.
- No structured test cases are followed.
- Useful when time is limited.

### **How to say in the interview**
"Ad-hoc testing is unplanned testing where I use my intuition and experience to find defects quickly without any formal test cases."

---

## **32. What is a Test Case?**

### **Technical Explanation**
A test case includes:
- Test steps  
- Test data  
- Expected results  
- Actual results  
- Preconditions & postconditions  

It defines how to test a specific functionality.

### **How to say in the interview**
"A test case is a set of steps with expected results used to verify a specific functionality of the application."

---

## **33. What is a Test Scenario?**

### **Technical Explanation**
- High-level description of what to test.  
- Represents end-to-end functionality.  
- More user-focused and less detailed.  
- One scenario can have multiple test cases.

### **How to say in the interview**
"A test scenario describes what we need to test at a high level. It focuses on end-to-end user flows."

---

## **34. Difference between Test Case and Test Scenario**

### **Technical Explanation**
| Test Scenario | Test Case |
|---------------|-----------|
| High-level description | Detailed steps |
| Focuses on what to test | Focuses on how to test |
| One scenario → many test cases | One test case tests one condition |
| Less documentation | More documentation |

### **How to say in the interview**
"A test scenario tells what to test, while a test case gives detailed steps on how to test it.”

---

## **35. What is the Bug Life Cycle?**

### **Technical Explanation**
Typical steps:
1. **New** – Bug reported.  
2. **Assigned** – Given to developer.  
3. **Open** – Developer starts working.  
4. **Fixed** – Developer resolves issue.  
5. **Retest** – Tester verifies fix.  
6. **Reopen** – If issue still exists.  
7. **Closed** – If resolved successfully.  
8. **Deferred/Rejected** – If not valid or postponed.

### **How to say in the interview**
"The bug life cycle describes the journey of a defect from discovery to closure. It includes stages like New, Assigned, Open, Fixed, Retest, and Closed."

---

## **36. What is Severity?**

### **Technical Explanation**
- Indicates **impact** of a defect on the system.
- Defined by the tester.
- Shows how badly the functionality is broken.

**Types:**  
- Critical  
- Major  
- Moderate  
- Minor  

### **How to say in the interview**
"Severity tells how serious the defect is and how much it affects the application."

---

## **37. What is Priority?**

### **Technical Explanation**
- Indicates **urgency** of fixing a defect.
- Set by project manager or product owner.
- Defines order in which bugs should be fixed.

Priority Levels:
- High  
- Medium  
- Low  

### **How to say in the interview**
"Priority means how urgently a defect needs to be fixed based on business importance."

---

## **38. Difference between Severity and Priority**

### **Technical Explanation**
| Severity | Priority |
|----------|----------|
| Impact on system | Urgency of fix |
| Set by tester | Set by manager/client |
| Technical perspective | Business perspective |

Examples:
- High severity, low priority  
- Low severity, high priority  

### **How to say in the interview**
"Severity shows the impact of the defect, while priority shows how urgently it needs to be fixed."

---

## **39. What is a Bug/Defect?**

### **Technical Explanation**
A bug is:
- A mismatch between expected and actual results.
- Caused by coding errors, requirement gaps, or environment issues.
- Found during testing.

### **How to say in the interview**
"A bug is any difference between the expected result and the actual result in the application."

---

## **40. What is Defect Leakage?**

### **Technical Explanation**
- When a defect is missed in one testing phase but found in a later phase.
- Indicates gap in test coverage or test cases.
- Measures testing effectiveness.

Example:  
Bug missed by QA → found by client = leakage.

### **How to say in the interview**
"Defect leakage happens when a bug is missed during testing and gets found later by users or in production."

---

# ✅ SECTION 5 — Test Management, STLC & Test Metrics (Q41–50)

---

## **41. What is Defect Density?**

### **Technical Explanation**
- A metric used to measure the number of defects per size of the module.
- Usually calculated per 1000 lines of code (KLOC) or per function points.
- Helps measure software quality and complexity.

**Formula:**  
Defect Density = Total Defects / Size of Module

### **How to say in the interview**
"Defect density tells how many defects exist in a module relative to its size. It helps understand the quality of the software."

---

## **42. What is Test Coverage?**

### **Technical Explanation**
- Measures how much of the application has been tested.
- Ensures no requirement or code area is missed.
- Types: Requirement coverage, code coverage, scenario coverage.

### **How to say in the interview**
"Test coverage tells us how much of the application is actually tested. It helps ensure we are not missing important areas."

---

## **43. What is Test Planning?**

### **Technical Explanation**
- Process of defining testing strategy, objectives, scope, schedule, and resources.
- Output document: **Test Plan**.
- Includes risks, entry/exit criteria, tools, test approach.

### **How to say in the interview**
"Test planning defines how testing will be done. It includes scope, strategy, resources, timelines, and risks."

---

## **44. What is Test Strategy?**

### **Technical Explanation**
- High-level document prepared by QA manager.
- Defines overall testing approach across the organization.
- Includes test objectives, levels, types, risk analysis.

### **How to say in the interview**
"Test strategy is a high-level document that describes the overall approach to testing for the organization."

---

## **45. Difference between Test Plan and Test Strategy**

### **Technical Explanation**
| Test Plan | Test Strategy |
|-----------|---------------|
| Project-specific | Organization-level |
| Created by Test Lead | Created by QA Manager |
| Contains schedule & resources | Contains approach & methodology |
| Dynamic document | Static document |

### **How to say in the interview**
"A test plan is specific to a project, while a test strategy is a high-level document for the entire organization."

---

## **46. What is STLC (Software Testing Life Cycle)?**

### **Technical Explanation**
Phases include:
1. Requirement Analysis  
2. Test Planning  
3. Test Case Design  
4. Test Environment Setup  
5. Test Execution  
6. Defect Reporting  
7. Test Closure  

Each step defines a structured process to conduct testing.

### **How to say in the interview**
"STLC describes all steps in the testing process—from understanding requirements to planning, designing test cases, executing tests, and closing the testing cycle."

---

## **47. What is RTM (Requirement Traceability Matrix)?**

### **Technical Explanation**
- Document that maps requirements to test cases.
- Ensures 100% requirement coverage.
- Helps identify missing test scenarios.
- Used for impact analysis.

### **How to say in the interview**
"RTM maps every requirement to its test cases to ensure complete coverage and traceability."

---

## **48. What is Entry and Exit Criteria?**

### **Technical Explanation**
**Entry Criteria:** Conditions required before testing begins.  
Examples:  
- Requirements ready  
- Test cases prepared  
- Test environment ready  

**Exit Criteria:** Conditions to end testing.  
Examples:  
- All test cases executed  
- No critical defects open  
- Coverage goals met  

### **How to say in the interview**
"Entry criteria ensure everything is ready before testing starts, and exit criteria define when we can stop testing, such as completing test cases and fixing major defects."

---

## **49. What is Test Closure?**

### **Technical Explanation**
- Final phase of STLC.
- Includes preparing test summary report, defect analysis, lessons learned.
- Ensures deliverables are completed.
- Officially closes the testing cycle.

### **How to say in the interview**
"Test closure summarizes the entire testing process, documents lessons learned, and officially ends the testing phase."

---

## **50. What is a Test Summary Report?**

### **Technical Explanation**
Document containing:
- Test execution results  
- Passed/failed test cases  
- Defect summary  
- Test coverage status  
- Risks and recommendations  

Used for stakeholders to evaluate quality.

### **How to say in the interview**
"A test summary report contains overall results of testing—like pass/fail status, defect summary, coverage, and recommendations."

---

# ✅ SECTION 6 — Test Techniques, Static Testing & Reviews (Q51–60)

---

## **51. What is Static Testing?**

### **Technical Explanation**
- Testing done without executing the code.
- Focus on reviewing documents like requirements, design, test cases.
- Detects defects early in the development cycle.
- Cost-effective because issues are found before coding.

### **How to say in the interview**
"Static testing means reviewing documents and code without executing the software. It helps catch defects early and reduce cost."

---

## **52. What is Dynamic Testing?**

### **Technical Explanation**
- Testing done by executing the code.
- Validates functional and non-functional behavior.
- Done through test case execution.
- Includes system testing, regression, UAT, etc.

### **How to say in the interview**
"Dynamic testing means testing the software by actually executing it to check functionality and behavior."

---

## **53. Difference between Static and Dynamic Testing**

### **Technical Explanation**
| Static Testing | Dynamic Testing |
|----------------|-----------------|
| Done without execution | Done by executing the application |
| Detects documentation/code defects | Detects runtime defects |
| Early-stage testing | Middle/later-stage testing |
| Reviews, walkthroughs | Functional, performance tests |

### **How to say in the interview**
"Static testing is done without executing the code, while dynamic testing involves running the application to find runtime issues."

---

## **54. What is a Walkthrough?**

### **Technical Explanation**
- Informal review process.
- Author explains document/code to the team.
- Team gives suggestions and identifies defects.
- No formal preparation is required.

### **How to say in the interview**
"A walkthrough is an informal review where the author explains the document or code to the team to get feedback and identify defects."

---

## **55. What is an Inspection?**

### **Technical Explanation**
- Formal review process.
- Conducted by trained moderators.
- Uses checklists, metrics, and documented findings.
- Very effective for defect detection.

### **How to say in the interview**
"Inspection is a formal review process with checklists and documentation. It’s one of the most effective methods to detect errors early."

---

## **56. What is Boundary Value Analysis (BVA)?**

### **Technical Explanation**
- Test design technique based on boundary values.
- Defects more likely occur near limits.
- Test values include:  
  - Lower boundary  
  - Upper boundary  
  - Just below boundary  
  - Just above boundary  

Example: Input range 1–100 → test 0, 1, 2 and 99, 100, 101.

### **How to say in the interview**
"Boundary Value Analysis means testing at the edges of the input range because defects often occur at boundaries."

---

## **57. What is Equivalence Partitioning (EP)?**

### **Technical Explanation**
- Divides input data into valid and invalid partitions.
- Assumes all values in one partition behave the same.
- Reduces number of test cases.
- Increases coverage with fewer tests.

Example: Age 18–60  
Valid partition → 18–60  
Invalid partitions → <18, >60

### **How to say in the interview**
"Equivalence Partitioning means grouping input data into valid and invalid sets so we can test fewer values while still covering all conditions."

---

## **58. What is Decision Table Testing?**

### **Technical Explanation**
- Used when system behavior depends on multiple conditions.
- Represents combinations of inputs vs outputs in table format.
- Helps ensure coverage of all business rules.
- Useful for complex logic.

### **How to say in the interview**
"Decision table testing is used when multiple conditions affect the output. It helps test all combinations of inputs and business rules."

---

## **59. What is State Transition Testing?**

### **Technical Explanation**
- Tests system behavior when transitioning from one state to another.
- Based on events, actions, and states.
- Useful for UI flows, authentication systems, workflows.

Example:  
Login Page → Home Page → Logout Page

### **How to say in the interview**
"State transition testing checks how the application behaves when moving from one state to another, like login to dashboard to logout."

---

## **60. What is Use Case Testing?**

### **Technical Explanation**
- Tests end-to-end scenarios from user perspective.
- Derived from use case documents.
- Validates real-world user interactions.
- Ensures UX and business flow correctness.

### **How to say in the interview**
"Use case testing checks real-world user flows from start to end to ensure the application behaves correctly from the user's point of view."

---

# ✅ SECTION 7 — Black Box, White Box, System Types & Test Levels (Q61–70)

---

## **61. What is Black Box Testing?**

### **Technical Explanation**
- Testing without knowing internal code structure.
- Focuses only on input and output.
- Based on requirements and functionality.
- Test techniques: BVA, EP, Decision Table, Use Case Testing.
- Commonly performed by QA testers.

### **How to say in the interview**
"Black box testing means testing the application from the user perspective without looking at the internal code. We just check inputs and outputs based on requirements."

---

## **62. What is White Box Testing?**

### **Technical Explanation**
- Testing with knowledge of internal logic and code.
- Performed mostly by developers.
- Focuses on loops, conditions, and data flow.
- Techniques: Statement, Branch, Condition coverage.

### **How to say in the interview**
"White box testing checks the internal code structure. It is usually done by developers who understand the logic inside the program."

---

## **63. Difference between Black Box and White Box Testing**

### **Technical Explanation**
| Black Box Testing | White Box Testing |
|-------------------|-------------------|
| No code knowledge | Requires code knowledge |
| Tester focuses on requirements | Developer focuses on internal logic |
| Techniques: BVA, EP | Techniques: Branch, Loop, Condition coverage |
| Done by testers | Done by developers |

### **How to say in the interview**
"Black box testing checks functionality without looking at code, while white box testing checks internal logic and code paths."

---

## **64. What is Grey Box Testing?**

### **Technical Explanation**
- Partial knowledge of internal structure.
- Combination of black and white box testing.
- Useful for integration and web application testing.
- Allows better test design with limited internal understanding.

### **How to say in the interview**
"Grey box testing is a mix of black and white box testing. Testers know some internal details which help design better test cases."

---

## **65. What is Non-Functional Testing?**

### **Technical Explanation**
- Tests system performance, security, usability, scalability, etc.
- Ensures system behavior under different conditions.
- Not related to business logic but system quality.

Types include:
- Performance Testing  
- Load Testing  
- Stress Testing  
- Security Testing  
- Usability Testing  

### **How to say in the interview**
"Non-functional testing checks how well the system performs, such as its speed, security, and usability."

---

## **66. What is Performance Testing?**

### **Technical Explanation**
- Measures system speed, stability, and responsiveness.
- Ensures application performs well under expected load.
- Identifies bottlenecks.
- Types: Load, Stress, Endurance testing.

### **How to say in the interview**
"Performance testing checks how fast and stable the system is under normal and heavy usage."

---

## **67. What is Load Testing?**

### **Technical Explanation**
- Tests system behavior under expected user load.
- Ensures system can handle normal traffic.
- Helps measure system capacity.

Example:  
Simulating 1000 users on an application designed for 1000 users.

### **How to say in the interview**
"Load testing checks whether the application can handle the expected number of users."

---

## **68. What is Stress Testing?**

### **Technical Explanation**
- Tests system beyond its normal capacity.
- Identifies breaking point.
- Checks how system recovers from failure.
- Helps find robustness and stability issues.

Example:  
Application designed for 1000 users → tested with 5000 users.

### **How to say in the interview**
"Stress testing pushes the system beyond its limits to see when it breaks and how it recovers."

---

## **69. What is Compatibility Testing?**

### **Technical Explanation**
- Ensures application works across different platforms.
- Includes OS, browsers, devices, hardware, network types.
- Important for web and mobile apps.

Example:
Chrome, Firefox, Safari, Android, iOS, Windows.

### **How to say in the interview**
"Compatibility testing checks whether the application works properly across different browsers, devices, and operating systems."

---

## **70. What is Usability Testing?**

### **Technical Explanation**
- Tests user experience (UX).
- Ensures the application is easy to use and understand.
- Evaluates navigation, design, instructions, error messages.
- Helps improve user satisfaction.

### **How to say in the interview**
"Usability testing checks how easy and user-friendly the application is from the customer’s point of view."

---

# ✅ SECTION 8 — Automation Concepts, API Testing & Tools (Q71–80)

---

## **71. What is Automation Testing?**

### **Technical Explanation**
- Using tools/scripts to execute test cases automatically.
- Reduces manual effort and speeds up testing.
- Ideal for regression, repetitive tasks, and large applications.
- Tools: Selenium, Playwright, Cypress, Appium, Postman, JMeter.

### **How to say in the interview**
"Automation testing means using tools or scripts to run test cases automatically. It saves time, reduces manual effort, and is mainly used for regression testing."

---

## **72. When should we automate test cases?**

### **Technical Explanation**
Best suited for:
- Repetitive test cases  
- Regression testing  
- Large data-driven tests  
- Stable functionalities  
- Performance testing  
- Cross-browser testing  

Not suitable for rapidly changing features.

### **How to say in the interview**
"We automate tests that are repeated frequently, stable, and time-consuming to do manually—like regression or data-driven tests."

---

## **73. What are the advantages of Automation Testing?**

### **Technical Explanation**
- Faster execution  
- Better test coverage  
- Reduces human errors  
- Cost-effective long term  
- Reusable test scripts  
- Supports parallel and cross-browser testing  

### **How to say in the interview**
"The main advantages are faster execution, higher coverage, consistent results, and reduced manual effort."

---

## **74. What are the disadvantages of Automation Testing?**

### **Technical Explanation**
- High initial setup cost  
- Requires skilled resources  
- Not suitable for unstable UI  
- Maintenance can be time-consuming  
- Cannot fully replace manual testing  

### **How to say in the interview**
"Automation has a high initial cost and requires skilled testers. Also, automation cannot replace manual testing entirely."

---

## **75. What is Selenium?**

### **Technical Explanation**
- Open-source automation tool for web applications.
- Supports multiple browsers: Chrome, Firefox, Edge, Safari.
- Supports programming languages: Java, Python, C#, JS.
- Components: Selenium WebDriver, Selenium Grid, Selenium IDE.

### **How to say in the interview**
"Selenium is an open-source tool used to automate web applications across multiple browsers using languages like Java or Python."

---

## **76. What is an Automation Framework?**

### **Technical Explanation**
- A structured approach for writing automation tests.
- Improves maintainability and scalability.
- Types:
  - Data-driven  
  - Keyword-driven  
  - Hybrid  
  - POM (Page Object Model)  
  - BDD (Cucumber)

### **How to say in the interview**
"An automation framework is a structured way of writing and organizing automated tests to make them maintainable and reusable."

---

## **77. What is API Testing?**

### **Technical Explanation**
- Testing performed on backend services (APIs).
- Checks request & response validation.
- Checks status codes, headers, response time.
- Tools: Postman, REST Assured, Swagger, Karate.

### **How to say in the interview**
"API testing focuses on backend services. We validate request and response, status codes, data, and performance."

---

## **78. What is a Status Code in API Testing?**

### **Technical Explanation**
Common status codes:
- **200 OK** – Success  
- **201 Created** – Resource created  
- **400 Bad Request** – Invalid input  
- **401 Unauthorized** – Login required  
- **403 Forbidden** – Access denied  
- **404 Not Found** – Resource not found  
- **500 Internal Server Error** – Server issue  

### **How to say in the interview**
"A status code tells the result of an API request—for example 200 for success, 404 for not found, and 500 for server error."

---

## **79. What is Postman?**

### **Technical Explanation**
- API testing tool.
- Allows sending HTTP requests and validating responses.
- Supports automation using collections.
- Useful for documentation and collaboration.

### **How to say in the interview**
"Postman is a popular tool for API testing that allows us to send requests, validate responses, and automate API tests."

---

## **80. What is JMeter?**

### **Technical Explanation**
- Performance and load testing tool.
- Tests how many users the system can handle.
- Supports HTTP, SOAP, REST, JDBC, FTP.
- Used to measure response time and scalability.

### **How to say in the interview**
"JMeter is used for load and performance testing to measure how the application behaves under different levels of user traffic."

---

# ✅ SECTION 9 — Agile, Scrum, Testing Types & QA Concepts (Q81–90)

---

## **81. What is Agile Testing?**

### **Technical Explanation**
- Testing practice that follows Agile development principles.
- Testing happens continuously with development.
- Testers and developers collaborate closely.
- Short release cycles → faster feedback.
- Focus on customer satisfaction and flexibility.

### **How to say in the interview**
"Agile testing means testing is done continuously alongside development. It focuses on quick feedback, teamwork, and adapting to changes."

---

## **82. What is Scrum?**

### **Technical Explanation**
- A framework used in Agile methodology.
- Work is divided into short cycles called **Sprints** (1–4 weeks).
- Roles: Product Owner, Scrum Master, Development Team.
- Ceremonies: Sprint Planning, Daily Standup, Review, Retrospective.

### **How to say in the interview**
"Scrum is an Agile framework where the team works in short cycles called sprints, with regular meetings for planning and progress tracking."

---

## **83. What are the roles in Scrum?**

### **Technical Explanation**
- **Product Owner:** Manages product backlog and priorities.  
- **Scrum Master:** Ensures process follows Scrum rules; removes blockers.  
- **Development Team:** Developers + Testers who deliver the sprint work.  

### **How to say in the interview**
"The roles are Product Owner, Scrum Master, and the Development Team. The Product Owner sets priorities, the Scrum Master facilitates the process, and the team works to deliver the sprint goals."

---

## **84. What are the Scrum Ceremonies?**

### **Technical Explanation**
1. **Sprint Planning** – Define sprint goals and tasks.  
2. **Daily Scrum/Standup** – 15-minute daily update meeting.  
3. **Sprint Review** – Demonstration of completed work.  
4. **Sprint Retrospective** – Discuss improvements for next sprint.

### **How to say in the interview**
"Scrum ceremonies include sprint planning, daily standups, sprint review, and sprint retrospective. These meetings help us track work, collaborate, and continuously improve."

---

## **85. What is a Sprint?**

### **Technical Explanation**
- Time-boxed iteration (1–4 weeks).
- Team works on prioritized items.
- Goals cannot be changed mid-sprint.
- Output: A potentially shippable product increment.

### **How to say in the interview**
"A sprint is a fixed time period where the team works on selected tasks. At the end of the sprint, we deliver a working product increment."

---

## **86. What is a Product Backlog?**

### **Technical Explanation**
- List of all features, enhancements, bugs, requirements.
- Prioritized by the Product Owner.
- Continuously updated.
- Includes user stories and acceptance criteria.

### **How to say in the interview**
"The product backlog is a prioritized list of all items that need to be built in the project, managed by the Product Owner."

---

## **87. What is a Sprint Backlog?**

### **Technical Explanation**
- Subset of the product backlog.
- Includes tasks selected for the current sprint.
- Created during sprint planning.
- Owned by the development team.

### **How to say in the interview**
"The sprint backlog contains the items we commit to completing in the current sprint."

---

## **88. What is a User Story?**

### **Technical Explanation**
- Requirement written from end-user perspective.
- Format:  
  **As a [user], I want [function], so that [benefit].**
- Contains acceptance criteria.
- Used for planning & development.

### **How to say in the interview**
"A user story describes a requirement from the user’s perspective, like: *As a user, I want to log in so that I can access my account.*"

---

## **89. What is Acceptance Criteria?**

### **Technical Explanation**
- Conditions a user story must satisfy.
- Defines when a story is considered “done.”
- Helps testers understand expected behavior.

Example:  
- Login should allow valid users  
- Error message for invalid credentials  

### **How to say in the interview**
"Acceptance criteria are the conditions that must be satisfied for a user story to be accepted. It defines the expected behavior clearly."

---

## **90. What is the Definition of Done (DoD)?**

### **Technical Explanation**
- A shared checklist ensuring consistent quality.
- Applies to every story before marking it as Done.
- Can include:  
  - Code completed  
  - Code reviewed  
  - Unit tests passed  
  - Functionality tested  
  - Documentation updated  

### **How to say in the interview**
"The Definition of Done is a checklist used to confirm a task is fully completed—for example, code written, tested, reviewed, and documented."

---

# ✅ SECTION 10 — SQL, Web Testing, Mobile Testing & Final Concepts (Q91–100)

---

## **91. What is SQL?**

### **Technical Explanation**
- SQL stands for Structured Query Language.
- Used to store, retrieve, update, and delete data in databases.
- Common commands:
  - SELECT  
  - INSERT  
  - UPDATE  
  - DELETE  

### **How to say in the interview**
"SQL is a language used to interact with databases. I commonly use SELECT, INSERT, UPDATE, and DELETE commands to validate backend data."

---

## **92. What is a Primary Key?**

### **Technical Explanation**
- Unique identifier for a record.
- Cannot be NULL.
- Ensures no duplicate rows.

Example: `EmployeeID`, `OrderID`.

### **How to say in the interview**
"A primary key uniquely identifies each record in a table and it cannot be null."

---

## **93. What is a Foreign Key?**

### **Technical Explanation**
- Establishes relationship between two tables.
- References primary key of another table.
- Maintains referential integrity.

### **How to say in the interview**
"A foreign key links two tables by referencing the primary key of another table, ensuring data consistency."

---

## **94. What is JOIN in SQL?**

### **Technical Explanation**
Types of JOIN:
- **INNER JOIN** → Matching records only  
- **LEFT JOIN** → All records from left table + matched from right  
- **RIGHT JOIN** → All records from right table + matched from left  
- **FULL JOIN** → All records when there is a match on either side  

### **How to say in the interview**
"JOIN is used to fetch data from multiple tables based on related columns, like using INNER JOIN or LEFT JOIN."

---

## **95. What is Web Application Testing?**

### **Technical Explanation**
Involves testing:
- UI  
- Functionality  
- Browser compatibility  
- Performance  
- Security  
- Responsiveness  

Covers flows like login, forms, navigation, links, cookies, etc.

### **How to say in the interview**
"Web application testing checks functionality, UI, browser compatibility, performance, and security of a website."

---

## **96. What is Mobile Testing?**

### **Technical Explanation**
Types include:
- Functional Testing  
- Usability Testing  
- Compatibility Testing (iOS/Android versions)  
- Network Testing  
- Memory & Battery Testing  
- Installation Testing  

Tests across devices, screen sizes, and OS versions.

### **How to say in the interview**
"Mobile testing ensures the app works correctly across different devices, screen sizes, and operating systems."

---

## **97. Difference between Web Testing and Mobile Testing**

### **Technical Explanation**
| Web Testing | Mobile Testing |
|-------------|----------------|
| Browser-based | App-based |
| Runs on desktops/laptops | Runs on many devices & OS versions |
| Simple navigation | Requires gesture testing (swipe, tap, pinch) |
| Limited hardware issues | Network, battery, memory need testing |

### **How to say in the interview**
"Web testing is browser-based, while mobile testing involves checking apps on various devices, gestures, and OS versions."

---

## **98. What is Security Testing?**

### **Technical Explanation**
- Ensures application protects data.
- Prevents unauthorized access.
- Checks vulnerabilities like:
  - SQL injection  
  - XSS  
  - Broken authentication  
  - Data leakage  
  - Weak passwords  

### **How to say in the interview**
"Security testing ensures the application is protected from attacks and unauthorized access."

---

## **99. What is Vulnerability Testing?**

### **Technical Explanation**
- Identifies weaknesses in the system.
- Tools: Burp Suite, Nessus, OWASP ZAP.
- Helps prevent security breaches.
- Required for sensitive applications like banking or healthcare.

### **How to say in the interview**
"Vulnerability testing identifies weaknesses in a system so they can be fixed before attackers exploit them."

---

## **100. What is End-to-End Testing?**

### **Technical Explanation**
- Tests a complete workflow from start to finish.
- Covers all integrated components.
- Validates real user scenarios.

Example:
Login → Search product → Add to cart → Payment → Logout.

### **How to say in the interview**
"End-to-end testing checks a full user workflow from start to finish to ensure all systems work together correctly."

---

# Software Testing – 100 Interview Questions & Answers  
### (Part 1: Questions 1–25 — Long Paragraphs, Hybrid Style)

This document contains detailed paragraph explanations in a hybrid style — simple enough to speak in interviews, yet technical enough to demonstrate strong understanding.

---

## 1. What is Software Testing?

Software testing is the process of evaluating a software application to ensure it works the way it is expected to work. In simple terms, it means checking whether the software meets user requirements and behaves correctly under different conditions. From a technical perspective, testing involves both verification (checking if we built the product right) and validation (checking if we built the right product). It helps identify defects early, improves quality, and ensures the software is reliable, functional, secure, and user-friendly. Overall, software testing reduces business risks and ensures the product is ready for real-world use.

---

## 2. Why is Software Testing Important?

Software testing is important because it ensures we deliver a high-quality product to users. If defects remain undetected, they can cause system failures, financial loss, security vulnerabilities, or damage to customer trust. Testing helps catch these issues early, when they are cheaper and easier to fix. From a technical viewpoint, testing validates functionality, performance, usability, security, and compatibility of the application. It prevents critical issues from going into production and ensures the system meets both business objectives and user expectations. Ultimately, testing contributes to stability, reliability, and overall customer satisfaction.

---

## 3. What are the Objectives of Software Testing?

The objective of software testing is to verify that the software meets specified requirements and behaves as expected. At a high level, the goal is to detect defects and ensure the software is fit for use. From a technical angle, objectives include validating user requirements, ensuring reliability, verifying performance under load, checking data integrity, and confirming security measures. Testing also aims to prevent defects by improving the development process, increasing confidence among stakeholders, and reducing the risk of failures once the application goes live. Good testing ensures the final product is stable, scalable, and user-friendly.

---

## 4. Why is Testing Called Context-Dependent?

Testing is called context-dependent because no single testing approach works for every project. The type of testing we perform depends entirely on the application domain, business goals, risk levels, deadlines, and user expectations. For example, testing a banking system requires strict validation, security checks, and accuracy; while a gaming app requires performance, graphics, and compatibility testing. Technically, test strategies, tools, and techniques vary based on technology stack, system complexity, and required quality attributes. Testing must be tailored to the specific needs and constraints of each project.

---

## 5. What Causes Software Defects?

Software defects occur due to multiple reasons, such as misunderstanding the requirements, mistakes in coding, miscommunication between teams, or lack of proper testing. Sometimes defects occur because requirements are unclear, incomplete, or changed without proper documentation. From a technical perspective, defects can arise from incorrect logic, integration issues, environment inconsistencies, incorrect configurations, database mismatches, or resource limitations. Poor design, rushed development, time pressure, and inadequate test coverage also contribute to defects. Ultimately, defects come from human error, process gaps, and system complexity.

---

## 6. What are the Levels of Software Testing?

Software testing has four main levels: unit testing, integration testing, system testing, and acceptance testing. At a simple level, these levels help organize testing activities from smallest components to the entire system. Unit testing checks individual functions; integration testing checks interactions between modules; system testing validates the full application; and acceptance testing ensures the product meets business needs. From a technical perspective, each level focuses on different risks and objectives—unit tests catch logical errors, integration tests catch interface issues, system tests validate end-to-end behavior, and acceptance tests ensure readiness for production.

---

## 7. What is Unit Testing?

Unit testing involves testing the smallest components of the application, usually functions or methods, to ensure they work independently. Developers typically write unit tests before or during coding to verify logic and prevent small issues from becoming big problems. Technically, unit testing ensures that each module behaves correctly under various inputs, handles errors properly, and returns accurate results. It is fast, automated, and essential for continuous integration. Tools like JUnit, NUnit, TestNG, and PyTest are commonly used. Unit testing forms the foundation for stable software development.

---

## 8. What is Integration Testing?

Integration testing checks whether different modules in the application work together correctly. After individual units are tested, they are combined and tested to verify their interactions. From a simple explanation, integration testing ensures that data flows correctly between modules and that the system functions smoothly as components interact. Technically, it helps identify interface mismatches, communication failures, incorrect APIs, and data dependency issues. It is crucial for complex systems where multiple modules must interact seamlessly. Approaches include top-down, bottom-up, hybrid, and incremental integration testing.

---

## 9. What is System Testing?

System testing evaluates the complete application to ensure it works as a unified whole. It checks whether all modules, interfaces, and integrated components meet the functional and non-functional requirements. In simple terms, system testing is the stage where testers validate the entire system exactly as the end user would experience it. Technically, it covers functional testing, security testing, performance testing, usability testing, and reliability testing. System testing ensures the product meets quality standards, follows business rules, and behaves correctly across all supported environments.

---

## 10. What is Acceptance Testing?

Acceptance testing is the final phase of testing, where the client or end users verify whether the software meets their business requirements. In simple terms, it ensures the product is ready for real-world use. Technically, acceptance testing evaluates whether the software satisfies acceptance criteria, handles real workflows, and meets all contractual and regulatory requirements. User Acceptance Testing (UAT) focuses on usability and functionality, while Operational Acceptance Testing (OAT) ensures the system is ready for deployment. Approval in this phase means the product is ready to go live.

---

## 11. Difference Between Unit Testing and Integration Testing

Unit testing focuses on verifying individual components, while integration testing ensures that these components work together correctly. In simple terms, unit testing checks whether one piece of code works alone, whereas integration testing checks whether two or more pieces communicate properly. Technically, unit tests help catch logical and coding errors, while integration tests identify interface issues, data flow problems, and API mismatches. Unit testing is done earlier in the development cycle, usually by developers, and integration testing follows, often done by testers or combined teams.

---

## 12. What Are the Approaches to Integration Testing?

Integration testing can be performed using multiple approaches depending on the complexity and structure of the application. The Big-Bang approach integrates all modules at once; the Top-Down approach starts with top-level modules; the Bottom-Up approach starts with lower-level modules; and the Hybrid (Sandwich) approach combines the benefits of both. The Incremental approach integrates and tests modules step-by-step. Each method has advantages and technical considerations related to debugging effort, development speed, and dependency management. The chosen strategy depends on system architecture and project timelines.

---

## 13. What is Big-Bang Integration Testing?

Big-Bang integration testing involves integrating all modules together and testing the entire system as a whole. This approach is simple to implement because no stubs or drivers are required, and all interactions are tested simultaneously. From a simple explanation, it means waiting until all components are ready before beginning integration testing. Technically, Big-Bang makes debugging difficult because when a defect occurs, it’s hard to identify which module caused it. It also delays testing until late in the cycle, increasing the risk of discovering critical issues too late.

---

## 14. Advantages and Disadvantages of Big-Bang Testing

The main advantage of Big-Bang testing is its simplicity—testers can test all modules together without worrying about creating stubs or drivers. It works well for small systems where debugging is manageable. However, disadvantages are significant: debugging is difficult because multiple modules interact simultaneously, testing begins late in the project, and defects may be hard to isolate. Technically, this approach increases project risk and is not recommended for large or complex systems with many dependencies.

---

## 15. What is Incremental Integration Testing?

Incremental integration testing integrates and tests modules step-by-step rather than all at once. In simple terms, this approach allows testers to check each module’s interactions as they are added, making it easier to identify where defects occur. Technically, incremental testing improves defect localization, enhances test quality, and reduces risk. It requires stubs or drivers to simulate missing modules, but it ensures systematic and controlled testing. This method is preferred for large systems with complex module interactions.

---

## 16. Advantages and Disadvantages of Incremental Testing

The advantage of incremental testing is that defects can be isolated easily because testing happens after each integration step. It also allows early testing and reduces overall project risk. From a technical perspective, it supports modular development and continuous verification of system behavior. However, disadvantages include the need for stubs and drivers, more setup effort, and longer testing cycles. Despite the drawbacks, incremental testing is widely used because it improves test accuracy and reliability.

---

## 17. Difference Between Integration Testing and System Testing

Integration testing focuses on verifying that modules communicate correctly, whereas system testing validates the entire application. In simple terms, integration testing checks whether modules work well together, while system testing checks the behavior of the whole system. Technically, integration testing is concerned with data flow, interfaces, and module interactions, whereas system testing assesses end-to-end functionality, performance, security, and user experience. Integration testing occurs before system testing in the testing lifecycle.

---

## 18. Difference Between System Testing and Acceptance Testing

System testing validates the entire application from a technical perspective, ensuring it meets functional and non-functional requirements. Acceptance testing, on the other hand, validates the application from the business perspective, ensuring it meets user needs. In simple terms, system testing is done by QA teams, while acceptance testing is done by clients or end users. Technically, system testing checks internal behavior and performance, while acceptance testing checks business workflows, compliance, and real-world usability. Acceptance testing is the final gate before release.

---

## 19. Types of Acceptance Testing

Acceptance testing includes several types depending on business needs. User Acceptance Testing (UAT) validates usability and functionality from the end-user’s perspective. Operational Acceptance Testing (OAT) checks deployment readiness, backup systems, and recovery processes. Contract Acceptance Testing ensures contractual requirements are met, while Regulation Acceptance Testing ensures compliance with industry standards or government rules. Each type plays a technical role in ensuring the system is fit for its intended environment and users.

---

## 20. What is User Acceptance Testing (UAT)?

User Acceptance Testing (UAT) is the final phase where real users test the application to ensure it meets their business requirements. In simple terms, it confirms whether the software works as expected in real-world scenarios. Technically, UAT checks functional accuracy, workflow correctness, data handling, usability, and business rule compliance. It validates acceptance criteria and ensures the system is ready for production. Approval from UAT indicates that the product is ready for deployment.

---

## 21. What is Functional Testing?

Functional testing validates whether the application’s features work according to the requirements. In simple terms, it answers the question: “Does the system do what it is supposed to do?” Technically, functional testing checks inputs, outputs, data flow, error handling, and overall behavior based on business rules. It does not focus on performance or internal code structure. It includes techniques such as boundary value analysis, equivalence partitioning, and decision tables. Functional testing ensures that every feature behaves correctly under various conditions.

---

## 22. Types of Functional Testing

Functional testing includes various types such as smoke testing, sanity testing, regression testing, integration testing, system testing, and UAT. Smoke testing checks basic stability, while sanity testing verifies a small section after fixes. Regression testing ensures new changes do not break existing features. Integration and system testing validate module interactions and full application behavior. Technically, each type ensures functionality correctness from different perspectives and levels of the software development lifecycle.

---

## 23. What is Smoke Testing?

Smoke testing is a quick, high-level test to determine whether the major functionalities of an application are working and whether the build is stable enough for deeper testing. In simple terms, it ensures the software is testable. Technically, smoke testing checks critical paths, such as login, navigation, or key workflows. If smoke testing fails, the build is rejected to prevent time waste. It serves as the first checkpoint in the testing cycle.

---

## 24. What is Sanity Testing?

Sanity testing is a narrow and deep test conducted on a specific functionality after bug fixes or minor changes. In simple terms, it verifies that a particular section of the application works as expected. Technically, sanity testing checks whether fixes were successful and did not impact related areas. It is performed quickly without executing full regression suites. Sanity testing helps ensure stability before moving into detailed testing.

---

## 25. Difference Between Smoke and Sanity Testing

Smoke testing ensures the entire build is stable enough for detailed testing, while sanity testing ensures specific functionality works correctly after fixes. In simple terms, smoke testing is broad and shallow, whereas sanity testing is narrow and deep. Technically, smoke testing validates critical flows like login or dashboard loading, while sanity testing focuses on verifying targeted components. Smoke testing is performed on new builds, and sanity testing is performed after bug fixes.

---

# ---------------------------------------------------------
# PART 2 — QUESTIONS 26 TO 50  
# ---------------------------------------------------------

## 26. What is Regression Testing?

Regression testing ensures that any new changes, such as bug fixes or enhancements, do not negatively impact the existing functionalities of the application. In simple words, when developers modify the code, we retest previously working features to confirm the new change hasn’t broken anything unintentionally. Technically, regression testing checks software stability, verifies backward compatibility, and ensures that integration points are functioning as expected. It is performed repeatedly during the development cycle, especially when code changes are frequent. Regression suites often grow over time and are ideal candidates for automation because they are repetitive and time-consuming to execute manually.

---

## 27. When Do We Perform Regression Testing?

Regression testing is performed whenever there is a code change that might impact existing functionality. This includes after bug fixes, new feature additions, code refactoring, or performance optimizations. In simple explanation, any time developers touch the code, testers should check that the earlier working features still behave correctly. Technically, regression testing ensures code stability and prevents new bugs from being introduced into stable areas. It is also performed before major releases, during sprint cycles in Agile, and during continuous integration pipelines. Its main goal is maintaining the integrity of the software as it evolves.

---

## 28. What is Retesting?

Retesting is the process of verifying a defect after it has been fixed by the developer. In simple words, testers check the same scenario again to confirm the bug is resolved. Retesting always focuses on the *specific* defect that was previously reported. Technically, retesting is performed on failed test cases only, using the exact steps and data that originally triggered the bug. Unlike regression testing, retesting does *not* check for side effects; it only checks whether the fix works correctly. Retesting is mandatory after every bug fix to ensure the problem is fully resolved before moving forward.

---

## 29. Difference Between Regression Testing and Retesting

Regression testing ensures that existing functionalities still work after changes, while retesting ensures that a specific bug fix actually works. In simple terms, retesting focuses on *one* issue, whereas regression testing focuses on the *whole impacted system*. Technically, retesting is performed using failed test cases, while regression testing executes passed test cases to verify stability. Retesting is mandatory, while regression depends on the project cycle and risk levels. Retesting checks correctness of fixes, and regression checks absence of unintended side effects. Both are essential components of a complete testing strategy.

---

## 30. What is Exploratory Testing?

Exploratory testing is a testing approach where testers learn the application and test it simultaneously without predefined test cases. In simple explanation, testers use their intuition, experience, and creativity to discover defects that scripted testing may miss. Technically, exploratory testing is highly skilled and involves understanding workflows, identifying risks, and dynamically creating test ideas. It is effective when requirements are unclear, time is limited, or when testers want to uncover hidden issues. Exploratory testing often reveals usability problems, edge case defects, and logical inconsistencies that structured testing may overlook.

---

## 31. What is Ad-hoc Testing?

Ad-hoc testing is an informal testing technique performed without planning or documentation. In simple words, it means freely exploring the application to find defects using creativity and experience. Technically, ad-hoc testing is unstructured and relies heavily on the tester’s domain knowledge and understanding of application behavior. It is particularly useful when time is limited, and testers want to quickly identify major issues. While it lacks documentation, it can uncover unique defects because of the tester’s natural exploration of unusual or unexpected paths. However, it should complement—not replace—structured testing.

---

## 32. What is a Test Case?

A test case is a detailed document that specifies the steps, inputs, conditions, and expected results used to validate a specific functionality of the application. In simple terms, it describes *how* to test something and what outcome we expect. Technically, a good test case includes test data, preconditions, postconditions, priority, expected output, and actual output. Test cases help ensure coverage, maintain consistency, and support traceability to requirements. They also reduce ambiguity and make it easier for new testers to understand how to validate the system. Well-written test cases improve test efficiency and accuracy.

---

## 33. What is a Test Scenario?

A test scenario is a high-level representation of what needs to be tested. In simple explanation, it answers the question: “What should we test?” without specifying detailed steps. Technically, test scenarios are derived from requirements and represent end-to-end user flows. They help identify major functionalities, improve coverage, and help stakeholders visualize testing scope. One scenario may correspond to multiple test cases. Test scenarios are easier to maintain than detailed test cases and are especially useful in Agile environments where documentation must be lightweight but effective.

---

## 34. Difference Between Test Case and Test Scenario

A test scenario describes “what to test,” while a test case describes “how to test.” Simply put, scenarios are high-level and speak about user actions, while test cases contain detailed steps, inputs, and validations. Technically, scenarios offer broad coverage and are easy to maintain, while test cases ensure accuracy, reproducibility, and completeness. Scenarios are ideal for Agile projects with frequent changes, whereas test cases are suitable for stable requirements. Both are essential: scenarios give direction, and test cases give structure and clarity.

---

## 35. What is the Bug Life Cycle?

The bug life cycle represents the journey of a defect from discovery to closure. In simple explanation, it describes each phase a bug goes through until it is resolved. Technically, the lifecycle includes statuses such as New, Assigned, Open, Fixed, Retest, Reopen, Verified, Closed, Rejected, and Deferred. Each status indicates the bug’s current state and ownership. A well-defined bug life cycle ensures transparency, accountability, and efficient defect management. It helps teams track progress, analyze delays, and maintain quality throughout development.

---

## 36. What is Severity?

Severity indicates the impact of a defect on the functionality of the application. In simple terms, it describes how serious the defect is. Technically, severity reflects the technical damage caused by a defect, such as system crashes, data loss, or broken workflows. It is typically assigned by testers. The classifications include Critical, Major, Moderate, and Minor. Severity helps prioritize issues from a technical perspective and guides developers on the urgency of fixing functionality-related problems. High-severity defects must be addressed quickly because they significantly affect system operations.

---

## 37. What is Priority?

Priority defines how urgently a defect needs to be fixed from a business perspective. In simple words, it tells developers which bugs to fix first. Technically, priority is set by product owners or managers based on customer needs, deadlines, and release goals. A low-severity defect can still have high priority if it affects key customer workflows. Priority levels often include High, Medium, and Low. While severity focuses on technical impact, priority focuses on business urgency, ensuring that critical user-facing issues are addressed quickly.

---

## 38. Difference Between Severity and Priority

Severity describes the technical impact of a defect, while priority describes the business urgency of fixing it. In simple explanation, severity is about *how bad* the defect is, and priority is about *how fast it needs to be fixed*. Technically, severity is assigned by testers, whereas priority is assigned by product managers or clients. A defect can be high severity but low priority (e.g., an error in a rarely used module) or low severity but high priority (e.g., spelling error on the login page). Both help teams decide bug resolution order.

---

## 39. What is a Bug/Defect?

A bug or defect is a mismatch between the expected result and the actual result in the application. In simple words, if the software behaves incorrectly or unexpectedly, it is a defect. Technically, defects occur because of incorrect logic, misinterpreted requirements, coding errors, integration issues, or configuration problems. Bugs can affect functionality, performance, reliability, or user experience. Testers identify defects, log them in a tracking system, and work with developers to ensure they are resolved. Detecting and fixing defects is central to delivering high-quality software.

---

## 40. What is Defect Leakage?

Defect leakage refers to bugs that escape from the testing phase and are discovered later in production or by end users. In simple terms, it means testers missed the defect. Technically, defect leakage indicates gaps in test coverage, incomplete test cases, poor environment setup, or overlooked scenarios. Leakage is a critical QA metric because it reflects inefficiencies in the testing process. Reducing leakage requires stronger test design, better regression coverage, exploratory testing, and improved collaboration between teams.

---

## 41. What is Defect Density?

Defect density is a metric used to measure the number of defects relative to the size of the software module. In simple terms, it tells how many bugs exist per unit of code. Technically, defect density is calculated as:  
**Defect Density = Total Defects / Size of Software (e.g., per KLOC)**  
A higher defect density indicates lower code quality. This metric helps compare different modules, identify risky areas, and evaluate the effectiveness of testing and development processes. It is widely used in quality audits and process improvement activities.

---

## 42. What is Test Coverage?

Test coverage measures how much of the software has been tested. In simple words, it shows whether we have tested all required areas. Technically, test coverage can refer to requirement coverage, code coverage, decision coverage, and scenario coverage. High test coverage ensures fewer gaps in the testing process and reduces the likelihood of defect leakage. It is an essential metric for evaluating test completeness and effectiveness. Measuring coverage helps teams identify untested areas and improve test case quality.

---

## 43. What is Test Planning?

Test planning is the process of defining the scope, strategy, resources, schedule, and objectives for testing. In simple terms, it tells us how testing will be done. Technically, a test plan includes timelines, test environments, tools, risks, test types, roles, responsibilities, entry/exit criteria, and deliverables. It is created by test leads or managers and acts as a blueprint for testing activities. A well-prepared test plan improves coordination, reduces risks, and ensures efficient execution of testing tasks.

---

## 44. What is Test Strategy?

Test strategy is a high-level document that outlines the overall approach to testing across the organization. In simple explanation, it describes the “big picture” of how testing should be performed. Technically, a test strategy includes testing levels, testing types, tools, risk management techniques, documentation standards, and quality goals. It is typically created by a QA manager and remains stable across multiple projects. The strategy ensures consistency, standardization, and quality across testing practices.

---

## 45. Difference Between Test Plan and Test Strategy

A test plan is a project-specific document describing *how testing will be executed*, while a test strategy is an organization-level document describing *how testing should be approached in general*. In simple terms, the test plan is hands-on, while the test strategy is high-level. Technically, a test plan includes resources, schedules, environments, and test cases; a test strategy includes methodology, standards, risk management, and quality benchmarks. The test plan changes frequently with the project, whereas the strategy remains stable.

---

## 46. What is STLC?

The Software Testing Life Cycle (STLC) describes the structured process followed during testing. In simple explanation, it is the step-by-step workflow from requirement analysis to test closure. Technically, STLC includes phases such as Requirement Analysis, Test Planning, Test Design, Environment Setup, Test Execution, Defect Reporting, and Test Closure. Each phase has specific entry and exit criteria. STLC ensures organized, consistent, and efficient testing.

---

## 47. What is RTM?

A Requirement Traceability Matrix (RTM) is a document that maps requirements to their corresponding test cases. In simple words, it ensures that every requirement has at least one associated test. Technically, RTM helps track coverage, identify missing tests, perform impact analysis, and maintain alignment between development and testing. It is a crucial tool during audits and helps prevent requirement gaps.

---

## 48. What Are Entry and Exit Criteria?

Entry criteria define the conditions that must be met before testing can begin, while exit criteria define when testing can stop. In simple terms, entry criteria ensure readiness, and exit criteria ensure completeness. Technically, entry criteria include approved requirements, prepared test cases, and a stable environment. Exit criteria include completed test execution, resolved critical defects, and achieved coverage targets. These criteria help maintain process discipline and quality.

---

## 49. What is Test Closure?

Test closure is the final phase of the testing lifecycle where testing activities are formally completed and documented. In simple terms, it summarizes the entire testing process. Technically, test closure activities include preparing test summary reports, analyzing defects, evaluating test coverage, documenting lessons learned, archiving test artifacts, and providing release recommendations. Test closure ensures transparency for stakeholders and helps improve future testing efforts.

---

## 50. What is a Test Summary Report?

A test summary report presents the overall results and findings from the testing process. In simple explanation, it provides a snapshot of testing status to management. Technically, it includes details such as number of test cases executed, pass/fail rates, defect distribution, severity analysis, coverage reports, risks, and recommendations. The report helps stakeholders evaluate product quality and decide whether the application is ready for release.

---

# ---------------------------------------------------------
# PART 3 — QUESTIONS 51 TO 75  
# ---------------------------------------------------------

## 51. What is Static Testing?

Static testing is a technique where testing is performed without executing the code. In simple terms, it involves reviewing documents, requirements, designs, or even code to identify defects early in the development cycle. This type of testing focuses on preventing defects rather than detecting them after execution. Technically, static testing includes activities such as reviews, walkthroughs, inspections, and static code analysis. It ensures that requirements are correct, consistent, and complete before coding begins. Static testing helps reduce rework, improves documentation quality, and supports early identification of logical and structural issues that might become costly defects later.

---

## 52. What is Dynamic Testing?

Dynamic testing is the process of evaluating software by executing its code to verify behavior, functionality, and performance. In simple words, it checks how the application behaves when we run it. Unlike static testing, dynamic testing focuses on identifying defects that occur during execution. Technically, dynamic testing covers functional tests, regression tests, system tests, integration tests, and performance tests. It validates both positive and negative scenarios and ensures that input-output behavior matches expected results. Dynamic testing is essential for verifying real-time system behavior, memory usage, response times, and overall reliability.

---

## 53. Difference Between Static and Dynamic Testing

Static testing evaluates requirements and code without execution, while dynamic testing validates actual system behavior through execution. In simple explanation, static testing prevents defects early, and dynamic testing finds defects after code is running. Technically, static testing includes reviews and inspections, while dynamic testing includes functional, system, and performance testing. Static testing is cheap, fast, and performed early, whereas dynamic testing is more detailed, executed later, and essential for ensuring real-world functionality. Both complement each other by combining early defect prevention with thorough runtime verification.

---

## 54. What is a Walkthrough?

A walkthrough is an informal review technique in which the author of a document or code explains it to the team to gather feedback and identify potential issues. In simple terms, the creator "walks through" the document to help others understand and validate it. Technically, walkthroughs are less structured than inspections and do not require formal preparation or checklists. They are useful for identifying misunderstandings in requirements, improving design clarity, and sharing knowledge across the team. Walkthroughs help align expectations early in the process and support team collaboration.

---

## 55. What is an Inspection?

Inspection is a formal, systematic review process used to detect defects in documents or code before development or testing begins. In simple words, it is a structured technique for deeply analyzing artifacts. Technically, inspections involve defined roles—moderator, recorder, author, and reviewers—and follow a strict process including planning, preparation, inspection meeting, logging defects, and follow-up. Inspections often use checklists and metrics to ensure thoroughness. They are highly effective in identifying requirement gaps, logical flaws, coding standard violations, and architectural issues. Inspection reduces defects significantly early in the lifecycle.

---

## 56. What is Boundary Value Analysis (BVA)?

Boundary Value Analysis is a black-box test design technique that focuses on testing values at the edges of input ranges because defects commonly occur at boundaries. In simple terms, we test the minimum, maximum, and values just inside and outside these limits. Technically, BVA helps reduce the number of test cases while still achieving strong coverage by targeting the most error-prone areas. For example, if the valid input range is 1–100, we test values like 0, 1, 2, 99, 100, and 101. BVA is widely used because it catches off-by-one errors, validation defects, and calculation mistakes.

---

## 57. What is Equivalence Partitioning (EP)?

Equivalence Partitioning is a technique where input data is divided into partitions, or groups, that are expected to behave the same way. In simple explanation, we choose one value from each group instead of testing all values, reducing test effort. Technically, partitions are categorized into valid partitions (acceptable inputs) and invalid partitions (unacceptable inputs). This technique improves test efficiency by reducing redundancy and ensuring meaningful coverage. For example, if valid age is 18–60, values below 18 and above 60 belong to invalid partitions. EP ensures each logical group of inputs is tested.

---

## 58. What is Decision Table Testing?

Decision table testing is a technique used when system behavior depends on multiple conditions. In simple words, it helps test all combinations of inputs to ensure the system handles every rule correctly. Technically, decision tables list conditions and corresponding actions, forming a matrix that reveals missing rules or inconsistencies. This technique is essential for complex business logic, financial calculations, or workflow systems. Decision tables allow testers to systematically cover every logic combination, reducing the chance of untested scenarios or ambiguous behaviors in the software.

---

## 59. What is State Transition Testing?

State transition testing is used for systems that change behavior based on different states. In simple explanation, it checks how the application behaves when moving from one state to another—for example, login → dashboard → logout. Technically, this technique uses state diagrams with states, transitions, inputs, events, and outputs. It is ideal for testing UI flows, device operations, workflow systems, and embedded applications. State transition testing ensures that transitions are correct, invalid transitions are handled gracefully, and every possible state is covered.

---

## 60. What is Use Case Testing?

Use case testing validates end-to-end business scenarios based on how users interact with the application. In simple terms, it tests real-world workflows like placing an order, transferring funds, or submitting a form. Technically, use case testing is derived from use case diagrams and narratives, ensuring coverage of user goals, system responses, alternate flows, and exception paths. This technique ensures that the system meets business requirements and supports the intended user experience. Use case testing is effective for validating high-level behavior in complex systems.

---

## 61. What is Black Box Testing?

Black box testing evaluates software functionality without knowing the internal code structure. In simple words, testers focus on inputs, outputs, and overall behavior from the user perspective. Technically, black box testing uses techniques like BVA, EP, decision tables, use case testing, and exploratory testing. It ensures the application meets requirements, handles edge cases, and produces correct results. Black box testing is essential because it validates the system’s visible behavior rather than internal logic, making it suitable for functional verification.

---

## 62. What is White Box Testing?

White box testing evaluates the internal structure, logic, and code paths of the software. In simple terms, the tester needs programming knowledge to test internal flow. Technically, white box testing covers statement coverage, branch coverage, condition coverage, loops, and data flow. It ensures code quality, identifies unreachable code, optimizes logic, and checks exception handling. White box testing is typically performed by developers but may also be executed by skilled QA engineers.

---

## 63. Difference Between Black Box and White Box Testing

Black box testing focuses on validating functionality without looking at code, while white box testing focuses on internal logic and code structure. In simple explanation, black box testing tests "what" the system does, and white box tests "how" it does it. Technically, black box uses BVA, EP, and functional tests; white box uses coverage metrics, control flow graphs, and code-level validations. Both are important for delivering a complete quality solution—black box for user-level testing and white box for internal stability and correctness.

---

## 64. What is Grey Box Testing?

Grey box testing combines black box and white box testing approaches. In simple words, testers have partial knowledge of the internal system, helping them design better test cases. Technically, grey box testing can involve understanding database structures, APIs, architectural diagrams, or algorithm behavior to target high-risk modules more effectively. It helps uncover issues in interfaces, data flow, security vulnerabilities, and integration points. Grey box testing improves coverage and defect detection by combining user perspective with technical insight.

---

## 65. What is Non-Functional Testing?

Non-functional testing validates how well the system performs rather than what it does. In simple terms, it checks speed, usability, security, scalability, and reliability. Technically, non-functional testing includes performance testing, load testing, stress testing, security testing, accessibility testing, and compatibility testing. It ensures the system meets quality attributes such as response time, throughput, resource usage, and system stability. Non-functional testing is essential for user experience and system robustness.

---

## 66. What is Performance Testing?

Performance testing evaluates how the system performs under expected load. In simple explanation, it checks whether the application is fast, stable, and responsive. Technically, it measures response time, throughput, memory usage, CPU consumption, and network latency. Performance testing identifies bottlenecks and ensures the system meets performance benchmarks. Tools such as JMeter, LoadRunner, and Gatling are commonly used. It is essential for ensuring scalability and smooth user experience.

---

## 67. What is Load Testing?

Load testing checks how the system behaves under normal and expected levels of user traffic. In simple words, it ensures the application can handle the load it is designed for. Technically, load testing measures response time, concurrency handling, database behavior, and system performance at expected workload levels. It helps identify performance limitations early and ensures the system is ready for real-world usage.

---

## 68. What is Stress Testing?

Stress testing checks system stability by pushing the application beyond its normal capacity. In simple explanation, it tests how the system behaves at extreme loads or resource shortages. Technically, stress testing identifies breaking points, memory leaks, crash behavior, and recovery ability. It ensures the system fails gracefully rather than catastrophically. Stress testing is critical for identifying system limits and ensuring resilience.

---

## 69. What is Compatibility Testing?

Compatibility testing ensures the application works correctly across different browsers, devices, operating systems, network conditions, and hardware configurations. In simple words, it checks whether the app behaves consistently everywhere. Technically, compatibility testing includes browser compatibility, OS compatibility, device compatibility, and backward/forward compatibility. It is essential for web and mobile applications that support diverse user environments.

---

## 70. What is Usability Testing?

Usability testing evaluates how easy, intuitive, and user-friendly an application is. In simple terms, it checks whether users can navigate the system comfortably. Technically, usability testing analyzes UI clarity, ease of navigation, error messages, accessibility, visual design, and workflow intuitiveness. It ensures the application meets user expectations and provides a smooth experience. Usability testing helps identify design flaws that impact user satisfaction.

---

## 71. What is Automation Testing?

Automation testing uses tools or scripts to execute test cases automatically. In simple explanation, instead of testing manually, we write scripts that perform tests quicker and repeatedly. Technically, automation supports regression testing, data-driven testing, and continuous integration pipelines. It increases test coverage, reduces human error, and speeds up delivery. Automation tools include Selenium, Playwright, Cypress, Appium, and JMeter. Automation is best suited for stable, repetitive test scenarios.

---

## 72. When Should We Automate Test Cases?

Test cases should be automated when they are repetitive, stable, time-consuming, or require multiple data sets. In simple words, automation is best when manual execution becomes slow and inefficient. Technically, ideal candidates include regression tests, smoke tests, cross-browser tests, and performance tests. Automation should not be used for unstable or frequently changing features. Automating the right tests improves productivity, reduces cost, and enhances accuracy.

---

## 73. Advantages of Automation Testing

Automation testing increases execution speed, enhances coverage, and reduces manual effort. In simple terms, it helps testers complete more work in less time. Technically, automation ensures consistency, supports parallel testing, improves accuracy, and enables continuous integration. Over time, automation reduces cost by eliminating repetitive manual work. It is especially beneficial for large applications with frequent builds.

---

## 74. Disadvantages of Automation Testing

Automation testing has disadvantages such as high initial setup cost, maintenance effort, and the need for skilled resources. In simple explanation, automation cannot test everything and requires continuous updates. Technically, automation struggles with usability testing, exploratory testing, and frequently changing UIs. Incorrect scripts can produce false results. Despite limitations, automation is valuable when used strategically.

---

## 75. What is Selenium?

Selenium is an open-source automation tool used for testing web applications across multiple browsers and platforms. In simple words, it is the most popular tool for web automation. Technically, Selenium supports languages like Java, Python, C#, and JavaScript and includes components like Selenium WebDriver, Selenium Grid, and Selenium IDE. WebDriver interacts directly with browsers, while Grid enables parallel execution. Selenium is powerful for automating functional tests but requires strong technical skills to create stable scripts.

---

# ---------------------------------------------------------
# PART 4 — QUESTIONS 76 TO 100  
# ---------------------------------------------------------

## 76. What is an Automation Framework?

An automation framework is a structured approach for designing, creating, and executing automated test scripts efficiently. In simple words, it provides a set of guidelines and standards that make automation easier, maintainable, and reusable. Technically, a framework includes folder structures, reusable functions, utilities, reporting mechanisms, and data separation. Common frameworks include Data-Driven, Keyword-Driven, Hybrid, Page Object Model (POM), and BDD (Cucumber). A good framework minimizes code duplication, improves readability, enhances productivity, and helps scale testing across complex applications. It ensures consistency and reduces script maintenance over time.

---

## 77. What is API Testing?

API testing validates the functionality, reliability, performance, and security of APIs that act as the communication layer between systems. In simple terms, we test APIs directly without the UI to ensure they return correct responses. Technically, API testing checks request-response structures, status codes, data formats (JSON/XML), authentication, error handling, and performance under load. It ensures backend logic works correctly and data flows are accurate. Tools like Postman, REST Assured, Swagger, Karate, and JMeter are commonly used. API testing is faster and more stable than UI testing and is essential for modern microservices-based systems.

---

## 78. What is a Status Code in API Testing?

A status code is a numerical code returned by the server indicating the result of an API request. In simple words, it tells you whether the request was successful, failed, or caused an error. Technically, status codes fall under categories like 2xx (success), 3xx (redirection), 4xx (client errors), and 5xx (server errors). Common examples include 200 OK, 201 Created, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, and 500 Internal Server Error. Understanding these codes helps testers validate API behavior and debug issues quickly.

---

## 79. What is Postman?

Postman is a popular and user-friendly tool used for API testing. In simple terms, it allows testers to send requests to an API and check the responses. Technically, Postman supports multiple HTTP methods (GET, POST, PUT, DELETE), authorization mechanisms, environment variables, assertions, and automation via Collections and Newman. It is widely used for functional API testing, documentation, mock server creation, and collaboration across teams. Postman provides detailed response insights like status codes, headers, response time, and data formatting. It enhances productivity and is ideal for manual and automated API workflows.

---

## 80. What is JMeter?

JMeter is an open-source tool used mainly for performance, load, and stress testing. In simple terms, it simulates multiple virtual users to test how well an application performs under high traffic. Technically, JMeter supports testing of web applications, REST APIs, SOAP services, databases, and FTP servers. It can measure response time, throughput, latency, error rate, and server resource usage. JMeter allows load distribution across machines using remote testing. It is essential for identifying bottlenecks, determining system limits, and validating scalability or reliability before releasing the application to real users.

---

## 81. What is Agile Testing?

Agile testing is a testing approach that aligns with Agile development principles where testing happens continuously throughout the development cycle. In simple words, testers and developers work together, and testing begins from day one. Technically, Agile testing supports short sprints, fast feedback, continuous integration, and iterative development. Testers participate in requirement discussions, user story reviews, and sprint planning. The focus is on collaboration, adaptability, and delivering working software quickly. Agile testing ensures issues are caught early, improving product quality and reducing rework.

---

## 82. What is Scrum?

Scrum is a widely used Agile framework that divides development into short, time-bound iterations called sprints. In simple terms, it helps teams work more efficiently by breaking down work into manageable chunks. Technically, Scrum defines roles such as Product Owner, Scrum Master, and Development Team; and ceremonies like Sprint Planning, Daily Standups, Sprint Review, and Sprint Retrospective. The framework encourages collaboration, transparency, and continuous improvement. Scrum helps deliver high-quality increments of software frequently while adapting to changing requirements.

---

## 83. What Are the Roles in Scrum?

Scrum defines three major roles: the **Product Owner**, the **Scrum Master**, and the **Development Team** (which includes testers). In simple terms, the Product Owner manages the product backlog and defines priorities; the Scrum Master ensures the team follows Scrum rules and removes blockers; and the Development Team creates and tests the product increment. Technically, each role has clear responsibilities—Product Owner ensures value delivery, Scrum Master facilitates processes, and the team executes sprint tasks. This separation ensures alignment, efficiency, and accountability within the Agile process.

---

## 84. What Are the Scrum Ceremonies?

Scrum ceremonies are structured meetings designed to support Agile development. In simple words, they help teams plan, track, and improve work. Technically, the ceremonies include:  
- **Sprint Planning:** Define sprint goals and tasks.  
- **Daily Standup:** 15-minute daily progress discussion.  
- **Sprint Review:** Demonstrate completed work to stakeholders.  
- **Sprint Retrospective:** Analyze what went well and what needs improvement.  
These ceremonies ensure transparency, feedback, and continuous improvement throughout the development cycle.

---

## 85. What is a Sprint?

A sprint is a time-boxed iteration, usually 1–4 weeks, during which the team works on selected items from the product backlog. In simple terms, it is a short period where the team focuses on delivering a small, usable software increment. Technically, a sprint has a defined goal, scope, and duration. Work cannot be changed mid-sprint, ensuring stability and predictability. At the end of the sprint, the team delivers a potentially shippable product increment. Sprints support continuous development and help teams deliver value quickly.

---

## 86. What is a Product Backlog?

A product backlog is a prioritized list of features, enhancements, defect fixes, and requirements for the product. In simple explanation, it is the "to-do list" for the entire project. Technically, the backlog is maintained by the Product Owner and contains user stories, acceptance criteria, priority, and estimates. It evolves continuously based on user feedback, business needs, and market changes. The backlog ensures clarity, transparency, and proper planning for upcoming sprints. It is the central source of truth for all work items.

---

## 87. What is a Sprint Backlog?

A sprint backlog contains the items selected from the product backlog for the current sprint. In simple words, it is the “commitment list” for the sprint. Technically, the sprint backlog includes user stories, tasks, acceptance criteria, and estimated hours. It is owned by the development team and updated daily during standups. The sprint backlog provides a clear, actionable plan for delivering sprint goals and helps track progress throughout the sprint.

---

## 88. What is a User Story?

A user story is a requirement written from the user’s perspective. In simple terms, it explains what the user wants and why. The format is:  
**As a [user], I want [function], so that [benefit].**  
Technically, user stories contain acceptance criteria, scope, dependencies, and priority. They promote collaboration, clarity, and shared understanding. User stories help break complex requirements into small, testable pieces. They are central to Agile communication and planning.

---

## 89. What is Acceptance Criteria?

Acceptance criteria are the conditions a user story must meet for it to be accepted as complete. In simple explanation, they describe what “done” means for that user story. Technically, acceptance criteria define functional behavior, constraints, validation rules, and expected outputs. They guide developers on what to build and testers on what to verify. Well-defined acceptance criteria reduce ambiguity, improve test coverage, and ensure the user story delivers expected value.

---

## 90. What is the Definition of Done (DoD)?

The Definition of Done is a shared checklist that ensures every work item meets quality standards before being marked as complete. In simple terms, it confirms that the work is fully finished. Technically, DoD may include conditions like: code written, unit tests passed, regression executed, documentation updated, code reviewed, and acceptance criteria met. DoD ensures consistency, prevents incomplete work, and maintains quality across sprints. It acts as a contract between the team and stakeholders.

---

## 91. What is SQL?

SQL (Structured Query Language) is a standard language used to store, retrieve, manage, and manipulate data in relational databases. In simple terms, SQL allows testers to validate backend data. Technically, SQL includes commands like SELECT, INSERT, UPDATE, DELETE, JOIN, and WHERE clauses. Testers use SQL to verify data accuracy, check constraints, validate transactions, and ensure functional correctness. SQL is essential for backend, API, and integration testing.

---

## 92. What is a Primary Key?

A primary key is a unique identifier for each record in a database table. In simple words, no two rows can have the same primary key, and it cannot be null. Technically, the primary key enforces entity integrity and speeds up data retrieval. Examples include EmployeeID or OrderID. Primary keys ensure uniqueness, support indexing, and help maintain structured relationships with other tables.

---

## 93. What is a Foreign Key?

A foreign key creates a link between two tables and ensures referential integrity. In simple explanation, it is a column in one table that refers to the primary key of another table. Technically, foreign keys prevent invalid data insertion and ensure relational consistency. They are essential for modeling relationships like one-to-many or many-to-many. Foreign keys help maintain structured and meaningful connections within databases.

---

## 94. What is JOIN in SQL?

JOIN is used to retrieve data from multiple tables based on a related column. In simple terms, it allows you to combine data from different tables. Technically, SQL supports INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL JOIN, and CROSS JOIN. Each type defines how matching and non-matching records are handled. JOINs are essential for verifying relational data, validating API responses, and performing complex database checks.

---

## 95. What is Web Application Testing?

Web application testing ensures that a website functions correctly across different browsers, devices, networks, and conditions. In simple words, it checks the UI, functionality, usability, performance, security, and compatibility of a web application. Technically, testers validate links, forms, cookies, sessions, navigation, responsiveness, and browser behavior. It includes functional testing, UI testing, cross-browser testing, load testing, and security testing. Web testing ensures smooth user experience and stability.

---

## 96. What is Mobile Testing?

Mobile testing ensures mobile apps function correctly across不同 devices, screen sizes, resolutions, and OS versions. In simple terms, it verifies usability, performance, network behavior, installation, and gestures like swipe or tap. Technically, mobile testing includes functional testing, compatibility testing, interrupt testing, memory testing, and battery performance testing. Tools like Appium and Espresso help automate mobile testing. It ensures mobile apps provide consistent behavior across diverse environments.

---

## 97. Difference Between Web Testing and Mobile Testing

Web testing focuses on browser-based applications, while mobile testing focuses on native and hybrid apps. In simple explanation, web apps run on desktops and mobiles through a browser, but mobile apps run directly on devices. Technically, mobile testing must handle gestures, sensors, OS fragmentation, network transitions, and app store guidelines. Web testing has broader browser compatibility needs but fewer hardware considerations. Both require different tools, strategies, and environments.

---

## 98. What is Security Testing?

Security testing ensures the application is protected against threats and vulnerabilities. In simple words, it checks whether unauthorized users can access or harm the system. Technically, security testing includes SQL injection, cross-site scripting, authentication testing, authorization checks, session handling, data encryption validation, and penetration testing. It ensures data protection, compliance, and system resilience. Security testing is critical for applications dealing with sensitive data such as banking, healthcare, and e-commerce.

---

## 99. What is Vulnerability Testing?

Vulnerability testing identifies weaknesses in software, systems, or networks before attackers exploit them. In plain terms, it finds security holes. Technically, vulnerability testing uses automated scanners like Nessus, Burp Suite, and OWASP ZAP to detect misconfigurations, outdated libraries, insecure endpoints, and coding vulnerabilities. It is often performed before penetration testing and helps organizations strengthen their security posture. Vulnerability testing is essential for preventing breaches and ensuring compliance with security standards.

---

## 100. What is End-to-End Testing?

End-to-end testing validates a complete workflow from start to finish to ensure all integrated components work together as expected. In simple explanation, it tests real user flows—like logging in, performing transactions, receiving notifications, and logging out. Technically, end-to-end testing covers UI, APIs, databases, third-party services, and backend systems. It ensures data flow is correct, dependencies work properly, and the system supports real-world use cases. End-to-end testing is crucial for validating overall system stability and business processes.

---




