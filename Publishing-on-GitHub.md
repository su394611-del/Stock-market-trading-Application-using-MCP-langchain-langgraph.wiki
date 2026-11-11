# Publishing Repository Code and Wiki

**GitHub has two distinct Git repositories** for a project: the main code repository and, if enabled, its Wiki repository. Uploading Markdown files to the main repository does not automatically publish them as GitHub Wiki pages.

## Main source repository

1. Create an empty GitHub repository.
2. Extract the complete repository ZIP and open the extracted `Stock-Market-Trading-MCP-LangChain-LangGraph` folder.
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
3. Run the included, confirmation-gated helper:

```powershell
.\scripts\publish-wiki.ps1 -Owner OWNER -Repository REPO
```

Or clone `https://github.com/OWNER/REPO.wiki.git`, copy the contents of the `wiki` folder into it, commit and push.

The `wiki/` files are mirrored in the complete ZIP for convenience, but they need to be committed to the separate Wiki Git repository to appear under the Wiki tab.

## Mermaid diagrams

- The Wiki pages already embed Mermaid fenced code blocks; GitHub renders them when supported.
- Editable standalone `.mmd` sources are under `docs/mermaid/`.
- Do not upload the `.mmd` files alone and expect the Wiki to automatically embed them; the `.md` pages provide the rendered views.

---

[← Wiki Home](Home) · [Source repository](../)
