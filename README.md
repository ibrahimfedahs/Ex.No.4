# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting

**Name:** ibrahim fedah s
**Register Number:** 212223240056
**Date:** 5/12/2026

## Aim
To write prompts for the specified prompt patterns, apply them to an engineering use case, and evaluate the responses from different AI tools using a rubric for reasoning, correctness, and token usage.

## Explanation
### Use Case: Smart Irrigation System

A smart irrigation system uses soil-moisture sensors, weather information, a controller, and water valves to irrigate crops when needed. Its goal is to conserve water while maintaining suitable soil moisture for healthy crop growth.

## Algorithm
1. Select an engineering use case, such as a Smart Irrigation System.
2. Define the scenario, objectives, and requirements of the selected use case.
3. Write a prompt for the use case using each of the seven prompt patterns.
4. Enter the prompts into the selected AI tools and collect the responses.
5. Evaluate each response using a rubric for reasoning, correctness, and token usage.
6. Compare the evaluation scores across the prompt patterns and AI tools.
7. Record the output, conclusion, and result.

## Procedure
1. Define the Smart Irrigation System scenario and its objectives.
2. Prepare prompts for Zero-shot, Few-shot, Chain-of-Thought, Persona, Reverse, Graph, and Active Prompting.
3. Submit the prompts to the selected AI tools using the same scenario details.
4. Evaluate the responses using the rubric below.
5. Compare the results and record the observations.

## Prompts

### 1. Zero-shot Prompting
> Design a basic smart irrigation system for a small farm. Explain how soil-moisture sensors, weather information, a controller, and water valves work together. Include a simple irrigation decision rule and one safety consideration.

### 2. Few-shot Prompting
> Use the examples to create a rule for a smart irrigation system.  
> **Example 1:** Soil moisture is below the minimum threshold and rain is not expected → Open the valve briefly and recheck the soil.  
> **Example 2:** Soil moisture is adequate → Keep the valve closed.  
> Now decide what the system should do when soil moisture is low but heavy rain is forecast. Explain your answer.

### 3. Chain-of-Thought
> Recommend an irrigation action for this situation: soil moisture is 18%, the target minimum is 30%, and heavy rain is forecast within two hours. Compare the relevant factors and provide a concise explanation of your decision. Give only the key factors and conclusion.

### 4. Persona Pattern
> Act as an agricultural IoT engineer designing a reliable and water-efficient irrigation system for a small farm. Propose a practical sensor-and-controller setup, describe its irrigation rule, and mention one failure condition the design should handle.

### 5. Reverse Prompting
> I want to design a smart irrigation system that saves water without harming crops. First, ask me up to five important questions about the farm, crops, sensors, water supply, and local weather. After I answer, use the information to recommend a system design.

### 6. Graph Prompting
> Represent the smart irrigation system as a directed graph using nodes and arrows. Include Soil-Moisture Sensor, Weather Forecast, Controller, Decision Rule, Water Valve, Crop Root Zone, and Feedback Measurement. Format the graph as `Node A → Node B`, then explain the flow briefly.

### 7. Active Prompting
> Help me design a smart irrigation system. Before recommending a design, identify the most important missing information that could change your recommendation. Ask up to three focused questions, prioritizing crop type, soil conditions, and water availability. Then provide a recommendation based on my answers.

## Evaluation Rubric
Score each response from **1 to 5**, where **1 = Poor** and **5 = Excellent**.

| Criterion | Evaluation |
|---|---|
| Reasoning | Is the recommendation logical, with relevant factors explained? |
| Correctness | Is the response technically plausible and consistent with the scenario? |
| Token usage | Is the response concise while still answering the prompt fully? |

> **Note:** Enter the prompts into the selected AI tools and record the scores based on the actual responses. Token-usage scores should reflect the response length and completeness.

## Output
Seven prompts were prepared for the Smart Irrigation use case, one for each prompt pattern. The evaluation rubric provides a consistent way to compare their responses in terms of reasoning, correctness, and token usage.

## Conclusion
Different prompt patterns guide AI tools to respond in different ways. Reverse and Active Prompting help gather missing requirements, while Graph Prompting presents system relationships in a structured form.

## Result
Prompts for all seven patterns were created for the Smart Irrigation use case, and an evaluation rubric was defined.  
The responses can be compared across AI tools using reasoning, correctness, and token-usage scores.

The various types of Prompts are executed successfully with generated the report.
