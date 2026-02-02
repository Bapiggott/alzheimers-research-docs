# Literature Review

Organized summaries and notes from academic papers.

## Structure

- **paper-summaries/**: Individual paper summaries using the template
- **topic-reviews/**: Comprehensive reviews of specific topics
- **index.md**: Master index of all papers by topic and year

## Workflow

1. **Reading a Paper**:
   - Copy `/templates/paper-summary-template.md` 
   - Name it: `YYYY-MM-AuthorLastName-KeyTopic.md`
   - Fill out the template as you read
   - Save to `paper-summaries/`

2. **Organizing Papers**:
   - Add entry to `index.md` with relevant tags
   - Link related papers together
   - Update topic sections

3. **Creating Topic Reviews**:
   - When you've read 5-10 papers on a topic
   - Create a synthesis document in `topic-reviews/`
   - Compare findings across papers
   - Identify gaps and future directions

## Search Tips

Find papers by:
- **Topic**: `grep -r "amyloid" paper-summaries/`
- **Author**: `grep -r "Smith" paper-summaries/`
- **Year**: `ls paper-summaries/2024-*`
- **Tag**: `grep -r "#biomarker" paper-summaries/`

## Priority System

Mark papers in filenames:
- `URGENT-` prefix for critical reads
- `REVIEW-` prefix for review articles
- `CLASSIC-` prefix for seminal papers

## Related Sections

- Raw papers and PDFs: `/papers/`
- Research ideas inspired by reading: `/notes/ideas.md`
- Connections to your experiments: `/experiments/`
