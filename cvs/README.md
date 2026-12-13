# CV input folder

Put one or more CV files in this folder if you are not using the repository's preferred `Resume/` folder. The agent reads PDF, DOCX, TXT, Markdown and RTF files, extracts each candidate's name, email, experience and skills, and searches for jobs separately for each CV.

`Resume/` is preferred when it exists; otherwise this `cvs` folder is used. Set `CV_DIR` to use another folder. PDF extraction uses `pdftotext`; DOCX extraction uses `unzip`.

CV files are ignored by Git so they are not accidentally published. If the GitHub Actions workflow should use them, use a private repository and explicitly add the files, or run the agent locally with `CV_DIR`.
