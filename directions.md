# Software-Agnostic Conversion Task

## Project Overview

Converting the **digitalarts_adv** course content from Paintstorm Studio-specific to software-agnostic/universal digital art training.

## Directory Structure

- **Working Directory**: `\\wsl$\Ubuntu\home\practicalace\projects\digitalarts_int`
- **Reference Directory**: `\\wsl$\Ubuntu\home\practicalace\projects\digitalarts` (completed software-agnostic version to match)

## Task Description

Edit existing HTML files to remove software-specific references (primarily "Paintstorm Studio") and make content applicable to all digital painting software. This is NOT about writing new files, but EDITING existing ones.

## Workflow Rules

1. **Always confirm before editing each file** - Get user approval before proceeding to next file
2. **Edit, don't create** - Modify existing files only
3. **Focus on HTML content only** - Skip CSS and JavaScript files
4. **Work systematically** - Complete one file fully before moving to next

## Conversion Guidelines

### What to Change:

1. **Software Names**: Replace "Paintstorm Studio" with generic terms like:

   - "your digital painting software"
   - "digital art application"
   - "painting program"
   - Just remove the specific reference entirely

2. **Meta Tags & Titles**: Update to be software-independent

   - Change descriptions from Paintstorm-specific to universal
   - Update keywords to remove software names
   - Make titles generic

3. **Navigation & Branding**: Update logos, headers, and navigation text

   - "Paintstorm Studio Advanced" → "Advanced Digital Artistry"
   - Similar patterns throughout

4. **External Links**: Remove software-specific external links

   - Paintstorm website links
   - Paintstorm forum links
   - Software-specific tutorial links

5. **Prerequisites**: Remove references to specific prerequisite courses

   - Make requirements skill-based, not software-based

6. **Content**: Make technical instructions software-agnostic
   - Focus on concepts that work across all software
   - Use generic interface terms
   - Emphasize universal principles

### What to Keep:

- Overall structure and layout
- Educational content and concepts
- Navigation structure
- Styling and design
- Keep "Keep on keeping on!" tagline (it's motivational, not software-specific)

## Reference Patterns

Look at `digitalarts/index.html` for examples of properly converted content:

- Generic terminology
- Software-independent descriptions
- Universal approach to teaching

## Files to Convert

all html files in root

### Priority Edits for Each File

**Focus on these key changes (skip footer for now due to file length):**

1. Update meta tags and title
2. Change navigation logo to "Advanced Digital Artistry"
3. Remove the intermediate course link
4. Review content for any software-specific references

### Remaining Main Files

all

## Common Edits Pattern

### Meta Tags Section:

```html
<!-- OLD -->
<meta name="description" content="Advanced Paintstorm Studio Course..." />
<title>Paintstorm Studio Advanced Course</title>

<!-- NEW -->
<meta
  name="description"
  content="Advanced Digital Artistry Course... Software-independent..."
/>
<title>Advanced Digital Artistry - Professional Master Course</title>
```

### Navigation:

```html
<!-- OLD -->
<a href="index.html" class="nav-logo">🎨 Paintstorm Studio - Advanced</a>

<!-- NEW -->
<a href="index.html" class="nav-logo">🎨 Advanced Digital Artistry</a>
```

### Footer:

```html
<!-- OLD -->
<p>&copy; 2024 Paintstorm Studio Advanced Course.</p>
<li><a href="https://www.paintstormstudio.com/">Paintstorm Studio</a></li>

<!-- NEW -->
<p>
  &copy; 2024 Advanced Digital Artistry Course... for aspiring professional
  artists.
</p>
<li><a href="#faq">FAQ</a></li>
```

### Content Body:

Look for phrases like:

- "In Paintstorm Studio..." → "In your digital painting software..."
- "Paintstorm's brush engine..." → "Advanced brush systems..."
- "Open Paintstorm and..." → "Open your painting application and..."

## Progress Tracking

### Conversion Status

#### ✅ Completed Files (8/23 = 34.8%):
1. **index.html** - Main course homepage
2. **custom_brush_creation.html** - Module 1.1
3. **specialized_brush_techniques.html** - Module 1.2
4. **brush_efficiency_workflows.html** - Module 1.3
5. **color_theory_deep_dive.html** - Module 2.1
6. **complex_lighting_scenarios.html** - Module 2.2
7. **material_rendering.html** - Module 2.3
8. **advanced_composition.html** - Module 3.1

#### 📋 Remaining HTML Files to Convert (15 files):

**Module 3: Composition & Storytelling** (2 remaining)
- [ ] visual_storytelling.html (Module 3.2) - NEXT FILE
- [ ] perspective_mastery.html (Module 3.3)

**Module 4: Digital Painting Techniques** (3 files)
- [ ] photo_integration.html (Module 4.1)
- [ ] matte_painting_basics.html (Module 4.2)
- [ ] speed_painting.html (Module 4.3)

**Module 5: Character Art** (3 files)
- [ ] character_design.html (Module 5.1)
- [ ] facial_features.html (Module 5.2)
- [ ] character_poses.html (Module 5.3)

**Module 6: Professional Workflows** (3 files)
- [ ] non_destructive_workflows.html (Module 6.1)
- [ ] client_work_preparation.html (Module 6.2)
- [ ] style_development.html (Module 6.3)

**Module 7: Specialized Techniques** (3 files)
- [ ] effects_atmosphere.html (Module 7.1)
- [ ] texture_detail.html (Module 7.2)
- [ ] mixed_media_digital.html (Module 7.3)

**Total Progress: 8/23 files completed (34.8%)**

### Completed Modules:
✅ **Module 1: Advanced Brush Mastery** (3/3 lessons complete)
✅ **Module 2: Advanced Color & Lighting** (3/3 lessons complete)

### In Progress:
🔄 **Module 3: Composition & Storytelling** (1/3 lessons complete)

### Conversion Notes
- All conversions follow the same pattern: meta tags, title, navigation, content references, footer
- Main focus: Remove "Paintstorm Studio" and replace with generic digital painting terms
- Secondary focus: Update any software-specific interface instructions to be universal
- Each file conversion uses approximately 1,000-2,000 tokens
- Session token limit: 190,000 tokens total

## Next Steps

1. Continue with main lesson files
2. Apply same conversion patterns used in index.html
3. Confirm with user before each file edit
4. After main files: tackle the part files in `/parts` directory

## Notes

- User confirmed to proceed with systematic editing
- Original content is from a Paintstorm Advanced course
- Goal is to make universally applicable across Krita, Photoshop, Procreate, Painter, etc.
- Focus on teaching principles that transcend specific software
