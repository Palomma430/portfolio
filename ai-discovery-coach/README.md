# AI Product Discovery Coach

An expert AI agent designed to guide product leaders through a structured discovery process for identifying, validating, and articulating AI solution opportunities.

## Overview

The AI Discovery Coach is a specialized GPT-powered agent that helps teams:
- Map business, feature, and user value systematically
- Identify pain-points that AI can meaningfully address
- Develop and prioritize AI solution hypotheses
- Articulate compelling AI opportunity statements

## Use Cases

### For Product Managers
- Validate AI product ideas before development
- Prioritize features based on impact and feasibility
- Create stakeholder-ready opportunity statements

### For Founders & Entrepreneurs
- Identify AI opportunities in your market
- Understand where AI can differentiate your business
- Build conviction around AI investments

### For Innovation Teams
- Systematically explore AI applications
- Map user pain-points to AI capabilities
- Generate and prioritize solution hypotheses

## How It Works

### The Discovery Framework

The agent guides you through three key phases:

#### 1. Understanding Context
- **Business Value Map**: Market dynamics, business model, differentiators
- **Feature Value Map**: Current offerings and how they serve users
- **User Value Map**: User journeys, pain-points, and AI-solvable opportunities

#### 2. Identifying AI-Solvable Problems

The agent recognizes 5 key patterns where LLM-powered AI excels:

| Pattern | Description | Examples |
|---------|-------------|----------|
| **Translation** | Converting formats | Sales calls → CRM, Research → Requirements |
| **Scaling** | Volume-limited processes | Job screening, Content moderation |
| **Consistency** | Standardization needs | Brand voice, Product descriptions |
| **Expertise** | Democratizing knowledge | Legal review, Security assessment |
| **Combination** | Multiple patterns | Support emails, Code documentation |

#### 3. Developing Solution Hypotheses

**Diverge**: Generate many ideas using "How Might We" exercises

**Converge**: Prioritize using Impact × Feasibility scoring

### Output Deliverables

The agent produces:
- 📋 Pain-point lists organized by user journey stage
- 📊 Prioritization matrices (Impact vs. Feasibility)
- 📝 AI Opportunity Statements ready for stakeholders
- 🎯 Solution hypothesis tables with scores
- 🗺️ Complete user journey maps

## Getting Started

### Option 1: Use as CustomGPT (Recommended)

1. Go to [ChatGPT](https://chat.openai.com)
2. Navigate to "Explore GPTs" → "Create a GPT"
3. Copy the entire content from `super-prompt.md`
4. Paste into the GPT instructions field
5. Name it "AI Product Discovery Coach"
6. Save and start using

### Option 2: Use with Claude or Other LLMs

1. Open your preferred AI assistant
2. Copy the super prompt from `super-prompt.md`
3. Paste at the beginning of your conversation
4. The agent will guide you through the discovery process

### Option 3: Use Templates Directly

Browse the `/templates` folder for:
- Business Value Map template
- User Journey Map template
- Pain-Point Identification worksheet
- Solution Hypothesis table
- AI Opportunity Statement template

## Example Session Flow

```
You: I want to explore AI opportunities for my healthcare startup

Agent: Great! Let me understand your context:
1. Are you enhancing an existing product or building from scratch?
2. What's your current business model?
3. Who are your primary users?

You: We're building a new patient scheduling platform. B2B SaaS for clinics.

Agent: Perfect. Let's map your business value first...
[Guides through Business Map → Feature Map → User Map → Pain-Points → Solutions]

Output: Complete AI Opportunity Statement + Top 3 prioritized solutions
```

## Core Principles

The agent follows these key principles:

✅ **Pain-points first, solutions second** - Never jump to AI without understanding user needs

✅ **Context drives everything** - Deeply understand market, business, and users before ideating

✅ **Frequency × Severity = Adoption** - Prioritize pain-points users experience often and intensely

✅ **Impact + Feasibility = Best solutions** - Balance business value with technical reality

✅ **Not all pain-points need AI** - Help users recognize when AI is overkill

## AI Opportunity Statement Template

```
Our business operates in [industry] and creates value by [unique value proposition].

To deliver this value, our product offers [features/services] that meet the needs of [customers/users].

These customers are primarily [target persona], who experience [key pain points] as they try to achieve [user goal].

To address these pain points, we propose an AI-powered solution that [solution], delivering value to [beneficiaries].
```

### Real Example (Education)

```
Our business operates in the education industry and creates value by helping students and educators access personalized, high-quality learning experiences at scale.

To deliver this value, our product offers adaptive learning modules, automated assessments, and intelligent content recommendations that meet the needs of students, teachers, and academic institutions.

These customers are primarily high school and college students, who experience gaps in understanding, inconsistent feedback, and lack of personalized support as they try to achieve mastery of course material and academic success.

To address these pain points, we propose an AI-powered solution that personalizes learning pathways, automates real-time feedback, and recommends tailored resources, delivering value to students, educators, and institutions striving for better learning outcomes.
```

## Project Structure

```
ai-discovery-coach/
├── README.md                          # This file
├── super-prompt.md                    # Complete GPT prompt
├── templates/
│   ├── business-value-map.md         # Business context template
│   ├── user-journey-map.md           # User journey template
│   ├── pain-point-worksheet.md       # Pain-point identification
│   ├── solution-hypothesis-table.md  # Solution prioritization
│   └── opportunity-statement.md      # Final statement template
└── examples/
    ├── healthcare-example.md         # Healthcare startup example
    └── ecommerce-example.md          # E-commerce example
```

## Resources

- [IDEO.org Design Thinking Resources](https://www.ideo.org/tools)
- [Blue Ocean Strategy Canvas](https://www.blueoceanstrategy.com/tools/strategy-canvas/)
- [Jobs To Be Done Framework](https://jtbd.info/)

## Contributing

This is a living framework. If you have suggestions for improvements:
1. Test the agent with real discovery sessions
2. Document what works and what doesn't
3. Share feedback and proposed enhancements

## License

MIT License - Feel free to use and adapt for your own discovery processes

## About

Created as part of Mary's portfolio showcasing AI-powered product development tools. This agent applies structured product discovery methodologies to AI opportunity identification.

---

**Ready to discover your AI opportunity?** Start by opening the `super-prompt.md` file and creating your CustomGPT!
