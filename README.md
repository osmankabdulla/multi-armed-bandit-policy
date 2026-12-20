# Learning a Multi-Armed Bandit Policy

Epsilon-greedy policy for continuous rewards, exploration–exploitation and estimated regret.

## Approach
- Inspected reward distributions from course simulator.
- Implemented epsilon-greedy selection with seeded experiments.
- Compared estimated regret with reference strategies.

## Recorded results
- Recorded 1,000-action estimated regret 61.56 for implemented policy versus 667.38 for uniform selection.

## Limitations
One simulated environment and seed; estimates use observed arm means, not universal regret bounds. Course-provided simulator retained subject to permission.

## Files and reproduction
- [.gitignore](.gitignore)
- [README.md](README.md)
- [bandit.ipynb](bandit.ipynb)
- [requirements.txt](requirements.txt)

Install dependencies into an isolated Python environment:

    python -m pip install -r requirements.txt
    python -m pip install jupyterlab
    jupyter lab


Course-provided BanditProblem simulator remains in notebook; confirm publication permission.

## Provenance and disclosure
Boston University M.S. Data Science coursework. Portfolio presentation reorganized with AI assistance; original implementation and recorded analysis retained where available. Notebook-specific AI-use acknowledgments are preserved where present. Results checked against saved artifacts; notebooks not rerun end-to-end. Confirm sharing rights for coursework, course starter code, team work, and data before public distribution.

### Original course references

- https://github.com/bu-cds-dx704/dx704-project-03
- https://github.com/bu-cds-omds/dx601-examples
- https://github.com/bu-cds-omds/dx602-examples
- https://github.com/bu-cds-omds/dx603-examples
- https://github.com/bu-cds-omds/dx704-examples
