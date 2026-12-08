# ReuseLaTeX

ReuseLaTeX is a LaTeX scaffold for writing a paper. Use this GitHub template to
create a separate repository for your paper, then make that repository private
to keep your drafts and collaboration restricted to the people you choose.

## Create your private paper repository

1. Open the [ReuseLaTeX repository on GitHub](https://github.com/artempolyvyanyy/ReuseLaTeX) and sign in.
2. Select **Use this template**, then **Create a new repository**.
3. Choose the owner for the new repository and enter a repository name (and,
   optionally, a description).
4. Under **Choose visibility**, select **Private**.
5. Select **Create repository**. GitHub creates your paper repository with a
   copy of the template files. It does not copy ReuseLaTeX's commit history.
6. To work on your computer, use the new repository's **Code** button to copy
   its URL, then clone it:

   ```sh
   git clone https://github.com/OWNER/REPOSITORY.git
   cd REPOSITORY
   ```

   Replace `OWNER` and `REPOSITORY` with the owner and repository name you
   chose. You can now edit, commit, and push your paper without changing the
   ReuseLaTeX template.

## Personalize the paper

Review and update the scaffold's example content and author information:

- `main.reuse.tex` selects the paper layout and includes the paper sections.
- `core.constants.tex` contains example author names, emails, and ORCIDs.
- `core.config.tex` contains the title, author, affiliation, keywords, and
  settings for todos, tracked changes, and blinding.
- `abstract.tex`, `tex/`, `bibliography.bib`, `fig/`, and `data/` hold paper
  content and supporting files; replace or remove examples as appropriate.

A private repository is visible to people and services you grant access to.
Review the files you add, including drafts and data, before pushing them.
