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
### (Detailed Paragraph Explanations for Interview Speaking)

This document contains 100 Software Testing interview questions, each answered in a detailed, easy-to-understand paragraph — written exactly the way you can explain answers verbally during an interview.

---

# ✅ **1. What is Software Testing?**  
Software testing is the process of evaluating a software application to determine whether it meets the specified requirements and performs expected functions without any defects. In simple terms, it is the activity of verifying and validating software to ensure it behaves correctly, reliably, and securely under different conditions. The goal is not only to find bugs but also to improve overall product quality, ensure user satisfaction, and reduce risks before the product is released into the real world.

---

# ✅ **2. Why is Software Testing Important?**  
Software testing is important because it helps ensure that the product we deliver to customers is stable, functional, and free from critical defects. If defects remain undetected, they can cause failures in production, which may lead to financial loss, negative user experience, and reduced trust in the product. Testing also helps catch issues early in the development lifecycle, saving time and cost. Ultimately, it ensures reliability, security, and performance of the application before it reaches end-users.

---

# ✅ **3. What are the Objectives of Software Testing?**  
The main objective of software testing is to identify defects and ensure that the final product meets customer expectations. Testing verifies that all functionalities work as intended, validates the requirements, and ensures that the application is user-friendly, secure, and stable. Another key objective is to reduce the risk of failures after deployment by detecting problems early. Testing also helps build confidence among stakeholders by demonstrating that the product meets quality standards.

---

# ✅ **4. Why is Testing Called Context-Dependent?**  
Testing is considered context-dependent because the approach, strategies, tools, and techniques used vary based on the type of application, business domain, risk level, and project needs. For example, a banking application requires strong security and accuracy testing, while a gaming application focuses more on performance and graphical testing. There is no universal testing method that fits all projects; every project requires a customized approach based on its specific context.

---

# ✅ **5. What Causes Software Defects?**  
Software defects usually occur due to misunderstandings of requirements, human error, lack of communication, incorrect implementation by developers, or ambiguous business rules. Sometimes defects happen because of inadequate testing, environment issues, data mismatches, or integration problems between modules. Time pressure, incomplete documentation, and rapid changes in features also contribute to defects.

---

# (… CONTINUES …)

