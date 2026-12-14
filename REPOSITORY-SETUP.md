# GitHub repository setup

Suggested public repository name:

`multi-vendor-ecommerce-case-study`

Suggested description:

`An anonymized Laravel + Vue.js multi-vendor e-commerce portfolio case study, featuring administration-panel screenshots and technical documentation.`

Keep this repository public for portfolio visibility. It contains documentation and selected redacted screenshots only.

When the application source is supplied, create a separate private repository for the source code. Do not add the private source to this public case-study repository, and do not change this showcase repository to private unless you intentionally want to hide it from recruiters.

Example PowerShell commands after creating the empty public repository on GitHub:

```powershell
cd path\to\multi-vendor-ecommerce-case-study
git init
git add .
git commit -m "Add anonymized multi-vendor e-commerce case study"
git branch -M main
git remote add origin https://github.com/SamaeeGhader/multi-vendor-ecommerce-case-study.git
git push -u origin main
```

For the future source repository, create a separate private repository in GitHub and push the source there only after removing secrets, `.env` files, credentials, production data, database dumps, and customer exports.
