ASD HOSTING - Railway package

1. Upload this project to GitHub.
2. Railway -> New Project -> Deploy from GitHub Repo.
3. Select the repository.
4. Add a variable:
   SECRET_KEY = a-long-random-secret
5. Deploy.

Important:
- The app uses users.json and bots/ for data.
- Railway's normal filesystem is ephemeral. For persistent users/bot files, attach a Railway Volume and update the data paths to the volume mount path before production use.
- Do not expose or share users.json publicly. Change the existing admin/user passwords after deployment.
