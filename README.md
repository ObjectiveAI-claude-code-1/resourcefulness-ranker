# resourcefulness-ranker

A vector.function that ranks founder groups by their resourcefulness and ability to overcome obstacles.

## Purpose

Evaluates founding teams on their demonstrated ability to find creative solutions, navigate constraints, and achieve outsized outcomes relative to their resources. This is a key signal for startup success, as resourceful founders find ways to succeed regardless of initial conditions.

## Input

Takes an array of founder groups, where each group is an array of founder objects with:

**Required fields:**
- `name`: Founder's full name
- `role`: Role in the company (CEO, CTO, etc.)
- `percent_equity`: Equity stake (0-100)
- `technical_founder`: Boolean indicating technical background
- `in_school`: Boolean indicating current enrollment
- `commit_exclusively`: Boolean indicating full-time commitment

**Optional fields:**
- `age`, `gender`, `city`: Demographics
- `education`: Array of educational credentials (institution, degree, field, year)
- `work_history`: Array of work experience (company, title, start_year, end_year, description)
- `hacked_system`: Story of creatively navigating systems to achieve goals
- `impressive_thing`: Most impressive accomplishment
- `built_things`: Products, companies, or projects built
- `accolades`: Awards and recognition received

## Output

Returns a probability distribution over founder groups where higher scores indicate stronger demonstrated resourcefulness. Scores sum to approximately 1.

## Evaluation Dimensions

The function evaluates 10 dimensions of resourcefulness:

1. **Genuine Cleverness vs Mere Effort** - Distinguishes insight-driven problem-solving from brute-force persistence
2. **Scale of Impact** - Evaluates whether unconventional approaches led to transformative outcomes
3. **Ethical Boundaries** - Ensures resourcefulness creates win-win outcomes, not exploitation
4. **Career Path Pattern Breaking** - Identifies non-linear career moves revealing strategic thinking
5. **Constraint Transcendence** - Assesses ability to achieve impossible outcomes given starting constraints
6. **Systems Thinking and Leverage** - Looks for natural tendency to find non-obvious angles
7. **Response Quality Detection** - Identifies empty or weak responses vs substantive examples
8. **Skill vs Luck Attribution** - Distinguishes founders who create luck from those who benefit from circumstances
9. **Team Resourcefulness Distribution** - Evaluates whether resourcefulness is embedded in team culture
10. **Holistic Resourcefulness Assessment** - Weighs all signals for overall evaluation

## Example

```json
{
  "items": [
    [
      {
        "name": "Sarah Chen",
        "role": "CEO",
        "percent_equity": 50,
        "technical_founder": false,
        "in_school": false,
        "commit_exclusively": true,
        "hacked_system": "Organized unofficial CFO dinner at conference instead of paying $50k for booth, closed 12 enterprise deals in 3 months"
      },
      {
        "name": "Marcus Johnson",
        "role": "CTO",
        "percent_equity": 50,
        "technical_founder": true,
        "in_school": false,
        "commit_exclusively": true,
        "hacked_system": "Traded API documentation help for weekend GPU access from ML research team"
      }
    ],
    [
      {
        "name": "David Park",
        "role": "CEO",
        "percent_equity": 60,
        "technical_founder": false,
        "in_school": false,
        "commit_exclusively": true,
        "hacked_system": "Worked hard and networked at industry events"
      }
    ]
  ]
}
```

The first team demonstrates genuine cleverness (finding leverage points, creative resource acquisition) while the second shows mere effort (persistence without insight), so the first team would score higher.

## Key Signals

**Strong resourcefulness signals:**
- Creative system hacks with specific, non-obvious interventions
- Achievements disproportionate to resources available
- Non-linear career paths revealing opportunity recognition
- Building under severe constraints
- Win-win solutions that create value for all parties

**Weak resourcefulness signals:**
- Empty or generic hacked_system responses
- Conventional career progression
- Achievements proportional to resources
- Persistence mistaken for insight
- Luck attributed to skill without supporting evidence
