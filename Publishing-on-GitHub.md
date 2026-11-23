# Publishing Repository Code and Wiki

**GitHub has two distinct Git repositories** for a project: the main code repository and, if enabled, its Wiki repository. Uploading Markdown files to the main repository does not automatically publish them as GitHub Wiki pages.

## Main source repository

1. Create an empty GitHub repository.
2. Open the project folder in PowerShell.
3. Make sure `.env` and other credentials are absent.
4. Commit and push from that folder:

```powershell
git init
git branch -M main
git remote add origin https://github.com/OWNER/REPO.git
git add .
git commit -m "Add MCP LangChain LangGraph stock demo and documentation"
git push -u origin main
```

If the remote already has commits, **do not force-push**; first pull/reconcile those changes or upload only the selected files.

## GitHub Wiki

1. Open the main repository in GitHub → **Settings → General → Features → Wikis** and enable it if necessary.
2. Open **Wiki** and save a first page named `Home` to initialize its Git repo.
3. Clone the Wiki repository, copy your `.md` pages into it, then commit and push:

```powershell
git clone https://github.com/OWNER/REPO.wiki.git
cd REPO.wiki
# copy the .md pages here
git add .
git commit -m "Update wiki pages"
git push
```

Wiki pages must be committed to this separate Wiki repository to appear under the Wiki tab; `.md` files in the main repository are not published as Wiki pages.

## Mermaid diagrams

- The Wiki pages already embed Mermaid fenced code blocks; GitHub renders them when supported.
- Mermaid diagrams must be written inside the `.md` pages; standalone `.mmd` files are not embedded automatically.

---

[← Wiki Home](Home) · [Source repository](../)
