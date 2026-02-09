Create a vector function that ranks founder groups by their resourcefulness and unconventional thinking.

Input schema:
- type: object with 'items' property
- items: array of founder groups (each group is an array of founder objects)
- minItems: 2
- Each founder object has: name (string), age (integer), gender (string), city (string), role (string), percent_equity (integer), technical_founder (boolean), in_school (boolean), commit_exclusively (boolean), education (array), work_history (array), hacked_system (string), impressive_thing (string), built_things (string), accolades (string)
- Required fields per founder: name, role, percent_equity, technical_founder, in_school, commit_exclusively

This is a vector function that outputs a probability distribution across founder groups.

Evaluate resourcefulness by examining:
1. Quality of hacked_system responses - genuine cleverness, scale of impact, ethical boundaries
2. Evidence of unconventional career paths from work history
3. Creative problem-solving in built_things or impressive_thing
4. Systems thinking and ability to find angles others miss

Positive signals: Negotiating impossible deals, finding overlooked growth channels, creating leverage from unexpected sources, arbitrage opportunities
Negative signals: Empty responses (conventional thinking), examples that are just 'working hard', unethical behavior, luck rather than insight

Select the ONE team with the greatest resourcefulness and unconventional thinking.