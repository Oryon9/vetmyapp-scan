# VetMyApp scan

The scan that [VetMyApp](https://vetmyapp.com) runs in your own GitHub repository.

You don't copy this file. VetMyApp's Connect page gives you a short `.github/workflows/vetmyapp.yml` that calls this
workflow at a fixed commit. It runs on your own GitHub Actions minutes, reads your code there, and sends VetMyApp only
what it found: rule names, file paths, line numbers and package versions. Never your code, and never a key's value.

GitHub signs a token saying this workflow, at that commit, ran in your repository. That is how VetMyApp knows a report
came from a real scan, and only a proven scan can earn the "Checked by VetMyApp" badge.

A clean report means these checks found nothing on that date. It is not a guarantee: keep testing and reviewing your app.

Questions: appsup@oryon9.com
