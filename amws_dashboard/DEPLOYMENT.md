# Deployment checklist

1. Extract the ZIP archive.
2. Commit the complete `amws_dashboard` folder to your GitHub repository (not just `app.py`).
3. On Streamlit Community Cloud, select the repository, branch, and `amws_dashboard/app.py` as the app entry point (or root `app.py` if you place the folder contents at repository root).
4. Ensure `theme.css`, `utils/`, `requirements.txt`, and `README.md` are included alongside `app.py`.
5. Launch and upload your actual survey workbook. Confirm that detected survey questions match the workbook before interpreting results.

The CSS theme is intentionally local, so it does not require an external stylesheet download.
