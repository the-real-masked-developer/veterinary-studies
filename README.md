# Veterinary studies

Veterinary revision workspace organized by subject, then by colloquium or distinct assessment. Each colloquium usually corresponds to a ChatGPT project and retains its own curriculum and learning history. Original course files remain in their corresponding private projects.

## Subjects

| Subject | Colloquium index |
|---|---|
| Clinical Diagnosis | [Clinical Diagnosis](clinical-diagnosis/README.md) |
| Microbiology | [Microbiology](microbiology/README.md) |
| Pharmacy | [Pharmacy](pharmacy/README.md) |

## Resume or start a project

1. Read [AGENTS.md](AGENTS.md), then the subject's README.md and AGENTS.md.
2. Select the matching colloquium using the project title and course scope; ask if ambiguous.
3. Read its AGENTS.md, README.md and progress.json, then resume the saved block with the original project materials.
4. For a genuinely new assessment, create a new colloquium directory; retain existing assessments unchanged.

If an older project points to `<subject>/progress.json`, use the subject's README to locate its migrated colloquium. The former path is no longer an authoritative file.

## Layout

```text
veterinary-studies/
├── AGENTS.md
├── README.md
└── <subject>/
    ├── AGENTS.md
    ├── README.md
    ├── colloquium-01/
    │   ├── AGENTS.md
    │   ├── README.md
    │   ├── progress.json
    │   └── revision/
    │       └── <chapter>.md
    └── colloquium-02/
        └── ...
```

Unknown official numbers use a provisional `colloquium-unconfirmed-YYYY-MM-DD` directory, dated from the first recorded study session. Do not invent numbering. Revision directories are optional and created when useful; no empty placeholders.

Progress JSON is authoritative within each colloquium. Subject indexes contain links rather than duplicated scores or histories. No original course files or sensitive personal data should be uploaded to this public repository.
