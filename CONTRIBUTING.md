# Contributing & Maintenance Guide

Guidelines for keeping your research documentation organized and useful.

## Documentation Principles

### 1. **Write for Future You**
Document as if you won't remember the context in 6 months. Include:
- Why you made decisions
- What alternatives you considered
- What didn't work and why

### 2. **Be Specific**
Avoid vague statements like "interesting finding." Instead:
- "P-tau217 showed 92% specificity, higher than expected"
- "Protocol failed due to buffer pH issue - adjusted to 7.4"

### 3. **Link Related Content**
Create a web of connections:
```markdown
Related to: [experiment 123](../experiments/EXP-2026-01-15.md)
Inspired by: [Smith et al. paper](../literature-review/paper-summaries/2024-01-Smith.md)
```

### 4. **Use Consistent Formatting**
- Dates: YYYY-MM-DD
- Times: 24-hour format (14:30, not 2:30 PM)
- Units: Use standard scientific notation
- References: Author et al., Year

## File Organization

### Naming Conventions

#### Documents
```
YYYY-MM-DD-descriptive-name.md
2026-02-02-advisor-meeting.md
2024-03-15-amyloid-pet-analysis.md
```

#### Experiments
```
EXP-YYYY-MM-DD-###-description.md
EXP-2026-02-02-001-western-blot.md
```

#### Papers
```
YYYY-MM-AuthorLastName-KeyTopic.md
2024-01-Smith-BetaAmyloid.md
```

### Directory Structure Rules

1. **papers/**: Only reference papers (yours and others)
2. **literature-review/**: Your summaries and notes on papers
3. **experiments/protocols/**: Reusable protocols
4. **experiments/results/**: Individual experiment documentation
5. **notes/**: Freeform thinking and brainstorming

## Template Usage

### When to Create New Templates

Create a template when you:
- Do something repeatedly (>3 times)
- Need consistency across similar documents
- Want to ensure you don't forget important sections

### How to Create a Template

1. Create file in `/templates/`
2. Name it descriptively: `[type]-template.md`
3. Include:
   - All necessary sections with clear headers
   - Placeholder text in [brackets]
   - Instructions in comments if needed
4. Document it in this guide

### Existing Templates

| Template | Use Case | Location |
|----------|----------|----------|
| paper-summary-template | Summarizing academic papers | `/templates/` |
| weekly-log-template | End-of-week summaries | `/templates/` |
| meeting-notes-template | Any meeting or discussion | `/templates/` |
| experiment-template | Lab experiments | `/templates/` |

## Tagging System

### Why Tags Matter
Tags make your repository searchable beyond basic text search.

### Tag Categories

**Research Areas**:
- `#amyloid` `#tau` `#neuroinflammation` `#genetics`

**Methods**:
- `#western-blot` `#elisa` `#microscopy` `#pcr` `#sequencing`

**Document Types**:
- `#experiment` `#meeting` `#presentation` `#paper-summary`

**Models/Systems**:
- `#mouse-model` `#cell-culture` `#human-subjects` `#clinical-data`

**Status**:
- `#in-progress` `#completed` `#on-hold` `#priority`

### How to Tag

Add tags at the bottom of documents:
```markdown
**Tags**: `#amyloid #biomarkers #elisa #in-progress`
```

### Searching by Tag
```bash
# Find all biomarker-related content
grep -r "#biomarker" .

# Find all in-progress experiments
grep -r "#in-progress" experiments/
```

## Maintenance Schedule

### Daily
- [ ] Commit changes with clear messages
- [ ] Update action items from meetings

### Weekly
- [ ] Complete weekly log using template
- [ ] Review and close completed action items
- [ ] Update experiment documentation

### Monthly
- [ ] Update literature review index
- [ ] Review and archive completed projects
- [ ] Clean up old TODO items
- [ ] Update milestones.md

### Quarterly
- [ ] Review tagging system effectiveness
- [ ] Archive old experiments/projects
- [ ] Update resources.md with new tools
- [ ] Evaluate if new templates are needed

## Git Best Practices

### Commit Frequency
Commit when you've completed a logical unit of work:
- ✅ After finishing a paper summary
- ✅ At end of day with daily notes
- ✅ After updating experiment results
- ❌ After every sentence
- ❌ Once per month with huge changes

### Commit Message Format

**Good Examples**:
```
Add paper summary: Hansson 2022 on plasma biomarkers
Update weekly log for 2026-W05
Document experiment EXP-2026-02-02-001 western blot results
Add meeting notes from advisor meeting
```

**Bad Examples**:
```
Update
Fixed stuff
Added things
Commit
```

### Branch Strategy (Optional)

For collaborative work or major reorganizations:
```bash
# Create feature branch
git checkout -b literature-review-reorganization

# Make changes
# Commit changes

# Merge back to main
git checkout main
git merge literature-review-reorganization
```

## Quality Control

### Before Committing

1. **Check for sensitive information**
   - No patient identifiers
   - No passwords or API keys
   - No unpublished proprietary data

2. **Verify file locations**
   - Is it in the right directory?
   - Does it follow naming conventions?
   - Are links to other files correct?

3. **Review completeness**
   - Are all sections filled out?
   - Did you add tags?
   - Did you link related content?

### Periodic Reviews

Every month, spend 30 minutes:
- Reading random old entries
- Checking for broken links
- Ensuring consistency
- Identifying gaps

## Troubleshooting

### "I can't find something I documented"

1. Try grep search: `grep -r "search term" .`
2. Check git history: `git log --all --grep="search term"`
3. Search by date: `find . -name "*2026-01*"`
4. Check tags: `grep -r "#relevant-tag" .`

### "My commits are too large"

Break them down:
```bash
# Stage specific files
git add literature-review/paper-summaries/new-paper.md
git commit -m "Add paper summary: Author 2026"

git add experiments/results/new-experiment.md
git commit -m "Document experiment results"
```

### "I need to reorganize everything"

1. Create a new branch
2. Make changes gradually
3. Update README files as you go
4. Test that searches still work
5. Merge when satisfied

## Collaboration Guidelines

### If Working with Others

1. **Establish conventions early**
   - Review this guide together
   - Agree on any modifications
   - Set up regular syncs

2. **Use branches for major work**
   - Avoid merge conflicts
   - Review each other's work
   - Discuss controversial changes

3. **Communication**
   - Use issues for questions
   - Tag people in relevant commits
   - Hold regular documentation reviews

### Sharing Specific Content

To share a paper summary or experiment:
```bash
# Create a clean export
git archive --format=zip HEAD:literature-review/paper-summaries/ > papers-export.zip
```

## Backing Up

### What to Backup Separately

While Git tracks your markdown files, separately backup:
- Large data files (listed in .gitignore)
- Raw images and figures
- PDFs of papers
- Presentation slides

### Backup Strategy

1. **Git remote**: GitHub/GitLab (automatic for markdown)
2. **University storage**: Large data files
3. **Cloud backup**: Full repository clone
4. **Local backup**: External drive (monthly)

## Getting Help

### Resources
- [Markdown Guide](https://www.markdownguide.org/)
- [Git Documentation](https://git-scm.com/doc)
- Your lab's documentation standards

### When to Ask for Help
- Before committing sensitive data
- When reorganizing major sections
- If git history gets messy
- When collaboration questions arise

---

**Remember**: Perfect is the enemy of good. Better to document something imperfectly than not at all. You can always refine it later!

---

*Last Updated: 2026-02-02*
