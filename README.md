# Ex.No.10
Content Creation (Reports, Articles, Case Studies, etc.) Using Prompt Patterns



# 🌧️ AQUASENTINEL – AI-POWERED URBAN FLOOD PREVENTION ASSISTANT
**Date** 10-12-2026
**Developed By:** SAMYUKTHA.S  
**Register Number:** 212225040363  
**Department:** B.E. Computer Science and Engineering  
**Year:** II Year  

---

## 1. AIM

To design and develop an AI-powered urban flood prevention assistant using Prompt Engineering techniques. The system analyzes rainfall details, water levels, drainage conditions, and field observations to identify possible flooding risks and generate suitable preventive recommendations.

## 2. ENGINEERING DOMAIN

**Environmental Engineering + Civil Engineering**

## 3. INTRODUCTION

Urban flooding is a common problem in many cities due to heavy rainfall, blocked drainage systems, poor water management, and inadequate monitoring. These situations can cause road blockage, property damage, transportation problems, and safety risks.

AquaSentinel is a proposed AI-assisted system that uses Prompt Engineering to analyze environmental observations and generate useful recommendations. Users can enter information about rainfall, water depth, drainage conditions, and affected locations. The AI processes the information and produces a structured risk report with possible preventive actions.

The main purpose of this project is to demonstrate how well-designed prompts can help AI understand real-world engineering problems and provide organized decision-support information.

## 4. PROBLEM STATEMENT

During heavy rainfall, some urban areas experience water accumulation because of blocked drains, insufficient drainage capacity, and delayed maintenance. Identifying risky locations and communicating the situation quickly can be difficult.

Traditional reporting may involve manual observation and delayed communication between residents and maintenance teams.

Therefore, an AI-assisted solution is proposed to analyze reported conditions, categorize possible risk levels, prioritize inspection, and suggest preventive measures.

## 5. PROJECT OBJECTIVES

- Analyze rainfall and water-level information.
- Identify possible drainage-related risks from user observations.
- Classify reported situations into risk categories.
- Generate preventive maintenance recommendations.
- Prepare structured reports for inspection teams.
- Improve communication through clear and understandable AI-generated alerts.
- Apply different Prompt Engineering techniques to improve AI output quality.

## 6. PROPOSED SYSTEM

AquaSentinel accepts environmental information from users and processes it using carefully designed prompts.

### System Workflow

1. Collect rainfall, water-depth, and drainage information.
2. Organize the collected information into a structured format.
3. Send the information to an AI model using a suitable prompt.
4. Analyze the reported conditions.
5. Generate a possible risk category and recommendations.
6. Display the final report for human review.

### System Architecture

**Input Data → Prompt Processing → AI Analysis → Risk Classification → Recommendations → Human Verification**

<img width="1600" height="872" alt="image" src="https://github.com/user-attachments/assets/571ced33-428d-40de-8cdf-3896ed449eb0" />


*Figure 1: AquaSentinel system architecture.*

## 7. KEY FEATURES

| Feature | Description |
|---|---|
| Rainfall Analysis | Analyzes user-provided rainfall information. |
| Water-Level Monitoring | Interprets reported water-depth measurements. |
| Drainage Assessment | Identifies possible problems from reported drain conditions. |
| Risk Classification | Categorizes reported conditions into risk levels. |
| Maintenance Suggestions | Recommends inspection and preventive actions. |
| Alert Generation | Creates clear messages for relevant authorities or maintenance teams. |
| Report Generation | Produces structured environmental observation reports. |

## 8. PROMPT ENGINEERING TECHNIQUES USED

Prompt Engineering is the process of designing and improving instructions given to an AI model to obtain relevant, accurate, and structured responses.

The following techniques are used in AquaSentinel.

### 8.1 Role-Based Prompting

**Definition:** Assigning a specific role to the AI so that it responds from a particular professional perspective.

**Prompt:**
```text
Act as an environmental engineering assistant.
Analyze the given urban drainage conditions.
Identify possible risks and suggest practical
preventive measures using simple language.
Do not make unsupported predictions.
```

### 8.2 Context-Based Prompting

**Definition:** Providing background information so the AI understands the situation before generating a response.

**Prompt:**
```text
A residential area is experiencing heavy rainfall.
Some roads are located in low-lying regions.
The drainage system may contain blocked sections.

Analyze this situation and explain the possible
environmental and transportation problems.
```

### 8.3 Query Decomposition

**Definition:** Dividing a complex problem into smaller questions so the AI can analyze each part separately.

**Prompt:**
```text
Analyze the reported urban flooding situation
by answering these questions:

1. What are the possible causes?
2. What drainage problems are reported?
3. Which locations require inspection first?
4. What preventive actions can be suggested?
5. What additional information is required?
```

### 8.4 Decision-Based Prompting

**Definition:** Asking the AI to compare the given conditions and categorize the situation using clearly provided criteria.

**Prompt:**
```text
Analyze the following environmental observations.

Rainfall: 65 mm in 3 hours
Water depth: 25 cm
Drain blockage: 60%
Location: Low-lying residential road

Classify the reported situation as Low, Moderate,
or High Attention.

Explain the reason for your classification.
Suggest immediate inspection and preventive actions.

Do not treat this classification as an official
flood warning or a verified prediction.
```

### 8.5 Constraint-Based Prompting

**Definition:** Providing specific rules and limitations that the AI must follow while generating an answer.

**Prompt:**
```text
Analyze the reported drainage conditions.

Follow these rules:
- Use simple and understandable English.
- Do not invent missing measurements.
- Do not make unsupported flood predictions.
- Clearly mention uncertain information.
- Suggest only practical preventive measures.
- Recommend human verification before action.
```

### 8.6 Structured Output Prompting

**Definition:** Instructing the AI to present its response in a fixed format such as a table or report.

**Prompt:**
```text
Generate an urban drainage assessment report
using the following headings:

1. Location
2. Reported Conditions
3. Possible Risk Level
4. Main Observations
5. Recommended Actions
6. Additional Information Required

Present the result in a clear table.
```

### 8.7 Fact-Checking Prompt

**Definition:** Asking the AI to review its response, identify unsupported statements, and distinguish facts from assumptions.

**Prompt:**
```text
Review the previously generated flood-risk report.

Identify:
1. Statements directly supported by the input.
2. Statements that are assumptions.
3. Missing information.
4. Recommendations that require expert verification.

Correct any unsupported conclusions.
```

## 9. SAMPLE INPUT AND AI ANALYSIS

The following is a hypothetical test scenario created to demonstrate the project.

### Sample Input

| Parameter | Input Value |
|---|---|
| Location | Low-lying residential road |
| Rainfall | 65 mm in 3 hours |
| Water Depth | 25 cm |
| Drain Blockage | 60% |
| Observation | Water accumulating near roadside drains |

### Expected AI Output

**AquaSentinel – Environmental Assessment Report**

| Category | AI-Generated Analysis |
|---|---|
| Location | Low-lying residential road |
| Observation | Water accumulation near roadside drains |
| Possible Risk | High Attention |
| Main Concern | Reported drain blockage and water accumulation |
| Recommended Action | Arrange drainage inspection and remove blockage if confirmed |
| Safety Suggestion | Keep people away from deep or fast-moving water |
| Further Information | Updated water level and drainage inspection report |

**Note:** The risk category is illustrative and is not based on an officially approved flood-warning threshold. Actual risk assessment requires local engineering standards, verified measurements, and expert validation.

## 10. PROMPT ITERATION AND COMPARISON

Prompt iteration means improving an initial prompt step by step to obtain clearer, more relevant, and more useful AI responses.

| Prompt Type | Prompt Approach | Expected Output Quality |
|---|---|---|
| Basic Prompt | Ask AI to analyze flooding | General explanation |
| Role-Based Prompt | Assign the role of an environmental engineering assistant | More domain-focused response |
| Context-Based Prompt | Include rainfall and drainage details | More relevant analysis |
| Query Decomposition | Divide the problem into smaller questions | Organized analysis |
| Constraint-Based Prompt | Add rules and limitations | More controlled output |
| Structured Output | Request a table or report | Clear and readable output |
| Fact-Checking Prompt | Review assumptions and unsupported claims | Improved reliability |

### Observation

- Basic prompts may produce general answers.
- Context-based prompts provide more relevant information.
- Query decomposition improves the organization of complex analysis.
- Constraint-based prompts reduce unsupported conclusions.
- Structured output prompts make reports easier to understand.
- Fact-checking prompts help identify uncertainty and missing information.

## 11. AI TOOL COMPARISON

The same project prompt can be tested using different AI platforms to observe their responses.

| AI Tool | Purpose in This Project | Observation to Record |
|---|---|---|
| ChatGPT | Environmental analysis and report generation | __________ |
| Google Gemini | Interpreting environmental observations | __________ |
| Claude | Structured reports and detailed explanations | __________ |
| DeepSeek AI | Logical analysis and recommendations | __________ |

**Comparison Parameters:**

- Accuracy of analysis
- Relevance of recommendations
- Clarity of explanation
- Structured output quality
- Ability to identify missing information
- Handling of uncertain data

*Note: Actual observations should be filled in after testing the same prompt on each AI platform.*

## 12. AI OUTPUT EVALUATION

The generated responses are evaluated using the following parameters.

| Evaluation Parameter | Description | Rating |
|---|---|---|
| Accuracy | Whether the response correctly interprets the input | ______ |
| Relevance | Whether recommendations match the situation | ______ |
| Clarity | Whether the explanation is understandable | ______ |
| Completeness | Whether all important details are included | ______ |
| Consistency | Whether repeated prompts give consistent results | ______ |
| Safety | Whether the response avoids unsupported warnings | ______ |

## 13. ETHICAL CONSIDERATIONS

1. **Data Privacy:** Personal details and sensitive location information should not be unnecessarily collected or shared.
2. **Accuracy:** AI-generated reports must be checked against verified environmental observations.
3. **Human Supervision:** Final decisions must be made by qualified engineers or authorized officials.
4. **Avoiding False Alerts:** The system must not generate unverified emergency warnings.
5. **Transparency:** Users should know that AI-generated recommendations may contain errors.
6. **Responsible Usage:** The system should support environmental monitoring, not replace official flood-warning systems.

## 14. LIMITATIONS

- The prototype depends on the accuracy of user-provided information.
- It does not automatically measure rainfall or water levels.
- Real-time sensor and weather API integration is not included in the basic demonstration.
- AI-generated recommendations may contain incorrect or incomplete information.
- Local engineering standards are required for real-world risk classification.

## 15. FUTURE ENHANCEMENTS

- Integration with IoT-based water-level sensors.
- Connection with real-time weather information services.
- Interactive city map showing reported water accumulation locations.
- Automated drainage maintenance reports.
- Multilingual alerts for local communities.
- Dashboard for authorized municipal maintenance teams.
- Historical data analysis to identify frequently affected areas.

<img width="1100" height="590" alt="image" src="https://github.com/user-attachments/assets/3ddc44e0-ec31-48db-a35d-3a65a700f24a" />


*Figure 2: Proposed AquaSentinel monitoring dashboard.*

## 16. EXPERIMENT PROCEDURE

1. Select the engineering problem related to urban flooding.
2. Identify the required environmental input parameters.
3. Design an initial prompt for the selected problem.
4. Apply role-based and context-based prompting techniques.
5. Improve the prompt using query decomposition and constraints.
6. Generate structured AI responses.
7. Test the prompts using different AI platforms.
8. Compare the generated responses.
9. Evaluate the outputs using accuracy, clarity, relevance, and safety.
10. Prepare the final project report and demonstration.

## 17. PROJECT DEMONSTRATION

The demonstration consists of the following stages:

| Stage | Demonstration |
|---|---|
| Stage 1 | Enter sample rainfall and drainage information. |
| Stage 2 | Submit the information using the designed prompt. |
| Stage 3 | Generate the environmental assessment report. |
| Stage 4 | Display the possible risk category and recommendations. |
| Stage 5 | Apply an improved prompt and compare the output. |
| Stage 6 | Verify the generated report and identify limitations. |

<img width="939" height="520" alt="image" src="https://github.com/user-attachments/assets/1d93a162-0f36-46da-9555-00338365a5f6" />


*Figure 3: Sample AI-generated environmental assessment.*

## 18. EXPECTED DELIVERABLES

- Complete project report.
- Repository of designed prompts.
- Prompt iteration and comparison table.
- AI output evaluation report.
- Project presentation.
- Working demonstration using sample environmental data.

## 19. RESULT

Thus, the AquaSentinel project demonstrates the application of Prompt Engineering in an environmental and civil engineering problem. Different prompting techniques are used to analyze reported rainfall and drainage conditions, generate structured assessment reports, and suggest preventive actions. The experiment also highlights the importance of AI output evaluation, ethical considerations, and human verification in real-world engineering applications.

---

**PROJECT NAME: AQUASENTINEL – AI-POWERED URBAN FLOOD PREVENTION ASSISTANT**

*Using Prompt Engineering to support smarter environmental monitoring and safer urban communities.*
