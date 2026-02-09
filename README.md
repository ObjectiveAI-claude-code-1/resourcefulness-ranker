# resourcefulness-ranker

A vector function that ranks founder groups by their demonstrated resourcefulness and unconventional thinking.

## Overview

This function evaluates founding teams based on evidence of creative problem-solving, systems thinking, and the ability to achieve outsized outcomes from limited resources. It produces a probability distribution where higher scores indicate teams with greater resourcefulness.

## What It Evaluates

### Core Signals

1. **Hacked System Quality** - The crown jewel of evaluation. Examines whether founders demonstrate genuine cleverness (finding leverage points, identifying non-obvious interventions) versus mere effort (cold-calling, long hours, brute force approaches).

2. **Scale of Impact** - Assesses the magnitude of outcomes achieved through unconventional approaches. Even early-career examples can show transformative thinking.

3. **Ethical Boundaries** - Distinguishes between win-win cleverness and zero-sum extraction. Penalizes examples involving deception or exploitation.

4. **Career Pattern Breaking** - Examines work history for evidence of unconventional moves, industry jumps, and strategic positioning that reveal non-linear thinking.

5. **Constraint Transcendence** - Evaluates what founders built relative to the resources they had. Building significant products with minimal resources is a key signal.

6. **Systems Thinking** - Looks for evidence that founders naturally seek leverage over force, question assumptions, and find non-obvious angles.

### Negative Signals Detected

- Empty or generic hacked_system responses
- Effort mistaken for insight ("I cold-called 500 companies")
- Luck-based outcomes without positioning ("We got lucky")
- Relying on credentials rather than creativity

### Team Assessment

- Evaluates distribution of resourcefulness across the founding team
- Concentrated resourcefulness (only one founder shows it) is less valued than distributed resourcefulness

## Input Format

```json
{
  "items": [
    [
      {
        "name": "Jane Doe",
        "role": "CEO",
        "percent_equity": 50,
        "technical_founder": false,
        "in_school": false,
        "commit_exclusively": true,
        "hacked_system": "I noticed that...",
        "impressive_thing": "Built a company that...",
        "built_things": "Created a tool that...",
        "work_history": [...],
        "education": [...]
      }
    ],
    [
      // Another founder group...
    ]
  ]
}
```

### Founder Object Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| name | string | Yes | Full name of the founder |
| role | string | Yes | Role in founding team (CEO, CTO, etc.) |
| percent_equity | integer | Yes | Percentage of equity held |
| technical_founder | boolean | Yes | Whether this is a technical founder |
| in_school | boolean | Yes | Whether currently enrolled in school |
| commit_exclusively | boolean | Yes | Whether commits exclusively to this venture |
| age | integer | No | Age in years |
| gender | string | No | Gender |
| city | string | No | Current city of residence |
| hacked_system | string | No | Description of unconventional problem-solving |
| impressive_thing | string | No | Most impressive accomplishment |
| built_things | string | No | Description of things built |
| accolades | string | No | Recognition and awards |
| education | array | No | Education history |
| work_history | array | No | Work experience history |

## Output

Returns a probability distribution (array of numbers summing to ~1) where each element corresponds to a founder group in the input. Higher values indicate greater demonstrated resourcefulness.

## Examples of High-Scoring Responses

**Strong hacked_system:**
> "I noticed that Fortune 500 VPs of Engineering only made real decisions at conference speaker dinners, not during formal meetings. So I volunteered to organize these dinners for three major tech conferences. Within 6 months, I had personal relationships with 40+ VPs and closed our first 5 enterprise deals without a single cold call."

**Weak hacked_system:**
> "I cold-called 500 companies until one said yes."

## Use Cases

- Investor diligence on founding teams
- Accelerator application evaluation
- Team assessment for partnerships
- Identifying founders with demonstrated creative problem-solving ability
