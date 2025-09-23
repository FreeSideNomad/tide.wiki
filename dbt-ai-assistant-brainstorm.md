# DBT AI Assistant - Safety-First Design

## Project Overview
A standalone DBT skill-building tool for individuals without access to therapy. Uses a decision-tree architecture with NLP personalization to guide users to appropriate skills while maintaining strict safety boundaries. NOT a chatbot - uses structured decision paths with AI enhancement for personalization only.

## Key Design Principles
- **Safety First**: Prioritize user safety over functionality
- **DBT-Specific**: Focus exclusively on evidence-based DBT skills and techniques
- **Fact vs. Perception Awareness**: Distinguish between objective facts and user perceptions
- **Human Oversight**: Integrate qualified human advisors when needed
- **Transparency**: Make AI limitations and scope explicitly clear to users

## Current Mental Health AI Landscape (2024-2025 Research)

### Major Safety Concerns Identified:
1. **No FDA Approval**: No AI chatbots currently approved for mental health diagnosis/treatment
2. **Dangerous Incidents**: Documented cases of AI providing harmful advice leading to serious outcomes
3. **Validation Bias**: AI systems often reinforce user's version of truth rather than challenging distorted thinking
4. **Crisis Mishandling**: Inadequate response to self-harm or suicidal ideation
5. **Lack of Clinical Oversight**: Most systems operate without qualified mental health professional review

### Regulatory Environment:
- APA has urged FTC to implement safeguards for AI mental health apps
- EU AI Act (2024) establishes binding legislation for high-risk AI systems
- Current gap: No comprehensive regulatory framework for mental health AI in US

## User Questions to Explore:

### Target Users & Context:
1. Who is the primary user - individuals in DBT therapy, those seeking DBT skills, or both?
2. Should this supplement existing therapy or serve as standalone skill-building tool?
3. What DBT skill modules should we prioritize (Mindfulness, Distress Tolerance, Emotion Regulation, Interpersonal Effectiveness)?

### Safety & Clinical Alignment:
4. How should the system handle crisis situations or self-harm ideation?
5. What level of clinical oversight/review do you envision for the human advisor integration?
6. Should the system have built-in limitations on certain topics (e.g., trauma processing, diagnosis)?

### User Context & Assessment:
7. How frequently should the contextual questionnaire be updated?
8. What specific DBT-relevant factors should the questionnaire assess?
9. How should the system distinguish between user's emotional state vs. factual circumstances?

### Technical & Ethical Boundaries:
10. What constitutes "jailbreaking" in this context?
11. How should the system handle conflicting information between user self-reports and behavioral patterns?

## Brainstormed Features

### Core DBT Skill Modules:
- **Mindfulness Skills**: Guided exercises, present-moment awareness techniques
- **Distress Tolerance**: Crisis survival strategies, radical acceptance practices
- **Emotion Regulation**: Emotion identification, intensity scaling, opposite action
- **Interpersonal Effectiveness**: DEAR MAN, boundary setting, relationship skills

### Safety Features:
- **Crisis Detection**: Monitor for self-harm language, suicidal ideation
- **Clinical Escalation**: Automatic referral to human advisors for concerning content
- **Scope Limitations**: Clear boundaries on what the AI can/cannot address
- **Evidence-Based Responses**: All advice grounded in DBT research and practices

### User Context System:
- **Initial Assessment**: Comprehensive DBT-focused questionnaire
- **Dynamic Updates**: Regular check-ins to update user context
- **Fact vs. Perception Tracking**: Separate objective circumstances from emotional interpretations
- **Progress Monitoring**: Track skill usage and effectiveness over time

### Human Integration:
- **Advisor Review**: Option for qualified DBT therapists to review conversations
- **Escalation Protocols**: Clear criteria for when human intervention is required
- **Collaborative Care**: Integration with existing therapy when applicable

## Safety Considerations

### Anti-Jailbreaking Measures:
- Strict prompt engineering to prevent off-topic responses
- Regular testing for attempts to bypass safety constraints
- Clear communication of AI limitations to users

### Clinical Boundaries:
- No diagnosis or treatment recommendations
- No crisis counseling beyond immediate safety planning
- No interpretation of trauma or complex psychological issues
- Clear disclaimers about AI limitations

### Data Safety:
- Minimal data collection focused on skill practice
- Explicit consent for human advisor review
- Secure handling of mental health information

## Updated Design Decisions (Based on Clarification)

### Core Architecture:
- **Decision Tree Primary**: Structured paths based on evidence-based DBT protocols
- **NLP Enhancement**: Personalization layer without allowing free-form responses
- **Standalone Tool**: Serves users without access to therapy
- **Validation Approach**: Empathetic validation without reinforcing maladaptive patterns

### Crisis Handling:
- **Safety Plan Integration**: User creates safety plan during registration
- **Resource Provision**: Show crisis resources and guide through safety plan steps
- **No Direct Counseling**: System guides to pre-established user resources

### Human Advisor Structure:
- **Tiered Approach**: Multiple levels of human support
- **Integration Points**: Clear escalation criteria and workflows

## Key Design Questions to Resolve:

## Design Decisions Made:

### 1. Tree Navigation Approach:
- **Phase 1**: Start with structured options (user selects from preset scenarios)
- **Phase 2**: Develop NLP layer for more natural input processing
- **Initial Structure**: "I'm having an interpersonal conflict" vs "I'm feeling overwhelmed" vs "I'm having urges"

### 2. Safety Plan Integration:
- **Template**: Use Rutgers DBT Adult Crisis Plan as foundation
- **Components**: Crisis survival skills, warning signs, triggers, coping strategies, support resources
- **Research Finding**: Safety planning reduces suicidal behavior risk by 45%
- **Focus**: "Crisis Survival Skills for when ineffective urges show up"

### 3. Human Advisor Activation:
- **Automatic Triggers**: System uncertainty about appropriate skills OR crisis detection
- **Manual Option**: User can request human support
- **No Triggers**: Usage patterns alone (maintains privacy)

### 4. Maladaptive Pattern Detection:
- **Selected Approach**: Option A - Pre-defined phrase matching
- **Implementation**: Simple keyword detection ("always", "never", "everyone", "no one")
- **Benefits**: Easy to implement, test, audit; low false positive risk; transparent to users

### 5. Human Advisor System:
- **Decision**: Removed for initial version to simplify development and focus on core functionality
- **Future Consideration**: May be added in later versions based on user needs and system maturity

### 6. Safety Plan Registration:
- **Timing**: Required upon registration (before accessing any skills)
- **Flexibility**: Users can modify and add to plan over time
- **Foundation**: Based on Rutgers DBT Adult Crisis Plan template

## Critical Design Questions for Tree Structure:

### Primary Branching Strategy Options:
1. **Situation-First**: "What's happening?" → Interpersonal conflict / Emotional overwhelm / Crisis urges / Daily stress
2. **Feeling-First**: "How are you feeling?" → Angry/Sad/Anxious/Numb → Then situation context
3. **Goal-First**: "What do you want to work on?" → Managing emotions / Improving relationships / Handling crisis / Building mindfulness
4. **Hybrid**: Intensity check first (Crisis level vs. Daily coping) → Then situation/feeling branches

### Skill Targeting Precision:
5. Endpoint specificity: Single skill (e.g., "STOP technique") vs. skill category (e.g., "Distress tolerance skills")?
6. Should tree account for user's skill familiarity level?
7. Optimal decision points: 2-3 clicks for speed vs. 4-6 for precision?

### Context Integration:
8. Include intensity levels (1-10 scale) to guide skill selection?
9. Consider time availability ("Quick skill" vs. "I have 15+ minutes")?
10. Factor in past successful skills for recommendations?

### Safety Plan Workflow:
11. Should safety plan be mandatory before ANY skill access or just crisis features?
12. Required vs. optional components during initial setup?
13. Should system validate plan completeness?

## Final Design Decisions:

### 7. Crisis Threshold & Detection:
- **Intensity Threshold**: Level 8+ (on 1-10 scale) triggers safety plan activation
- **Crisis Indicators**: Any mention of suicidal ideation or self-harm triggers immediate safety plan
- **Bypass Protocol**: Crisis detection bypasses normal tree flow and goes directly to safety plan

### 8. Tree Structure & Skill Targeting:
- **Approach**: Hybrid model with adaptive questioning depth
- **Flow**: Crisis check → Situation type → Context refinement → Specific skill recommendation
- **Endpoint Strategy**:
  - Specific techniques when situation clearly indicates one skill (e.g., DEAR MAN for specific interpersonal need)
  - Broader categories when multiple skills could apply or situation is ambiguous
- **Adaptive Depth**: System continues asking questions until confident recommendation can be made
- **Time Flexibility**: Provide both short (2-5 min) and longer (10-20 min) skill options

### 9. Skill Coaching Integration:
- **Context-Aware Coaching**: When user selects a skill, offer guided coaching using their specific situation
- **Personalization**: Adapt skill application to user's stated goals and context
- **Example**: For DEAR MAN, provide situation-specific ideas and modifications based on user's relationship and goals

### 10. Evidence-Based Requirement:
- **Foundation**: All tree logic and skill recommendations must align with psychological literature and DBT best practices
- **Validation**: Each branch and endpoint requires clinical evidence support

## Evidence-Based DBT Structure (2024-2025 Research)

### Clinical Module Sequence:
1. **Mindfulness** (Foundation) - Core for all other skills
2. **Distress Tolerance** - Crisis survival and acceptance skills
3. **Emotion Regulation** - Managing difficult emotions
4. **Interpersonal Effectiveness** - Communication and relationships

### Research Findings:
- **Effectiveness**: 8 high-quality RCTs confirm DBT effectiveness
- **Dropout Rate**: Low overall dropout (27.3%) with moderate effect sizes
- **Mechanism**: DBT skills are key mechanism of change for suicide attempts, NSSI, depression, anger
- **Stand-alone Training**: Growing evidence for DBT skills training as transdiagnostic treatment
- **Priority Targets**: Suicidal behavior and self-directed violence are primary treatment targets

## Development Roadmap for Decision Tree

### Phase 1: Core Tree Structure (MVP)
**Timeline: 4-6 weeks**

#### Week 1-2: Foundation Layer
1. **Crisis Detection System**
   - Intensity scale (1-10) with 8+ threshold
   - Keyword detection for self-harm/suicidal ideation
   - Direct routing to safety plan

2. **Primary Situation Branching**
   - Interpersonal conflict → Interpersonal Effectiveness
   - Emotional overwhelm → Emotion Regulation
   - Crisis urges/impulses → Distress Tolerance
   - Building awareness/focus → Mindfulness

#### Week 3-4: Skill Mapping
3. **Specific Skill Endpoints**
   - **Mindfulness**: Observe, Describe, Participate, Non-judgmentally, One-mindfully, Effectively
   - **Distress Tolerance**: TIPP, STOP, Pros/Cons, Distraction, Self-Soothing
   - **Emotion Regulation**: PLEASE, Opposite Action, Emotion Surfing, Check the Facts
   - **Interpersonal Effectiveness**: DEAR MAN, GIVE, FAST

4. **Context Refinement Logic**
   - Time available (quick vs. extended)
   - Intensity level (if not crisis)
   - Past successful skills (future feature)

#### Week 5-6: Basic Coaching Framework
5. **Skill Coaching Templates**
   - Structured guidance for each specific skill
   - Context-aware prompts and modifications
   - Progress tracking and completion confirmation

### Phase 2: Enhanced Decision Logic (Weeks 7-10)
6. **Adaptive Questioning System**
   - Dynamic questioning based on unclear responses
   - Confidence scoring for recommendations
   - Multiple pathway resolution

7. **Maladaptive Pattern Detection**
   - Implementation of Option A (keyword matching)
   - "Always", "never", "everyone", "no one" flagging
   - Gentle reframing responses

### Phase 3: Safety & Validation (Weeks 11-12)
8. **Safety Plan Integration**
   - Rutgers DBT template implementation
   - Registration workflow
   - Crisis activation protocols

9. **Clinical Validation**
   - Literature review for each decision point
   - Expert review of tree logic
   - User testing with DBT-trained professionals

### Phase 4: Personalization Layer (Weeks 13-16)
10. **Context-Aware Coaching**
    - Situation-specific skill adaptations
    - Goal-oriented modifications
    - User history integration

11. **NLP Enhancement Preparation**
    - Natural language input processing framework
    - Structured-to-NLP transition planning

## Crisis Detection System (Evidence-Based Design)

### Foundation: Linehan Risk Assessment and Management Protocol (LRAMP)
- Direct assessment of suicidal ideation when triggered
- Continuous monitoring via intensity scales
- Immediate intervention for high-risk indicators

### Multi-Level Detection:
1. **Level 1**: Keyword detection (immediate crisis terms)
2. **Level 2**: Intensity scale (8+ triggers assessment)
3. **Level 3**: Context analysis (concerning phrases)
4. **Level 4**: Pattern detection (maladaptive language)

### Hybrid Implementation:
- **JSON Structure**: Defines decision nodes and conditions
- **Rule Engine**: Processes user input and determines risk level
- **Template System**: Provides structured responses and coaching

### Key Design Files:
- Main design: `dbt-ai-assistant-brainstorm.md`
- Crisis system: `dbt-crisis-detection-system.md`
- Distress Tolerance module: `dbt-distress-tolerance-tree.md`

## Technical Implementation Decisions

### Technology Stack
- **Framework**: Flutter (cross-platform for web, iOS, Android)
- **Benefits**: Single codebase, native performance, excellent UI capabilities
- **State Management**: Provider or Riverpod for reactive updates
- **Local Storage**: Hive or SQLite for offline safety plans
- **Backend**: Firebase for HIPAA-compliant cloud storage (with BAA)

### Safety Plan Registration Requirements
- **Warning Signs**: REQUIRED (minimum 1)
- **Coping Strategies**: REQUIRED (minimum 3)
- **Support Contacts**: HIGHLY RECOMMENDED (soft prompt, not blocking)
- **Professional Contacts**: OPTIONAL
- **Rationale**: Recognizes some users may be isolated but still need support

### MVP Scope: Distress Tolerance Module
- **Focus**: Crisis survival and distress management skills
- **Core Skills**: TIPP, STOP, Pros/Cons, Distraction, Self-Soothing, IMPROVE
- **Rationale**: Most immediately useful for crisis situations
- **Future Modules**: Add Emotion Regulation → Interpersonal → Mindfulness

## Immediate Next Steps:
1. Design Distress Tolerance decision tree with skill selection logic
2. Create Flutter app architecture with crisis detection first
3. Build safety plan registration flow with soft/hard requirements
4. Implement TIPP as first fully coached skill
5. Test with safety-first approach before adding features

## Clinical Validation Requirements:
- Each decision point must reference DBT literature
- Skill recommendations must follow evidence-based protocols
- Crisis detection must meet clinical safety standards
- Coaching content must align with DBT therapy principles
3. Design registration safety plan creation process
4. Establish tiered human advisor protocols
5. Create validation language guidelines
6. Develop crisis detection and escalation workflows

---

*This document represents initial brainstorming and will evolve as we refine the concept.*