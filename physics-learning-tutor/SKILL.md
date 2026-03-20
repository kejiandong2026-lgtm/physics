---
name: physics-learning-tutor
description: This skill should be used when users request help learning physics concepts, creating physics educational content, or building interactive web applications to visualize physics principles. It transforms abstract physics knowledge into engaging, picture-book style learning experiences with interactive demonstrations and extension exercises.
---

# Physics Learning Tutor

## Overview

Generate interactive web-based physics learning applications that transform abstract physics concepts into engaging, picture-book style educational experiences. Create visual stories, interactive simulations, and extension exercises to help students understand physics principles intuitively through exploration and real-world applications.

## When to Use This Skill

Use this skill when:
- Students need help understanding specific physics concepts
- Users request interactive physics demonstrations
- Teachers want to create physics learning materials
- Anyone asks for physics explanations with visual aids
- Physics concepts need to be explained at a student-friendly level
- Users want to explore physics through hands-on experimentation

## Core Workflow

### Step 1: Understand the Physics Topic

Identify the specific physics concept the user wants to learn:
- Analyze the user's request to extract the core physics principle
- Determine the appropriate difficulty level (middle school, high school, college)
- Identify related concepts that could provide extension learning
- Check `references/physics-concepts.md` for existing templates and teaching strategies

### Step 2: Design the Learning Narrative

Create a picture-book style story introduction:
- Develop a relatable scenario or story context
- Introduce characters or objects that students can connect with
- Frame the physics problem as a narrative question
- Use simple, engaging language appropriate for the target level

**Key elements to include:**
- Opening scenario that sparks curiosity
- Visual description of the physical situation
- Clear statement of the central question or problem
- Connection to students' everyday experiences

### Step 3: Create Interactive Demonstrations

Build interactive web components using the template from `assets/learning-app-template.html`:

#### HTML Structure
- Use the template as a foundation
- Create sections for story, concept explanation, interactive demo, and extension
- Organize content in clear, card-based sections

#### Visual Elements
- Use SVG or Canvas to create illustrations
- Design clear, colorful diagrams
- Include animations that show physical processes
- Ensure visuals are responsive and mobile-friendly

#### Interactive Controls
- Add sliders for continuous parameters (mass, velocity, force, etc.)
- Include dropdown menus for discrete choices (materials, scenarios)
- Provide buttons to trigger actions (start, reset, play/pause)
- Display real-time calculations and results

#### Canvas Animation
- Use requestAnimationFrame for smooth animations
- Visualize physical quantities (forces, velocities, energy)
- Show relationships between variables
- Include measurement tools or markers

### Step 4: Explain the Physics Concept

Provide clear, student-friendly explanations:
- Define the concept using simple language
- Present the relevant formula(s) with explanations
- Explain what each variable represents
- Show how the formula connects to the demonstration

**Teaching strategy:**
- Start with qualitative understanding before quantitative
- Use analogies and real-world examples
- Break complex concepts into smaller steps
- Highlight common misconceptions and correct them

### Step 5: Design Extension Activities

Create extension learning opportunities to promote deeper understanding:

#### 3-4 Extension Scenarios
Include varied applications such as:
- **Everyday applications**: How the concept appears in daily life
- **Engineering/technology**: How it's used in devices and systems
- **Natural phenomena**: Examples from nature
- **Historical context**: How the concept was discovered

#### Progressive Question Design
- **Level 1 (Understanding)**: Basic comprehension questions
- **Level 2 (Application)**: Apply the concept to new situations
- **Level 3 (Innovation)**: Creative problem-solving scenarios

#### Interactive Quiz
- Create 3-4 multiple-choice questions
- Include immediate feedback on answers
- Show explanations for both correct and incorrect choices
- Vary question difficulty

### Step 6: Assemble the Complete Web Application

Combine all components into a single HTML file:
- Copy the template from `assets/learning-app-template.html`
- Insert your custom content sections
- Add JavaScript for interactivity
- Ensure all CSS is included inline or in `<style>` tags
- Test that the page works standalone (no external dependencies)

#### File Organization
- Create a single `.html` file for each physics topic
- Name files descriptively (e.g., `newton-laws.html`, `energy-conservation.html`)
- Include the topic in the `<title>` tag
- Add comments in the code explaining sections

## Physics Concept Templates

The skill includes ready-to-use templates in `references/physics-concepts.md` for:

### Mechanics
- Newton's Laws of Motion (3 concepts)
- Kinematics (velocity, acceleration)
- Work and Energy
- Momentum

### Energy
- Kinetic Energy
- Potential Energy
- Conservation of Energy
- Power

### Thermodynamics
- Temperature and Heat
- Heat Transfer
- Thermal Expansion

### Waves and Optics
- Sound Waves
- Light Reflection
- Light Refraction
- Wave Properties

### Electricity and Magnetism
- Basic Circuits
- Ohm's Law
- Magnetic Fields
- Electromagnetic Induction

For each concept, the reference includes:
- Recommended picture-book scenarios
- Core concept explanation
- Required interactive controls
- Extension activity ideas
- Quiz question templates

## Technical Implementation Guidelines

### Canvas Animation Best Practices
- Use `ctx.clearRect()` at the start of each frame
- Implement smooth transitions between states
- Add visual labels and annotations
- Include time controls (speed, pause, step-by-step)

### Responsive Design
- Use percentages and flexbox for layout
- Ensure controls work on touch devices
- Make text readable on mobile screens
- Provide appropriate touch targets for buttons and sliders

### Performance Optimization
- Limit animation frame rate when needed
- Use requestAnimationFrame efficiently
- Avoid unnecessary recalculations
- Cache frequently used values

### Accessibility
- Include alt text for visual elements
- Ensure sufficient color contrast
- Provide keyboard navigation for controls
- Use semantic HTML elements

## Example: Creating a Newton's Second Law Lesson

1. **Story**: "小明想推动一个大箱子..."
2. **Interactive Demo**: Sliders for force (F) and mass (m), display acceleration (a = F/m)
3. **Canvas Animation**: Show box moving with speed proportional to acceleration
4. **Explanation**: Define force, mass, acceleration; show formula F = ma
5. **Extensions**:
   - Why is it harder to push a heavier box?
   - How do rockets work in space?
   - What happens to a car when you press the gas pedal?
6. **Quiz**: Multiple choice questions about force-mass-acceleration relationships

## Testing Checklist

Before delivering the learning application:

- [ ] HTML file opens in browser without errors
- [ ] All interactive controls work properly
- [ ] Canvas animation runs smoothly
- [ ] Calculations are accurate and update in real-time
- [ ] Extension content is varied and appropriate
- [ ] Quiz questions have correct answers
- [ ] Page is responsive on different screen sizes
- [ ] Text is clear and easy to read
- [ ] Visuals are engaging and accurate
- [ ] No external dependencies required

## Resources

### assets/learning-app-template.html
Complete HTML/CSS/JavaScript template for physics learning applications. Includes:
- Responsive card-based layout
- Canvas animation framework
- Interactive control components
- Result display sections
- Extension activity cards
- Quiz components
- Navigation between sections

Use this template as a starting point for all physics learning applications. Customize the content sections while preserving the structure and styling.

### references/physics-concepts.md
Comprehensive reference for common physics concepts including:
- Teaching strategies for each concept
- Recommended story scenarios
- Interactive control requirements
- Extension activity ideas
- Quiz question templates

Reference this file when planning new physics topics to leverage existing knowledge and ensure consistency in teaching approach.
