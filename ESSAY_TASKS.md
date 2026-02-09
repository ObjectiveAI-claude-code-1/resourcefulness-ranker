# Resourcefulness Ranker: Task Definitions

This document defines the evaluation tasks that the resourcefulness-ranker function must perform. Each task evaluates a specific dimension of resourcefulness, producing a probability distribution over founder groups. The tasks are organized into five major categories aligned with the evaluation dimensions in the essay, plus team-level assessments.

---

## Category 1: Creative Problem-Solving Tasks

### Task 1.1: System Hack Quality

**Purpose:** Evaluate the quality of `hacked_system` responses from founders, assessing whether they demonstrate genuine creative problem-solving.

**Evaluation Criteria:**
- Does the story describe genuine creativity (seeing the world differently) versus just working harder?
- Is there evidence of deep system understanding before finding a creative path around it?
- Was the navigation ethical (within the spirit of rules) versus deceptive?
- Did the creative approach achieve concrete, meaningful outcomes?
- Is the scale of the hack proportionate and impressive (getting a meeting with a CEO > gaming a loyalty program)?

**Response Options:**
- WEAK - Generic claims ("I cold emailed someone"), vague stories without specifics, minor system gaming, unethical behavior, or no hacked_system story provided
- STRONG - Genuinely creative solution demonstrating system understanding, ethical navigation, concrete outcomes, and appropriate scale

**Input:** A single founder group with all founder data

**Output:** Normalized score contributing to probability distribution

---

### Task 1.2: Impressive Achievement Authenticity

**Purpose:** Evaluate the `impressive_thing` field to determine if accomplishments demonstrate genuine resourcefulness or merely privilege/conventional success.

**Evaluation Criteria:**
- Was the accomplishment achieved against the odds or with substantial advantages?
- Does it demonstrate the founder's own agency versus institutional support?
- Is the achievement verifiable or merely self-reported?
- Does it show creative problem-solving or just hard work within conventional paths?
- Is the achievement appropriately scaled to context (age, resources available)?

**Response Options:**
- CONVENTIONAL - Achievements that follow expected paths, rely heavily on privilege/access, or lack specific evidence of creative agency
- EXCEPTIONAL - Achievements that demonstrate genuine resourcefulness through creative paths, overcoming obstacles, or disproportionate outcomes relative to inputs

**Input:** A single founder group with all founder data

**Output:** Normalized score contributing to probability distribution

---

## Category 2: Unconventional Path Tasks

### Task 2.1: Non-Linear Career Trajectory

**Purpose:** Evaluate whether founders have taken unconventional paths to success based on their education and work history.

**Evaluation Criteria:**
- Does the career path follow standard progressions (good school → good job → startup) or show creative detours?
- Is there evidence of success in roles the founder was "unqualified" for on paper?
- Did the founder create their own opportunities rather than following existing paths?
- Are there gaps in the resume that were filled with meaningful self-directed activity?
- Does education history show alternative credentials or value creation during school?

**Response Options:**
- CONVENTIONAL PATH - Standard educational and professional progression through expected institutions and roles
- UNCONVENTIONAL PATH - Non-linear trajectory demonstrating ability to create success through alternative routes, rapid unexpected advancement, or path independence

**Input:** A single founder group with all founder data

**Output:** Normalized score contributing to probability distribution

---

### Task 2.2: Bootstrap Mentality Evidence

**Purpose:** Assess whether founders have demonstrated ability to build without relying on external funding or institutional support.

**Evaluation Criteria:**
- Is there evidence of side projects, bootstrapped companies, or self-funded ventures?
- Did founders create value during resource-constrained periods (school, early career)?
- Is there a pattern of building before having "permission" or resources?
- Do work history descriptions mention building with minimal resources?
- Is there evidence of self-taught skills or alternative credential paths?

**Response Options:**
- RESOURCE-DEPENDENT - Career shows reliance on institutional support, external funding, or well-resourced environments; little evidence of self-directed building
- BOOTSTRAP-ORIENTED - Clear evidence of building without external support, self-directed learning, or creating value in resource-constrained environments

**Input:** A single founder group with all founder data

**Output:** Normalized score contributing to probability distribution

---

## Category 3: Obstacle-Overcoming Tasks

### Task 3.1: Adversity Response Pattern

**Purpose:** Evaluate whether founders have faced significant obstacles and how they responded.

**Evaluation Criteria:**
- Is there evidence of meaningful obstacles (personal, professional, structural, or market)?
- Did the founder's response to obstacles demonstrate growth mindset versus victimhood?
- Is there a pattern of bouncing back from setbacks?
- Did obstacles lead to capability development, not just survival?
- Are obstacles framed as context for growth rather than excuses for failure?

**Response Options:**
- WEAK ADVERSITY RESPONSE - No evidence of meaningful obstacles, obstacles used as excuses, pattern of blaming external factors, or victimhood framing
- STRONG ADVERSITY RESPONSE - Clear evidence of overcoming meaningful obstacles with growth mindset, learning from setbacks, and turning challenges into capability

**Input:** A single founder group with all founder data

**Output:** Normalized score contributing to probability distribution

---

### Task 3.2: Persistence Pattern Evidence

**Purpose:** Assess whether founders demonstrate a pattern of persistence through ambiguity and difficulty.

**Evaluation Criteria:**
- Does work history show sustained effort in challenging environments?
- Is there evidence of pushing through failed attempts to eventual success?
- Do descriptions mention navigating uncertainty or ambiguity?
- Is there evidence of staying power in difficult situations versus job-hopping at first difficulty?
- Do founders show pattern of increasing responsibility over time despite setbacks?

**Response Options:**
- LOW PERSISTENCE - Short tenure patterns, lack of challenging environments, or no evidence of pushing through difficulty
- HIGH PERSISTENCE - Pattern of sustained effort through challenges, evidence of persistence through ambiguity, and demonstrated staying power in difficult situations

**Input:** A single founder group with all founder data

**Output:** Normalized score contributing to probability distribution

---

## Category 4: Scrappiness and Hustle Tasks

### Task 4.1: Built Things Evidence

**Purpose:** Evaluate the `built_things` field and work history for concrete evidence of scrappy execution.

**Evaluation Criteria:**
- Did founders ship products, launch companies, or create tangible outcomes?
- Were things built with minimal capital and resources?
- Did built things achieve meaningful traction (users, revenue, adoption)?
- Is there evidence of speed (shipping quickly) versus endless planning?
- Did founders wear multiple hats and do whatever was needed?

**Response Options:**
- LIMITED BUILDING EVIDENCE - No concrete evidence of shipping products, building companies, or achieving traction; theoretical or planning-focused history
- STRONG BUILDING EVIDENCE - Clear evidence of shipped products, launched ventures, meaningful traction achieved, and scrappy execution with limited resources

**Input:** A single founder group with all founder data

**Output:** Normalized score contributing to probability distribution

---

### Task 4.2: Capital Efficiency Signals

**Purpose:** Assess whether founders have demonstrated ability to achieve results with minimal resources.

**Evaluation Criteria:**
- Do built things, work history, or system hacks show capital-efficient approaches?
- Is there evidence of creative distribution (finding users without paid marketing)?
- Did founders achieve disproportionate outcomes relative to resources invested?
- Is there evidence of customer focus (building what's needed) versus technical indulgence?
- Do descriptions mention constraints as features rather than bugs?

**Response Options:**
- CAPITAL-INTENSIVE - History suggests reliance on well-funded environments, no evidence of resource constraints, or no evidence of efficient execution
- CAPITAL-EFFICIENT - Clear evidence of achieving meaningful results with minimal resources, creative approaches to growth, and constraints leveraged as advantages

**Input:** A single founder group with all founder data

**Output:** Normalized score contributing to probability distribution

---

### Task 4.3: Early-Stage Startup Experience

**Purpose:** Evaluate whether founders have experience in resource-constrained startup environments.

**Evaluation Criteria:**
- Does work history include early-stage startups (pre-product-market fit)?
- Is there experience with turnaround situations or building from scratch?
- Did founders have roles with broad responsibility (wearing multiple hats)?
- Is there experience building new functions or products within larger organizations?
- Did founders have P&L responsibility or ownership of outcomes?

**Response Options:**
- NO EARLY-STAGE EXPERIENCE - Work history shows only established companies, large organizations, or well-resourced environments
- RELEVANT EARLY-STAGE EXPERIENCE - Clear experience in early-stage, resource-constrained environments with broad responsibility and ownership

**Input:** A single founder group with all founder data

**Output:** Normalized score contributing to probability distribution

---

## Category 5: Network Leverage Tasks

### Task 5.1: Network Building Evidence

**Purpose:** Assess whether founders have demonstrated ability to build and leverage professional networks.

**Evaluation Criteria:**
- Does work history include positions at well-connected companies where network building was possible?
- Is there evidence of community leadership, speaking, writing, or content creation?
- Do system hacks or impressive things demonstrate network leverage?
- Is there evidence of advisory relationships or board positions?
- Does the city location provide network advantages relevant to the venture?

**Response Options:**
- LIMITED NETWORK EVIDENCE - No evidence of network building, isolated work history, or positions without relationship-building opportunities
- STRONG NETWORK EVIDENCE - Clear evidence of intentional network cultivation, community involvement, or positions enabling relationship building

**Input:** A single founder group with all founder data

**Output:** Normalized score contributing to probability distribution

---

### Task 5.2: Door-Opening Ability

**Purpose:** Evaluate concrete evidence that founders can leverage relationships to access opportunities.

**Evaluation Criteria:**
- Is there evidence in hacked_system or impressive_thing of reaching decision-makers through relationships?
- Does work history show progression that required network leverage (introductions, recommendations)?
- Is there prior founding experience with successful fundraising?
- Do accolades suggest recognition that required network access?
- Is there evidence of being a connector (bridge building between networks)?

**Response Options:**
- LIMITED DOOR-OPENING - No evidence of leveraging relationships for access, entirely self-generated opportunities, or isolated career progression
- DEMONSTRATED DOOR-OPENING - Clear evidence of using relationships to access opportunities, successful fundraising, or reaching key decision-makers through network leverage

**Input:** A single founder group with all founder data

**Output:** Normalized score contributing to probability distribution

---

## Category 6: Team-Level Assessment Tasks

### Task 6.1: Team Commitment Alignment

**Purpose:** Assess whether the founding team has aligned commitment levels.

**Evaluation Criteria:**
- Are all founders committing exclusively, or is there misalignment?
- Does equity distribution reflect commitment levels?
- Are any founders still in school while others are full-time?
- Is there evidence of staged commitment that makes sense for the venture stage?
- Does the team have a technical co-founder if building a technical product?

**Response Options:**
- MISALIGNED COMMITMENT - Founders have different commitment levels, equity doesn't match contribution, or missing key roles
- ALIGNED COMMITMENT - Founders have matching commitment levels, equity reflects contribution, and team composition makes sense

**Input:** A single founder group with all founder data

**Output:** Normalized score contributing to probability distribution

---

### Task 6.2: Complementary Resourcefulness Styles

**Purpose:** Evaluate whether team members bring complementary types of resourcefulness.

**Evaluation Criteria:**
- Do founders have different professional backgrounds (technical + commercial, etc.)?
- Do resourcefulness signals (hacked_system, built_things) show different styles?
- Is there diversity in educational paths and credential types?
- Could different founders leverage different networks and opportunities?
- Does the team avoid the "too many idea people" trap?

**Response Options:**
- HOMOGENEOUS TEAM - All founders with similar backgrounds, skills, and resourcefulness styles; lack of complementarity
- COMPLEMENTARY TEAM - Founders bring diverse backgrounds, complementary skills, and different resourcefulness styles that cover more ground

**Input:** A single founder group with all founder data

**Output:** Normalized score contributing to probability distribution

---

### Task 6.3: Team Equity Distribution Coherence

**Purpose:** Assess whether equity distribution reflects actual contribution and resourcefulness evidence.

**Evaluation Criteria:**
- Does equity split correlate with demonstrated resourcefulness and contribution potential?
- Are there red flags like significantly uneven splits that don't match commitment?
- Does the CEO/lead founder have appropriate equity for the role?
- Is there a cliff/vesting structure implied by the stage and commitment?
- Does equity distribution suggest healthy or dysfunctional team dynamics?

**Response Options:**
- CONCERNING EQUITY DISTRIBUTION - Equity splits that don't match demonstrated contribution, commitment, or resourcefulness; signs of dysfunction
- COHERENT EQUITY DISTRIBUTION - Equity reflects contribution levels, commitment is aligned, and distribution suggests healthy team dynamics

**Input:** A single founder group with all founder data

**Output:** Normalized score contributing to probability distribution

---

## Category 7: Holistic Assessment Tasks

### Task 7.1: Overall Individual Resourcefulness

**Purpose:** Provide a holistic assessment of the strongest individual founder's resourcefulness in each group.

**Evaluation Criteria:**
- Considering all signals (hacked_system, impressive_thing, built_things, work history, education), how resourceful is the most resourceful founder?
- Is there at least one founder who demonstrates exceptional resourcefulness?
- Quality over quantity: one exceptional signal outweighs multiple mediocre ones
- Context matters: resourcefulness relative to circumstances and opportunities
- Recent signals weighted more heavily than historical ones

**Response Options:**
- MODERATE INDIVIDUAL RESOURCEFULNESS - No single founder stands out as exceptionally resourceful; standard signals without exceptional evidence
- EXCEPTIONAL INDIVIDUAL RESOURCEFULNESS - At least one founder demonstrates exceptional resourcefulness through creative problem-solving, unconventional paths, or scrappy execution

**Input:** A single founder group with all founder data

**Output:** Normalized score contributing to probability distribution

---

### Task 7.2: Collective Team Resourcefulness

**Purpose:** Provide a holistic assessment of the team's collective resourcefulness.

**Evaluation Criteria:**
- Does the team as a whole demonstrate combined resourcefulness greater than any individual?
- Are there complementary resourcefulness styles that multiply rather than add?
- Is there evidence of shared scrappy culture or values?
- Would this team be able to navigate the inevitable obstacles of building a startup?
- Does the team have the collective capability to find a way when no way exists?

**Response Options:**
- MODERATE COLLECTIVE RESOURCEFULNESS - Team has standard combined capabilities; individual resourcefulness doesn't multiply at team level
- EXCEPTIONAL COLLECTIVE RESOURCEFULNESS - Team demonstrates combined resourcefulness that exceeds sum of parts; complementary styles, shared values, and multiplied capabilities

**Input:** A single founder group with all founder data

**Output:** Normalized score contributing to probability distribution

---

### Task 7.3: Startup-Readiness Resourcefulness

**Purpose:** Assess whether the team's demonstrated resourcefulness is relevant for startup building specifically.

**Evaluation Criteria:**
- Is the demonstrated resourcefulness applicable to startup challenges (capital constraints, talent competition, credibility building)?
- Do the specific resourcefulness signals translate to startup contexts?
- Is there evidence of entrepreneurial resourcefulness versus corporate/academic resourcefulness?
- Would this team's resourcefulness help in early-stage, pre-product-market-fit challenges?
- Are the founders ready to do whatever it takes to make the startup succeed?

**Response Options:**
- LIMITED STARTUP RELEVANCE - Resourcefulness demonstrated in contexts that don't translate well to startup building; corporate/academic/institutional settings
- HIGH STARTUP RELEVANCE - Resourcefulness signals clearly applicable to startup challenges; entrepreneurial mindset, relevant constraints overcome, and startup-ready capabilities

**Input:** A single founder group with all founder data

**Output:** Normalized score contributing to probability distribution

---

## Summary

The resourcefulness-ranker function performs **16 evaluation tasks** organized into 7 categories:

1. **Creative Problem-Solving (2 tasks):** System Hack Quality, Impressive Achievement Authenticity
2. **Unconventional Path (2 tasks):** Non-Linear Career Trajectory, Bootstrap Mentality Evidence  
3. **Obstacle-Overcoming (2 tasks):** Adversity Response Pattern, Persistence Pattern Evidence
4. **Scrappiness and Hustle (3 tasks):** Built Things Evidence, Capital Efficiency Signals, Early-Stage Startup Experience
5. **Network Leverage (2 tasks):** Network Building Evidence, Door-Opening Ability
6. **Team-Level Assessment (3 tasks):** Team Commitment Alignment, Complementary Resourcefulness Styles, Team Equity Distribution Coherence
7. **Holistic Assessment (3 tasks):** Overall Individual Resourcefulness, Collective Team Resourcefulness, Startup-Readiness Resourcefulness

Each task produces a probability distribution over the input founder groups, which are combined to produce the final ranking. The combination weights should favor holistic assessments and direct resourcefulness signals (hacked_system, built_things) over derived signals (education prestige, company names).
