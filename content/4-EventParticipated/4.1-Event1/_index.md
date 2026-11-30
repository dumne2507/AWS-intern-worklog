---
title: "Event 1"
date: 2026-11-29
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# AWS Cloud Mastery: Building Amazon Bedrock Agents from Prototype to Production

Attending this technical workshop under the **First Cloud Journey (FCAJ) AI** program, I sat alongside more than a hundred fellow students and interns in a lively, focused atmosphere. The agenda was tightly structured into four consecutive parts: starting with the gap between experimental AI and real-world operations (**The Gap**), moving through the four engineering pillars beyond the model (**The Four Pillars**), walking through a complete solution architecture on AWS (**The AWS Answer**), and concluding with the future of Agentic AI powered by **Amazon Bedrock AgentCore** (**The Road Ahead**).

The core message running throughout the entire session was clear and practical: designing an AI blueprint or building a productivity-boosting prototype is only the starting point — running AI reliably in Production is a major engineering challenge spanning infrastructure, security, and operations.

---

### Event Overview

* **Program:** Specialized Workshop under the First Cloud AI Journey (FCAJ) Program
* **Topic:** Building Amazon Bedrock Agents: From Prototype to Production
* **Date and Time:** Saturday Morning, November 14, 2026
* **Role:** Attendee
* **Location:** AWS Vietnam Office, Ho Chi Minh City, Vietnam
* **Speakers:** Nguyen Lam Anh, Tran Phuong Huyen, Phuc Khang, Huynh An Khuong, and Nguyen Quoc Bao (Members of the AWS First Cloud AI Journey - FCAJ Program)
* **Organizers:** AWS First Cloud AI Journey (FCAJ) & AWS Study Group

---

### Key Highlights

#### 1. The Gap: Academic AI vs. Enterprise AI
The speaker opened with a vivid analogy comparing **Academic AI** to **Enterprise AI**, much like the difference between cooking in a home kitchen and operating an entire restaurant chain:

* **Academic AI:** Focuses primarily on optimizing accuracy over clean, static datasets, tested by a few users where getting a valid result once is considered success.
* **Enterprise AI:** Must serve millions of users on continuously changing real-world data, operate 24/7 without interruption, and ultimately deliver measurable business value.

A compelling real-world case from **Mobileye** illustrated this gap: with over **230 million EyeQ chips** active and thousands of driving recording sessions daily, up to **66% of support tickets** were routine status inquiries — yet specialized engineers had to click roughly **15 times across multiple backend systems** just to answer them. Rigid rule-based scripts or traditional decision trees cannot handle the diversity of real-life requests, which is precisely why enterprises need **AI Agents**.

---

#### 2. The Four Pillars Beyond the Model
Building on that problem, the session emphasized that the Model is merely the "recipe," whereas running like a "restaurant chain" requires four essential engineering pillars around it, all grounded in the **AWS Shared Responsibility Model** (AWS manages the underlying infrastructure; developers focus on data and usage):

1. **Security:**
   * Protect data secrets with **AWS KMS** and enforce strict resource access control via **IAM**.
   * Deploy **Guardrails** to filter both inputs and outputs, preventing AI-specific risks such as prompt injection or users attempting to trick the model.
2. **Reliability:**
   * Implement health checks, attach **request IDs**, enable end-to-end **tracing**, and deploy redundantly across multiple **Availability Zones (Multi-AZ)** to prevent localized outages.
3. **Scalability:**
   * Combine **Load Balancers** to distribute incoming traffic evenly across instances, **Auto Scaling** to automatically scale resources up or down, and **AWS Lambda** for automatic elastic concurrency when needed.
4. **Cost Optimization:**
   * Instead of always invoking the largest, most expensive model, select smaller models tailored to each task.
   * Cache repeated queries and monitor budgets proactively using **AWS Cost Explorer** and **AWS Budgets**.

---

#### 3. The AWS Answer: Reference Production Architecture for AI Agents
To make the concepts concrete, the speaker walked through a complete AWS reference architecture for taking an AI Agent design into production:

* **Compute & Networking:** Developers package and push container images to **Amazon ECR**, then deploy the **Strands Agent** on **Amazon ECS Fargate** inside **Private Subnets** spanning **two Availability Zones** for high availability.
* **Traffic Flow:** Inbound user traffic enters via an **Internet Gateway** and **Application Load Balancer (ALB)**, while outbound calls — such as querying the **Tavily** search tool or sending observability telemetry to **LangFuse** — route through a **NAT Gateway** in the **Public Subnet**.
* **Managed AI, State, Monitoring & Protection:** **Amazon Bedrock** provides Foundation Models through managed APIs, **Amazon DynamoDB** persists agent state, **Amazon CloudWatch** monitors system health and logs, and **AWS WAF** alongside **AWS Secrets Manager** reinforce perimeter and credential security.

---

#### 4. The Road Ahead: Agentic AI with Amazon Bedrock AgentCore
The final — and most insightful — part of the workshop dove deep into Agentic AI with **Amazon Bedrock AgentCore**. When multiple teams inside an organization build AI concurrently, having every team reinvent agent infrastructure from scratch wastes significant effort; a shared platform is needed to eliminate repetitive setup.

**Amazon Bedrock AgentCore** acts as a managed capability layer sitting between agent applications (built with the **Strands Agents SDK**), Foundation Models, and underlying enterprise systems. It directly addresses three core enterprise challenges: security and reliability, controlled integration, and deep observability/evaluation.

Its ecosystem consists of **five core components**:

* **Runtime:** Provides a managed execution environment with automatic scaling and strict per-session isolation.
* **Gateway:** Standardizes how agents connect to external tools and APIs via the **Model Context Protocol (MCP)**.
* **Identity:** Cleanly separates **Inbound Auth** (authenticating users calling the agent via **Amazon Cognito**, **JWT**, or **IAM**) from **Outbound Auth** (authorizing the agent to call external resources on behalf of the user by exchanging a workload token for an outbound **OAuth2** token).
* **Memory:** Supports both short-term session memory and long-term memory (preferences, semantic facts), encrypted and isolated per namespace within a **VPC**.
* **Observability:** **OpenTelemetry-compatible** monitoring providing 360-degree visibility into every step of agent execution — which LLM was invoked, token consumption, latency, cost, step-by-step tool-call debugging, and sensitive data masking.

In addition, the speaker briefly covered four common **Multi-Agent orchestration patterns**: **Routing / Supervisor**, **Sequential**, **Parallel**, and **Evaluator-Optimizer**.

---

### Interactive Review Activity

Closing the workshop around 12:00 PM was a live **Quiz.com** minigame featuring **20 review questions** for over a hundred attendees. The quiz reinforced every key concept from the session: the AWS Shared Responsibility Model, IAM roles, Load Balancers, cost optimization via smaller models and caching, the purpose of Guardrails, the role of Amazon Bedrock, and distinguishing the five components of Bedrock AgentCore.

---

### Key Takeaways & Reflection

The biggest takeaway from attending this event is a fundamental shift in how I approach AI engineering projects. Previously, I tended to focus mostly on prompt engineering or picking the smartest model. Now I understand that for an AI blueprint to genuinely survive in Production and create business value, an engineer must design for **security, cost efficiency, and observability from day one**.

Understanding how to combine the **Strands Agents SDK** with managed AWS services such as **Amazon Bedrock** and **Bedrock AgentCore** also gives me a much more practical, structured blueprint for building complete production-grade AI Agent systems in the future.

---

### Event Photos

![Attending the FCJ AI Workshop on Amazon Bedrock & AgentCore](/images/4-EventParticipated/event1-fcj-bedrock-agentcore.jpg)
