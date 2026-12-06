# github-portfolio

This repository hosts the manual Pages workflow for the portfolio. The workflow builds a reviewed commit from the private source repository, tests it, and uploads only the generated `dist/` directory as a Pages artifact.

## Review a build

1. Commit and push the version you want to review to the private source repository. Copy its full commit SHA.
2. For the first run, create a dedicated SSH key pair. Add the public key as a read-only deploy key on the source repository. Store the private key as the Actions secret `PORTFOLIO_SOURCE_KEY` in this repository.
3. Open **Actions → Portfolio Pages → Run workflow** on `main`. Enter the SHA and leave **Publish the reviewed build to Pages** unchecked.
4. Download the `github-pages` artifact from the completed run to inspect the static site.

## Publish after approval

Set **Settings → Pages → Source** to **GitHub Actions** when ready. Run the workflow again with the same reviewed source SHA and select the publish option. The intended site address is `https://jknggg.github.io/github-portfolio/`.
