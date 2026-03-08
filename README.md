# Student Mental Health Analysis

Analysis of mental health outcomes for international vs domestic students at a Japanese university.

## Overview

This project analyzes survey data from 268 students (2018) to investigate depression rates, social connectedness, and acculturative stress factors affecting international versus domestic students.

## Key Findings

- International students show significantly higher depression scores than domestic students
- Social connectedness is inversely correlated with depression
- Acculturative stress is a unique predictor of depression for international students
- Initial adaptation period is most challenging for mental health  

## Tech Stack

- SQL (PostgreSQL) - data querying and aggregation
- Python - analysis and visualization
  - Pandas
  - Matplotlib
  - Seaborn
- Jupyter Notebook

## Setup

```bash
git clone https://github.com/yourusername/student-mental-health-analysis.git
cd student-mental-health-analysis
pip install pandas matplotlib seaborn jupyter
jupyter notebook notebook.ipynb
```

## Data

Dataset: 268 international and domestic students

| Variable | Description |
|----------|-------------|
| `inter_dom` | Student type (International/Domestic) |
| `todep` | Depression score (PHQ-9, 0-27) |
| `tosc` | Social connectedness (SCS) |
| `toas` | Acculturative stress (ASISS) |
| `stay` | Length of stay (years) |
| `age` | Student age |
| `academic` | Academic level |

## Recommendations

- Enhanced social integration programs
- Culturally-sensitive mental health support
- Acculturative stress management workshops
- Regular check-ins during first year
- Peer mentorship programs

## References

- Japanese international university mental health survey (2018)
- PHQ-9: Patient Health Questionnaire
- SCS: Social Connectedness Scale
- ASISS: Acculturative Stress Index for International Students

## License

MIT License - Educational and portfolio use.
