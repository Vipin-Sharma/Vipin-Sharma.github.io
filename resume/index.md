---
layout: simple_page
title: Vipin Sharma Résumé
description: "Professional experience, technical skills, and open source work of Vipin Sharma, Principal Java Architect."
permalink: /resume/
---

# Vipin Sharma

**Principal Java Architect &#124; Java, Spring Boot, and Backend Systems**<br>
Jaipur, India &#124; [Email](mailto:vipin@jfeatures.com) &#124; [LinkedIn](https://linkedin.com/in/vipinsharma85) &#124; [GitHub](https://github.com/Vipin-Sharma) &#124; [Java Blog](https://jfeatures.com/blog/)

<p><a href="{{ '/resume/Vipin_Sharma_Resume.pdf' | relative_url }}" download>Download PDF</a></p>

## Profile

Principal Java Architect with 18+ years of experience. I design and build Java and Spring Boot systems, from database design and REST APIs to cloud integrations. At MSCI, I led the backend design of a configurable revenue engine and implemented the backend for MSCI ONE Client Case Management. I contribute to OpenJDK and created MSG, an open-source Spring Boot tool that generates REST APIs from SQL.

## Work Experience

### MSCI — Principal Java Architect (Executive Director)

December 2018 – Present &#124; Mumbai, India

#### Variable Revenue Calculation Engine

- Owned the backend architecture for a SOX-compliant Java engine that replaced Excel-based fee calculations and calculates 45% of MSCI’s revenue. Designed the database, REST APIs, and calculation logic for 10+ fee models in the asset-based fee business.
- Designed formula evaluation so business users could write arithmetic formulas and extend fee models to meet new customer requirements and contract terms without developer support.

#### MSCI ONE Client Case Management

- Designed and implemented the Spring Boot backend for client case management, serving thousands of clients through MSCI ONE.
- Kept case submission available during Salesforce outages by saving cases in the application database before sending them to Salesforce. Used Azure queues and Functions to create cases asynchronously and track them from acceptance through processing.

#### Salesforce Account Summarization

- Owned the backend APIs that pass account context from Salesforce to Azure OpenAI and return generated account summaries.

#### Unified Approval Dashboard

- The revenue engine required 10+ approval workflows for tasks such as file uploads and fee model configuration changes. Onboarding each new workflow required development by our team.
- Built a unified approval dashboard with ServiceNow as the backend. Documented the APIs so other teams could onboard their applications and create workflows without custom development from our team.

#### Developer Tooling and Technical Leadership

- Built Model Context Protocol (MCP) servers for internal use, including a JDBC integration.
- Introduced the team to coding agents and helped engineers use them to develop test automation projects with Serenity and Robot Framework.
- Set build standards across engineering teams, shared clean code practices, and mentored engineers on system design, Java, and JVM performance.

### Morgan Stanley — Senior Software Engineer

October 2014 – November 2018 &#124; Mumbai, India

- Developed JVM services and libraries for real-time index performance calculations.
- Built end-of-day batch processing using Java multithreading, DB2, and Memcached.
- Introduced Python and pandas to improve data processing performance.

### Verizon — Software Engineer

July 2012 – October 2014 &#124; Hyderabad, India

- Developed the backend for VoIP product configuration used in pre-sales and provisioning.
- Tuned the JVM and garbage collector for throughput and latency, and resolved memory and thread issues.

### TCS — Software Engineer

July 2008 – July 2012 &#124; Gurugram, India

- Built Java integrations between the B@NCS banking product and external systems.
- Automated database and application operations using shell scripts.

## Open Source, Tools, and Speaking

- **OpenJDK:** Contributor listed in the [OpenJDK Census](https://openjdk.org/census#vsharma).
- **[MSG](https://github.com/Vipin-Sharma/MSG):** Built a Spring Boot tool that generates REST APIs from SQL for create, read, update, and delete operations.
- **Speaking and writing:** Spoke at FOSDEM and Stage of Java. Wrote [Diagnosing a JVM Crash](https://www.javaadvent.com/2021/12/diagnosing_a_jvm_crash.html), a walkthrough of core dump analysis with OpenJDK tools. Write about Java at [jfeatures.com](https://jfeatures.com/blog/).

## Technical Skills

- **Java and backend:** Java 25, Spring Boot, Spring Batch, REST API design, asynchronous processing, system integration
- **Data and cloud:** SQL Server, DB2, Memcached, Azure App Service, Azure Functions, Azure queues, Google Cloud Run, Cloud SQL
- **JVM and testing:** JVM performance, concurrency, JMH, JCStress, JUnit 5, Mockito, Serenity, Robot Framework
- **AI and developer tools:** Azure OpenAI API integration, Model Context Protocol (MCP) server development, Claude Code, OpenAI Codex, Cursor; familiarity with retrieval-augmented generation (RAG)
- **Other languages and tools:** Python, pandas, React, Linux, shell scripting

## Education

**Bachelor of Engineering**, Birla Institute of Technology<br>
July 2004 – June 2008
