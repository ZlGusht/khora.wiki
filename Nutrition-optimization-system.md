## 1. Overview

- **System name:** Nutrition optimization
- **Purpose:** Helps user keep an interesting and nutritious diet that fuels their activity.
- **Scope:** Meal tracking and planning, activity tracking, recipe index, shopping list
- **Stakeholders:** Users are people who care about their nutrition and finances and want to own their own data 
- **Success criteria:** Users run their meal planning and grocery shopping actively through the system.

## 2. Context and boundaries

| Element | Description | Source / destination |
| --- | --- | --- |
| Inputs | Personal activity data, personal preferences, recipe stores  | activity and food models |
| Outputs | Grocery and nutrition plans | Plans |
| External interfaces | Store promotion and stock data, p | API/scrape |

The system boundary is: System only encompasses the present, looking at up-to date information and generating plans.

## 3. Requirements

| ID | Type | Requirement | Priority | Verification |
| --- | --- | --- | --- | --- |
| R1 | Functional | The system shall present users with custom optimized plans for shopping and nutrition. | Must | Plans are presented based on user specifications that include where to buy what and do what with it, based on general or specific nutritional needs |
| R2 | Functional | The system shall allow high level of personalization. | Should | Users should be able to specify any requirements and enforce these on the plans |

Each requirement is atomic, testable, and traceable to a stakeholder need.

## 4. Architecture

- **Components:** Store tracker, activity tracker, meal accessor, meal processor
- **Interactions:** Activity tracker tells meal processor what is the demand, it processor uses accessor to draft potential plans and upon confirmation creates the optimized grocery plan with the store tracker
- **Data:** \[key entities, where they live, who owns them\]
- **Behavior:** \[main states, modes, or flows, including failure handling\]

## 5. Constraints, assumptions and risks

- **Constraints:** \[budget, time, technology, regulation, physical limits\]
- **Assumptions:** \[what is taken as true but not guaranteed\]
- **Risks:** \[what could fail, its impact, and the mitigation\]

## 6. Verification

&#91;How the system is shown to meet each requirement: tests, reviews, simulations, acceptance criteria.\]

## 7. Open questions

- [ ] &#91;Unresolved decision, with owner and date\]
