Zuri Stays – Intelligent Stay Matcher Agent

Four-Week AI Automation Internship Project | Afriminds AI & Automation Internship Programme

Role: Intern 6 – Agentic AI Lead, Stay Matcher
Project: Zuri Stays
Project Duration: Four Weeks
Project Status: Prototype developed, matching tested, further end-to-end validation and production deployment pending.

---

1. Project Overview

The Zuri Stays Stay Matcher Agent is an AI automation project designed to help guests identify suitable short-let apartments based on their accommodation requirements.

The project focused on developing an automated matching process that collects guest preferences, evaluates available property information and recommends suitable apartments from the Zuri Stays Central CRM.

The agent considers important requirements such as:

- Preferred location.
- Check-in and check-out dates.
- Number of guests.
- Maximum nightly budget.
- Bedroom requirements.
- Essential property features and preferences.

The system was designed to improve the apartment enquiry process, reduce manual property searches and support more consistent recommendations.

As Intern 6, I was responsible for designing and developing the Stay Matcher Agent throughout the four-week internship.

2. Business Problem

Guests searching for short-let apartments need to find properties that satisfy several requirements simultaneously.

Manually comparing apartment locations, prices, bedroom configurations, guest capacity and property features can make the enquiry process time-consuming.

Zuri Stays needed a more structured approach to collecting guest requirements and identifying suitable apartments.

The Stay Matcher project addressed this challenge through an automated property-matching workflow.

3. Project Objectives

The main objectives were to:

1. Design a structured guest requirement collection process.
2. Define apartment-matching rules and decision logic.
3. Connect guest enquiries with property information in Airtable.
4. Develop an automated apartment recommendation workflow.
5. Record matching outcomes in the Enquiry CRM.
6. Test successful matches, unsuccessful matches and incomplete enquiries.
7. Document the system for future improvements and deployment.

4. Technology Stack

Technology| Purpose
Zapier| Workflow automation and integration
Airtable| Central property database and enquiry management
Tally| Guest enquiry and preference collection
JavaScript| Data preparation and apartment-matching logic
HTML| Browser-based prototype demonstration
ChatGPT / AI-assisted development| Technical planning and development support

5. System Architecture

The Stay Matcher workflow was designed to connect guest submissions with property and booking information.

Workflow Sequence

1. Tally Trigger: Receives the guest's accommodation requirements.
2. Airtable – Central CRM: Retrieves apartment records.
3. Airtable – Bookings: Retrieves booking information for matching considerations.
4. JavaScript – Booking Preparation: Organises booking records for the matching process.
5. JavaScript – Stay Matcher V2: Evaluates guest requirements against property information and matching conditions.
6. JavaScript – Recommendation Processing: Separates recommendation results into usable outputs.
7. Airtable – Enquiry CRM: Creates an enquiry record containing the guest's information and matching outcome.

Architecture Flow

Guest Enquiry → Tally → Airtable Central CRM → Booking Records → JavaScript Matching Engine → Recommendation Processing → Airtable Enquiry CRM.

6. Apartment-Matching Logic

The matching engine evaluates property records against the guest's stated requirements.

Main Matching Conditions

Location: The property must match the guest's preferred area.

Guest Capacity: The apartment must accommodate the requested number of guests.

Budget: The nightly rate must not exceed the guest's maximum budget.

Bedrooms: The apartment must satisfy the minimum bedroom requirement.

Property Features: Essential features must be present. Optional preferences can help rank suitable recommendations.

Availability: Booking information must be considered separately from property suitability. A property record alone does not establish availability for requested dates.

The system should not confirm availability without reliable verification.

7. Four-Week Development Journey

Week 1 – Discovery, Design and Decision Logic

The first week focused on designing the Stay Matcher Agent before implementation.

Key activities included:

- Defining the project overview and objectives.
- Identifying the required Central CRM and Enquiry CRM data fields.
- Designing the questions the agent should ask guests.
- Establishing apartment-matching rules.
- Defining expected recommendation outputs.
- Creating five guest test personas.
- Documenting assumptions, limitations and implementation considerations.

Deliverable: Stay Matcher Agent Design Document.

Week 2 – Prototype Development

The second week focused on moving from design into practical implementation.

Key activities included:

- Developing the initial Stay Matcher prototype.
- Structuring guest preference collection.
- Preparing apartment-matching scenarios.
- Using property information to evaluate guest requirements.
- Developing matching logic for different guest needs.
- Documenting the five test personas.

The prototype submission notes also documented a self-contained HTML demonstration using a sample catalogue of three apartments.

Deliverable: Stay Matcher prototype and implementation documentation.

Week 3 – Workflow Integration and Testing

The third week focused on connecting the matching process to the CRM environment and improving the workflow.

Key activities included:

- Connecting guest enquiry information with Airtable.
- Retrieving property and booking records.
- Developing the JavaScript matching process.
- Processing recommendation outputs.
- Preparing matching results for the Enquiry CRM.
- Debugging and improving the matching workflow.
- Testing successful and unsuccessful matching scenarios.

A significant achievement was obtaining a successful matching result for the test enquiry involving Lekki Phase 1, five guests and a two-bedroom requirement.

The successful result identified ZS-L03 as the recommended apartment.

Deliverable: Integrated Stay Matcher workflow with a documented successful matching result.

Week 4 – Finalisation, Testing and Handover

The final week focused on documenting the workflow, reviewing test results and identifying outstanding implementation requirements.

Key activities included:

- Documenting the seven-step automation workflow.
- Recording the matching logic.
- Reviewing successful and unsuccessful matching outcomes.
- Defining a 20-scenario validation matrix.
- Documenting technical limitations.
- Preparing recommendations for further testing and deployment.

The Zapier trial expired, preventing continued execution of the workflow. The automation was subsequently disabled.

The 20-scenario validation matrix was documented but not fully executed.

Deliverable: Stay Matcher final report and handover documentation.

8. Testing and Validation

Testing focused on evaluating whether the matching logic could identify suitable properties and handle enquiries that did not satisfy the matching conditions.

Successful Matching Test

Guest Requirements:

- Location: Lekki Phase 1.
- Number of guests: 5.
- Bedrooms: 2.
- Maximum nightly budget: ₦100,000–₦129,999.

Observed Result:

Test Result| Output
Match Status| Match Found
Match Count| 1
Recommended Unit| ZS-L03

ZS-L03 satisfied the tested requirements based on its recorded property information.

Unsuccessful Matching Tests

The project also considered situations where:

- No apartment satisfies the guest's budget.
- No property accommodates the requested number of guests.
- The preferred location has no suitable matching property.
- Essential property features are missing.
- The guest provides insufficient information.

In these situations, the intended behaviour is to explain that no suitable match has been identified or request the missing information.

A no-match outcome within the sample catalogue does not establish that the entire Zuri Stays portfolio has no suitable apartment.

Further Validation Required

Although earlier tests demonstrated match and no-match outcomes, the full 20-scenario validation matrix remained unexecuted.

Additional testing is required to validate all matching conditions, edge cases, booking conflicts and complete enquiry-to-CRM execution.

9. Technical Challenges and Limitations

Several limitations affected the project's final implementation stage.

Zapier Trial Expiration: The free trial expired, preventing continued execution and further testing of the automation.

Sample Data: The initial browser-based prototype used three documented sample properties rather than the complete 24-unit Central CRM catalogue.

Availability Verification: Reliable date-specific availability verification requires further validation against booking records.

End-to-End Testing: The complete 20-scenario validation matrix was defined but not executed.

Production Deployment: Website integration and production deployment remained outstanding.

These limitations were documented to ensure that the prototype was not presented as a fully deployed production system.

10. Key Achievements

- Designed a structured apartment-matching system.
- Developed guest requirement collection and decision logic.
- Built a browser-based prototype.
- Developed a seven-step Zapier automation workflow.
- Integrated guest enquiry and property information processes.
- Implemented JavaScript-based matching logic.
- Obtained a successful matching result for ZS-L03.
- Documented unsuccessful matching scenarios.
- Prepared technical documentation and handover recommendations.

11. Future Improvements

The following improvements are recommended:

1. Restore the automation environment and continue workflow testing.
2. Import and validate the complete Central CRM property catalogue.
3. Strengthen date-specific availability verification.
4. Execute the complete 20-scenario validation matrix.
5. Complete end-to-end testing from guest enquiry to CRM record creation.
6. Improve error handling and matching-result validation.
7. Integrate the agent into the Zuri Stays website or an approved guest communication channel.
8. Complete production deployment and operational handover.

12. Professional Learning Outcomes

This project provided practical experience in:

- AI agent design and development.
- Business process automation.
- CRM integration.
- Workflow architecture.
- JavaScript-based decision logic.
- Data preparation and validation.
- Automated recommendation systems.
- Software testing and documentation.
- Identifying implementation risks and deployment requirements.

It also demonstrated the importance of distinguishing between a successful prototype test and a fully validated production system.

13. Project Evidence

This repository includes supporting project documentation and implementation evidence.

- Week 1 – Stay Matcher Agent Design.
- Week 2 – Prototype Development and Progress.
- Week 3 – Integration and Testing.
- Week 4 – Final Report and Handover.
- Prototype submission notes.
- Workflow screenshots and implementation evidence.

Additional screenshots and supporting documentation will be organised in the project folders.

---

Project: Zuri Stays – Intelligent Stay Matcher Agent
Programme: Afriminds AI & Automation Internship Programme
Contribution: Intern 6 – Agentic AI Lead, Stay Matcher
Project Status: Prototype developed; further end-to-end testing and production deployment pending.
