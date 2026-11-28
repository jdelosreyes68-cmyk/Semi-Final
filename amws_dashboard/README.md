# Agusan Marsh Conservation Analytics

A Streamlit dashboard for survey-driven analysis of conservation awareness, community behavior, K-Means behavioral segmentation, Q31 participation classification, Spearman associations, Random Forest importance, and cluster-informed conservation program planning.

## Included files
- `app.py`: dashboard and analysis workflow
- `theme.css`: custom responsive visual theme
- `requirements.txt`: runtime dependencies
- `utils/__init__.py`: helper package scaffold
- `DEPLOYMENT.md`: deployment checklist

## Run locally
```bash
pip install -r requirements.txt
streamlit run app.py
```

Upload the survey workbook or CSV from the sidebar. Results are not displayed before data upload. Verify question-header detection and analysis choices before using results in research reporting.
