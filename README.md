# 🧬 OpenAI Agent SDK – Agent Cloning Guide

This guide explains **Agent Cloning** using the latest OpenAI Agents SDK. It covers **basic cloning, cloning with different settings, tools, shared references, and practical agent families**.

---

## 🔹 What is Agent Cloning?

**Agent Cloning** allows you to create multiple variants of a base agent with:

- Different instructions (personalities or roles)
- Different model settings (e.g., creativity/temperature)
- Different tool sets

Clones can **inherit properties** from the base agent or **override them** explicitly.

---

## 🎯 Key Concepts

### 1. Base Agent
The original agent from which all clones are created.  
- Has default instructions, model, temperature, and optionally tools.

### 2. Clone
A new agent created from a base agent.  
- **Inheritance:** takes model, temperature, tools (if not overridden)  
- **Override:** name, instructions, temperature, tools (if explicitly provided)  
- Clones can be independent or share references with the base agent.

---

## 🔹 Examples

### Example 1: Basic Cloning
- Create a clone with **different instructions**.
- Inherits the base agent's model and other settings.

### Example 2: Cloning with Different Settings
- Override **temperature** to control creativity.
- Table:

| Clone             | Temperature | Inheritance / Override                  |
|------------------|------------|----------------------------------------|
| Base Agent        | 0.7        | Base                                   |
| Creative Agent    | 0.9        | Override base temperature               |
| Precise Agent     | 0.1        | Override base temperature               |

### Example 3: Cloning with Different Tools
- Tools can be inherited or overridden.
- Table:

| Clone            | Tools                        | Notes                                      |
|-----------------|-------------------------------|--------------------------------------------|
| Base Agent       | `[calculate_area]`            | Original tools                             |
| Weather Agent    | `[calculate_area, get_weather]` | Override base tools                         |
| Math Agent       | `[calculate_area]`            | Explicitly provided (override)             |

---

### Example 4: Multiple Clones from One Base
- Multiple specialized clones from a single base agent.
- Table:

| Clone Name       | Instructions                       | Temperature | Notes                            |
|-----------------|-----------------------------------|------------|---------------------------------|
| CreativeWriter   | Use vivid language                 | 0.9        | Override instructions & temp     |
| PreciseAssistant | Be accurate and concise            | 0.1        | Override instructions & temp     |
| FriendlyAssistant| Be warm and encouraging            | 0.7        | Inherit base temperature         |
| ProfessionalAssistant | Be formal and business-like  | 0.7        | Inherit base temperature         |

### Example 5: Shared vs Independent References
- **Shared Clone:** inherits same tools list reference → changes in base affect clone.  
- **Independent Clone:** has its own tools list → changes in base do not affect clone.  

| Clone Type         | Tools List Behavior                   |
|-------------------|--------------------------------------|
| Shared Clone       | Shared reference (same memory)       |
| Independent Clone  | New list (independent memory)        |

### Example 6: Practical Agent Family
- Create agents with different writing styles from a single base.

| Agent Name | Instructions                       | Temperature | Notes                         |
|-----------|------------------------------------|------------|-------------------------------|
| Poet      | Respond in verse                    | 0.9        | Creative, poetic responses    |
| Scientist | Be precise and factual              | 0.1        | Short, factual responses      |
| Chef      | Talk about food and cooking         | 0.7        | Inherits base temperature     |

---

## 🔹 Important Definitions

- **Inheritance:** Clone takes values from base agent if not explicitly overridden.  
- **Override:** Clone uses new values explicitly provided during cloning.  
- **Shared Reference:** Clones share the same object (e.g., tools list) → changes affect both.  
- **Independent Clone:** Clone has a separate object → changes do not affect base.

---

## 🔹 Summary
1. Agent cloning allows **easy creation of multiple personalities**.  
2. **Properties can be inherited or overridden**.  
3. Tools lists can be **shared or independent** depending on whether you provide them.  
4. Useful for building **agent families**, multi-role assistants, and testing different behaviors with the same base model.

💡 **Tip:** Decide whether you want **shared tools** or **independent tools** before cloning agents.
