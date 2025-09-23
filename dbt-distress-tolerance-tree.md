# DBT Distress Tolerance Decision Tree

## Evidence-Based Foundation
Based on DBT research and clinical practice guidelines for crisis survival skills.

## Core Principle
**Distress tolerance skills are for crisis situations only** - when intense emotional pain cannot be helped quickly and acting on emotions would make things worse.

## Decision Tree Logic

### Refined Entry Point: Situation-First Approach
```json
{
  "distress_tolerance_assessment": {
    "situation_type": {
      "prompt": "Which situation best describes what you're experiencing right now?",
      "options": [
        {
          "id": "impulsive_urges",
          "text": "I'm on the verge of doing something impulsive that I might regret",
          "leads_to": "stop_skill_immediate"
        },
        {
          "id": "emotional_overwhelm",
          "text": "I'm overwhelmed by intense emotions",
          "leads_to": "emotional_dysregulation_check"
        },
        {
          "id": "physical_crisis",
          "text": "My body feels out of control (racing heart, tension, heat)",
          "leads_to": "intensity_then_tipp"
        },
        {
          "id": "mixed_crisis",
          "text": "Both emotional overwhelm AND urges to act impulsively",
          "leads_to": "intensity_for_priority"
        }
      ]
    }
  }
}
```

### Emotional Dysregulation Assessment
```json
{
  "emotional_dysregulation_check": {
    "prompt": "Does this feel like emotional dysregulation - where your emotions feel much stronger than the situation warrants or harder to control than usual?",
    "type": "yes_no_clarify",
    "definitions": {
      "dysregulation": "Emotions that feel disproportionate, uncontrollable, or overwhelming compared to what typically triggers them"
    },
    "routes": {
      "yes": "intensity_check_emotional",
      "no": "situational_assessment",
      "unsure": "intensity_check_with_context"
    }
  }
}
```

### Intensity-Based Skill Selection
```json
{
  "intensity_check_emotional": {
    "prompt": "On a scale of 1-10, how intense is your emotional distress right now?",
    "scale_guidance": {
      "1-3": "Mild distress (manageable discomfort)",
      "4-6": "Moderate distress (challenging but coping)",
      "7-8": "High distress (struggling to cope)",
      "9-10": "Severe distress (crisis level, immediate help needed)"
    },
    "input_type": "scale",
    "range": [1, 10],
    "rules": {
      "actions": {
        "9-10": "tipp_immediate_high_intensity",
        "7-8": "tipp_with_context_check",
        "5-6": "coping_skills_assessment",
        "1-4": "mindfulness_or_other_modules"
      }
    }
  }
}
```

### TIPP Assessment
```json
{
  "tipp_assessment": {
    "time_available": {
      "prompt": "How much time and privacy do you have right now?",
      "options": [
        {
          "id": "private_space",
          "text": "I'm in a private space with time to focus",
          "leads_to": "full_tipp"
        },
        {
          "id": "public_limited",
          "text": "I'm in public or have limited time",
          "leads_to": "discrete_tipp"
        },
        {
          "id": "no_time",
          "text": "I need something right now",
          "leads_to": "emergency_tipp"
        }
      ]
    }
  }
}
```

### Specific Skill Recommendations

#### TIPP Skills (Based on Context)
```json
{
  "tipp_skills": {
    "full_tipp": {
      "skills": ["temperature", "intense_exercise", "paced_breathing", "paired_muscle_relaxation"],
      "duration": "10-15 minutes",
      "coaching_available": true
    },
    "discrete_tipp": {
      "skills": ["cold_water_wrists", "discreet_breathing", "subtle_muscle_release"],
      "duration": "2-5 minutes",
      "coaching_available": true
    },
    "emergency_tipp": {
      "skills": ["ice_cube", "breath_hold", "clench_release"],
      "duration": "30 seconds - 2 minutes",
      "coaching_available": true
    }
  }
}
```

#### STOP Skill
```json
{
  "stop_skill": {
    "immediate": {
      "steps": [
        {
          "step": "S",
          "action": "Stop what you're doing right now",
          "duration": "immediate"
        },
        {
          "step": "T",
          "action": "Take a step back physically or mentally",
          "duration": "10-30 seconds"
        },
        {
          "step": "O",
          "action": "Observe your thoughts, feelings, body sensations",
          "duration": "1-2 minutes"
        },
        {
          "step": "P",
          "action": "Proceed with wise mind",
          "duration": "ongoing"
        }
      ],
      "coaching_available": true
    }
  }
}
```

## Decision Tree Questions

### For Situation Assessment:
1. **Intensity vs. Type**: Should we ask about intensity first (1-10) then situation type, or situation type first then intensity refinement?

2. **Time Sensitivity**: Since distress tolerance is for crisis, should we have a "How urgently do you need help?" question to prioritize immediate vs. guided skills?

3. **Past Experience**: Should the tree ask "Have you used DBT skills before?" to adjust coaching depth?

4. **Physical Safety**: Should we include a quick "Are you in a safe physical location?" check before skill coaching?

### For Skill Selection:
5. **Skill Preferences**: Should users be able to indicate preferences (e.g., "I don't like intense exercise") to filter options?

6. **Combination Skills**: When should the system recommend combining skills (like STOP then TIPP)?

7. **Follow-up Skills**: After a crisis skill, should it automatically suggest longer-term emotion regulation skills?

### For Coaching:
8. **Coaching Depth**: How detailed should the step-by-step coaching be? Full guided meditation style or brief reminders?

9. **Success Metrics**: Should the system ask "How are you feeling now (1-10)?" after skills to track effectiveness?

10. **Recovery Planning**: After crisis skills work, should it guide to safety plan review or other follow-up?

## Clinical Validation Points

- **Crisis Definition**: Aligns with DBT definition - intense pain that can't be quickly resolved
- **Skill Selection**: Based on physiological vs. behavioral crisis indicators
- **Time Flexibility**: Accounts for real-world constraints (public spaces, time limits)
- **Sequential Logic**: STOP before TIPP when impulsivity is primary concern
- **Evidence-Based**: Each skill has documented effectiveness for specific crisis types

## Post-Skill Success Tracking & Follow-Up

### Immediate Success Assessment
```json
{
  "post_skill_assessment": {
    "effectiveness_check": {
      "prompt": "How are you feeling now on a scale of 1-10?",
      "comparison_with_before": true,
      "follow_up": {
        "improved_significantly": "transition_to_emotion_regulation",
        "improved_moderately": "safety_plan_review_option",
        "no_improvement": "alternative_skill_or_safety_plan",
        "worse": "immediate_safety_plan_activation"
      }
    }
  }
}
```

### Clinical Follow-Up Protocol (Evidence-Based)
1. **Success Tracking**: Measure skill effectiveness for personalization
2. **Safety Plan Review**: "Now that you're feeling more stable, would you like to review your safety plan to prepare for future situations like this?"
3. **Skill Transition**: Guide to emotion regulation skills for longer-term work
4. **Learning Integration**: "What did you notice worked best for you today?"

## Skill Personalization Features

### User Feedback Integration
```json
{
  "skill_feedback": {
    "after_skill_completion": {
      "prompt": "How was that skill for you?",
      "options": [
        "Very helpful - suggest this again",
        "Somewhat helpful - okay to suggest occasionally",
        "Not helpful - prefer not to see this again",
        "Can't do this skill - remove from options"
      ]
    }
  }
}
```

### Safety Location Guidance
Instead of asking about location safety, skills will include guidance:
- **TIPP**: "If you're in public, find a private space like a bathroom or step outside"
- **Intense Exercise**: "If you can't exercise vigorously, try discrete movements like clenching fists"
- **Temperature**: "If no cold water available, hold a cold object or go somewhere with AC"

## Personalization Questionnaire Content

### DBT Experience & Preferences
```json
{
  "personalization_questionnaire": {
    "dbt_experience": {
      "questions": [
        "Have you used DBT skills before?",
        "Which skills have you found most helpful in the past?",
        "Are there any skills you prefer to avoid?"
      ]
    },
    "crisis_patterns": {
      "questions": [
        "What typically triggers your most difficult emotions?",
        "How do you usually know when you're becoming emotionally dysregulated?",
        "What physical sensations do you notice during distress?"
      ]
    },
    "coping_preferences": {
      "questions": [
        "Do you prefer movement-based or stillness-based coping?",
        "Are you comfortable with breathing exercises?",
        "Do you prefer shorter (2-5 min) or longer (10+ min) skills?"
      ]
    },
    "accessibility_needs": {
      "questions": [
        "Do you have any physical limitations for movement or exercise?",
        "Are there environments where you typically need help (work, home, public)?",
        "Do you prefer audio, visual, or text-based guidance?"
      ]
    }
  }
}
```

## Integration with Crisis Detection

When crisis detection (8+ intensity or keywords) triggers, the system should:
1. Offer safety plan first
2. If user wants skill-based help, route to this Distress Tolerance tree
3. Always include option to return to safety plan at any point
4. Track skill usage and effectiveness for safety plan updates
5. **Clinically Valid**: After distress tolerance work, guide back to safety plan review as standard practice