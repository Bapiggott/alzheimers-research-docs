# Quick Start Guide

Get started with your research documentation repository in 5 minutes.

## Initial Setup

### 1. Clone or Initialize Repository
```bash
git init
# or
git clone [your-repo-url]
```

### 2. Review the Structure
Take a moment to explore the directories:
- `/papers/` - Academic papers you're reading or writing
- `/presentations/` - Conference talks and seminars
- `/notes/` - Research notes and ideas
- `/meetings/` - Meeting documentation
- `/literature-review/` - Paper summaries and reviews
- `/experiments/` - Lab work documentation
- `/weekly-logs/` - Progress tracking
- `/resources/` - Tools, databases, references
- `/templates/` - Document templates

### 3. Customize Resources
Edit `/resources/resources.md` to add:
- Your institution's database access
- Lab-specific tools
- Your reference manager setup
- Relevant conferences and deadlines

## Daily Workflow

### When Reading a Paper
```bash
# Copy the template
cp templates/paper-summary-template.md literature-review/paper-summaries/2026-02-02-Author-Topic.md

# Fill it out as you read
# Add to literature-review/index.md
```

### After a Meeting
```bash
# Copy the template
cp templates/meeting-notes-template.md meetings/2026-02-02-advisor-meeting.md

# Document discussion and action items
```

### When Running an Experiment
```bash
# Copy the template
cp templates/experiment-template.md experiments/results/EXP-2026-02-02-001-description.md

# Document protocol and results
```

### End of Week
```bash
# Copy the template
cp templates/weekly-log-template.md weekly-logs/2026-W05.md

# Summarize the week's progress
```

## Git Workflow

### Basic Commands
```bash
# Stage changes
git add .

# Commit with descriptive message
git commit -m "Add paper summary: Smith et al. 2026 on biomarkers"

# Push to remote
git push origin main
```

### Good Commit Messages
- "Add paper summary: [Author] on [topic]"
- "Update experiment results for [experiment name]"
- "Weekly log for week of [date]"
- "Add presentation slides from [conference]"

## Search and Navigation

### Finding Information
```bash
# Search for a topic
grep -r "amyloid" .

# Find papers by author
grep -r "Smith" literature-review/

# List recent weekly logs
ls -lt weekly-logs/

# Search for specific experiments
find experiments/ -name "*biomarker*"
```

### Using Tags
Add tags to your documents for easy searching:
```markdown
**Tags**: `#amyloid #biomarkers #clinical-trial`
```

Then search:
```bash
grep -r "#biomarker" .
```

## Tips for Success

### 1. Be Consistent
- Use the templates - they ensure consistency
- Follow naming conventions: `YYYY-MM-DD-description.md`
- Commit regularly with clear messages

### 2. Link Documents
Create connections between related content:
```markdown
See also: [Related experiment](../experiments/results/EXP-2026-01-15-001.md)
```

### 3. Weekly Reviews
- Every Friday, fill out a weekly log
- Review open action items
- Plan the following week

### 4. Monthly Maintenance
- Update the literature review index
- Archive completed projects
- Clean up outdated TODOs

### 5. Backup Strategy
- Push to GitHub regularly
- Keep important data files backed up separately
- Don't commit large binary files or sensitive data

## Customization

### Add New Templates
Create templates for recurring document types:
```bash
# Create custom template
nano templates/my-custom-template.md
```

### Modify Existing Templates
Templates are just markdown files - edit them to fit your needs.

### Create Shortcuts
Add aliases to your `.bashrc` or `.zshrc`:
```bash
alias newpaper="cp ~/path/templates/paper-summary-template.md literature-review/paper-summaries/"
alias newlog="cp ~/path/templates/weekly-log-template.md weekly-logs/"
```

## Getting Help

### Issues or Questions?
- Check README.md in each directory
- Review the templates for examples
- Open an issue in the repository

### Collaboration
If others join your research:
- Share the Quick Start Guide
- Explain your tagging system
- Review naming conventions together

---

**Next Steps**:
1. [ ] Customize `/resources/resources.md` with your tools and databases
2. [ ] Create your first weekly log
3. [ ] Start documenting your current work
4. [ ] Set up a git remote and push your changes

**Pro Tip**: Start small! Don't try to document everything at once. Begin with this week's activities and build the habit gradually.

---

*Last Updated: 2026-02-02*
