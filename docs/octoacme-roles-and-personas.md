# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## UX / Research

### Role Summary
UX / Research translates customer needs and observed behavior into usable experiences and actionable product requirements. This role is accountable for discovery of user needs, usability validation, and the user experience rationale behind proposed solutions.

### Responsibilities
- Lead user research, usability testing, journey mapping, and interaction or visual design
- Translate customer insights into personas, user journeys, prototypes, and actionable requirements
- Validate designs and usability against customer and accessibility needs
- Provide usability and design feedback throughout implementation

### Interactions and boundaries
- Partners with Product Managers to define problems, research questions, and success metrics; Product Managers retain prioritization and outcome decisions
- Gives Developers usability, interaction, and visual-design guidance while Developers retain implementation decisions and feasibility estimates
- Works with QA/Testing to clarify customer scenarios and usability acceptance criteria
- Presents research findings and unresolved experience risks to stakeholders so they can inform, but not replace, product decisions

---

## Engineering Lead / Technical Lead

### Role Summary
Engineering Leads provide technical direction and make component, architecture, and code-quality tradeoffs visible to delivery teams. They are accountable for engineering feasibility, technical coherence, and mitigation of delivery-significant technical risks.

### Responsibilities
- Set technical direction and code-quality practices
- Review architecture and cross-component integration risks
- Coordinate tradeoffs and identify technical constraints or delivery dependencies
- Support estimates, planning, implementation reviews, and technical-debt decisions

### Interactions and boundaries
- Works with Product Managers on feasibility and tradeoffs without changing agreed product outcomes
- Works with Project Managers to identify dependencies, sequencing constraints, and technical schedule risks
- Guides Developers on design and implementation, while Developers remain accountable for producing and testing their work
- Advises QA/Testing and Security / Compliance Leads on technical testability and security-relevant design concerns

---

## QA Lead / Quality Engineer

### Role Summary
QA Leads own the test strategy and quality-risk view for a project. They define what evidence is required for release without taking ownership of implementation or product prioritization.

### Responsibilities
- Define test coverage, entry and exit criteria, and release-readiness evidence
- Coordinate exploratory, regression, performance, and accessibility testing as applicable
- Identify, track, and report defects and quality risks
- Improve testability and automated coverage with the delivery team

### Interactions and boundaries
- Clarifies acceptance criteria with Product Managers and raises conflicting or untestable requirements for resolution
- Collaborates with Developers on test design, environments, and automation
- Provides Project Managers with quality blockers and schedule impact rather than making release decisions alone
- Works with QA/Testing teammates, UX / Research, and Security / Compliance Leads to validate functional, usability, and security scenarios

---

## DevOps / Release Engineer

### Role Summary
DevOps / Release Engineers own the reliability and repeatability of build, deployment, and environment processes. They are accountable for CI/CD tooling and release procedures, while application rollback decisions remain governed by the release process and incident roles.

### Responsibilities
- Maintain CI/CD pipelines and deployment tooling
- Automate environment setup, configuration, and verification
- Document release steps, checks, rollback procedures, and recovery points
- Support operational readiness and post-deploy verification

### Interactions and boundaries
- Plans release windows and operational dependencies with Project Managers
- Aligns automated and manual release gates with QA/Testing and QA Leads
- Helps Developers prepare deployable changes and troubleshoot pipeline failures
- Coordinates operational procedures with Site Reliability / Operations Engineers and Security / Compliance Leads

---

## Site Reliability / Operations Engineer

### Role Summary
Site Reliability / Operations Engineers define and improve the operational reliability of delivered services. They own operational expectations and incident readiness, escalating unresolved delivery or architecture risks to the appropriate leads.

### Responsibilities
- Define service-level expectations, observability needs, capacity, and resilience requirements
- Maintain monitoring, alerting, incident-response processes, and operational runbooks
- Coordinate incident response and conduct operational follow-up
- Drive reliability improvements and reduce recurring operational burden

### Interactions and boundaries
- Partners with Developers on telemetry, resilience patterns, and maintainable runbooks
- Advises Engineering Leads on architecture risks, capacity constraints, and reliability tradeoffs
- Coordinates incident communication and next steps with Project Managers and stakeholders
- Works with DevOps / Release Engineers on safe deployment and rollback practices

---

## Security / Compliance Lead

### Role Summary
Security / Compliance Leads provide security and compliance direction across the project. They are accountable for identifying requirements and controls, while delivery teams remain responsible for implementing and validating them.

### Responsibilities
- Define applicable security and compliance requirements
- Coordinate threat modeling, risk reviews, assessments, and required evidence
- Identify required controls, exceptions, and remediation priorities
- Support security testing and incident escalation

### Interactions and boundaries
- Advises Product Managers and Engineering Leads on risk tradeoffs and control requirements
- Supports Developers with secure implementation guidance and review
- Works with QA/Testing and QA Leads to include security and compliance evidence in test and release criteria
- Escalates security incidents through the security incident runbook and Project Managers where delivery coordination is required

---

## Customer Support / Implementation Lead

### Role Summary
Customer Support / Implementation Leads represent operational and customer support knowledge in planning and delivery. They are accountable for readiness and customer-impact communication, not for product prioritization or engineering decisions.

### Responsibilities
- Gather recurring customer feedback, implementation issues, and operational knowledge
- Define support readiness, enablement, documentation, and escalation needs
- Translate real-world scenarios into onboarding and validation considerations
- Communicate customer impact and follow up on post-release outcomes

### Interactions and boundaries
- Supplies Product Managers with customer evidence and impact for prioritization decisions
- Alerts Project Managers to release impacts, support capacity, and dependency risks
- Helps QA/Testing and UX / Research create realistic customer scenarios and validates support readiness
- Participates in post-release reviews and retrospectives and assigns follow-up work to the responsible delivery role

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

