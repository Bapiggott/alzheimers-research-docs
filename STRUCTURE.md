# Repository Structure

```
alzheimers-research-docs/
│
├── README.md                      # Main repository overview
├── QUICKSTART.md                  # Quick start guide for new users
├── CONTRIBUTING.md                # Maintenance and contribution guidelines
├── .gitignore                     # Git ignore rules
│
├── papers/                        # Academic papers
│   ├── README.md
│   ├── to-read/                   # Papers queued for reading
│   ├── published/                 # Your published work
│   ├── in-progress/               # Drafts and manuscripts in progress
│   └── reviews/                   # Paper reviews
│
├── presentations/                 # Presentations and talks
│   ├── README.md
│   ├── conferences/               # Conference presentations
│   ├── lab-meetings/              # Lab meeting slides
│   └── seminars/                  # Department seminars
│
├── notes/                         # Research notes
│   ├── ideas.md                   # Research ideas and brainstorming
│   └── milestones.md              # Major achievements tracking
│
├── meetings/                      # Meeting documentation
│   └── (Meeting notes go here)
│
├── literature-review/             # Literature review materials
│   ├── README.md
│   ├── index.md                   # Master index of all papers
│   ├── paper-summaries/           # Individual paper summaries
│   │   └── EXAMPLE-2024-03-Hansson-PlasmaBomarkers.md
│   └── topic-reviews/             # Comprehensive topic reviews
│
├── experiments/                   # Experiment documentation
│   ├── protocols/                 # Reusable experimental protocols
│   └── results/                   # Individual experiment documentation
│
├── weekly-logs/                   # Weekly progress tracking
│   └── (Weekly logs go here)
│
├── resources/                     # Resources and references
│   ├── datasets/                  # Dataset documentation
│   ├── tools/                     # Tool documentation
│   ├── references/                # Reference materials
│   └── resources.md               # Comprehensive resource list
│
└── templates/                     # Document templates
    ├── paper-summary-template.md
    ├── weekly-log-template.md
    ├── meeting-notes-template.md
    └── experiment-template.md
```

## Key Files

### Documentation
- **README.md**: Overview of the repository and its structure
- **QUICKSTART.md**: Get started in 5 minutes
- **CONTRIBUTING.md**: Guidelines for maintaining the repository

### Tracking Files
- **notes/ideas.md**: Capture research ideas and brainstorming
- **notes/milestones.md**: Track major achievements and goals
- **literature-review/index.md**: Master index of all papers reviewed

### Templates (in /templates/)
- **paper-summary-template.md**: For summarizing academic papers
- **weekly-log-template.md**: For end-of-week summaries
- **meeting-notes-template.md**: For any meeting or discussion
- **experiment-template.md**: For documenting lab experiments

### Example Content
- **literature-review/paper-summaries/EXAMPLE-2024-03-Hansson-PlasmaBomarkers.md**: 
  Example of a completed paper summary to show the format in action

## Quick Navigation

### To add content:
- New paper summary → Copy template to `literature-review/paper-summaries/`
- Weekly update → Copy template to `weekly-logs/`
- Meeting notes → Copy template to `meetings/`
- Experiment doc → Copy template to `experiments/results/`

### To find content:
- Search by topic: `grep -r "topic" .`
- Search by tag: `grep -r "#tag" .`
- List recent files: `ls -lt [directory]/`

## Total Counts

- Directories: 16
- Template files: 4
- Documentation files: 5
- Example files: 1
