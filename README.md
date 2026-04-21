Kachow

# Arete & Co. — Client Sandbox

> A shared workspace for Arete clients to explore, experiment, and exchange code in a structured environment.

## What This Is

This is a private sandbox repository managed by **Arete & Co.** It’s a working space — not a production environment. Use it to share code samples, prototype ideas, reference implementations, and collaborate on technical concepts during your engagement.

-----

## Who Has Access

Access is granted on a per-client basis. If you’re here, you’ve been invited. Do not share this repository link or your credentials externally.

-----

## Folder Structure

```
/
├── clients/
│   └── [your-project-name]/     # Your personal sandbox space
│       ├── README.md             # Brief description of what's in your folder
│       └── ...                   # Your samples, prototypes, experiments
│
├── shared/                       # Cross-client reference code (reviewed by Arete)
│   └── ...
│
├── templates/                    # Starter files and boilerplate
│   └── ...
│
└── README.md                     # This file
```

> **Naming convention:** Use lowercase, hyphenated folder names that match your project name. Example: `clients/faithful-nanny/`

-----

## How to Get Started

### Clone the repo

```bash
git clone <repo-url>
cd arete-sandbox
```

### Add your work

1. Navigate to `clients/[your-project-name]/`
1. Create a brief `README.md` in your folder explaining what you’re working on
1. Add your files, then commit and push

```bash
git checkout -b [your-project-name]/[short-description]
git add .
git commit -m "[your-project-name]: add initial sample"
git push origin [your-project-name]/[short-description]
```

-----

## Ground Rules

- **No secrets.** Never commit API keys, `.env` files, tokens, or credentials — even test ones.
- **Label your work.** Use comments and a folder-level `README.md` so others (and future you) know what they’re looking at.
- **Keep it focused.** This isn’t a dumping ground. If it’s here, it should serve the project.
- **Shared folder = reviewed only.** Content in `/shared/` is added by Arete after review. Open a discussion or reach out directly if you’d like something elevated there.
- **Don’t touch other client folders** unless explicitly collaborating.

-----

## Branch Naming

|Pattern                    |Use                         |
|---------------------------|----------------------------|
|`[project]/feature-name`   |New sample or feature       |
|`[project]/fix-description`|Bug fix or correction       |
|`[project]/experiment-name`|Exploratory / throwaway work|

-----

## Questions or Issues

Reach out directly:

**Ashley Crockett**
Arete & Co.
[aretebuilds.com](https://aretebuilds.com)

-----

*Excellence isn’t accidental.*Sandbox Repo
