# Bridgewatch uv security demo

This manifest-only fixture demonstrates dependency scanning. The `main`
branch pins FastAPI `0.109.0` in `pyproject.toml` and `uv.lock`.
The `connect-first` branch pins FastAPI `0.168.1`, the latest version when
the demo was prepared. Keep the repository as a fixture and avoid deploying
it as an application.

## Connect it to Bridgewatch

1. Create an empty GitHub repository. From the demo checkout, add it as
   `origin` and push the clean starting commit to GitHub's `main`.

   ```sh
   git remote add origin https://github.com/YOUR-USERNAME/bridgewatch-uv-security-demo.git
   git push origin connect-first:main
   ```

2. On [Bridgewatch Repositories](https://bridgewatch.dev/#/repositories), use
   **Connect a repository** and grant the Bridgewatch GitHub App access to the
   demo repository. Wait for the `fastapi` integration to appear. Starting
   with the current release avoids the normal onboarding upgrade review.
3. Push the demo commit. The existing subscription will pick up the changed pin.

   ```sh
   git push origin main
   ```

4. Open [Security findings](https://bridgewatch.dev/#/security), select the demo
   repository, and look for CVE-2024-24762. OSV lists the FastAPI finding as
   High and names `0.109.1` as the patched version.
   [OSV advisory](https://osv.dev/vulnerability/PYSEC-2024-38)

## Show the draft

Use a Bridgewatch deployment with security drafts enabled. Once a successful
scan queues the finding, the next eligible hourly agent run can open a draft
that changes the FastAPI pin and regenerates `uv.lock`. The patch upgrade
uses zero Gemini calls. Open the draft from Security findings and compare the
two files in **Files changed**. The original pin stays on the default branch
until you merge a fix.

The scanner also checks transitive dependencies. Any findings for Starlette
can remain visible because Starlette is outside the PR agent's package list.
