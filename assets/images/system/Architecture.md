```mermaid
%%{init: {
  "theme": "base",
  "themeVariables": {
    "primaryColor": "#3a1a1a",
    "primaryTextColor": "#f5e6c8",
    "primaryBorderColor": "#c9a84c",
    "lineColor": "#8a7a5a",
    "secondaryColor": "#2a1010",
    "tertiaryColor": "#1a0808",
    "fontSize": "14px",
    "fontFamily": "Segoe UI, sans-serif"
  }
}%%
flowchart LR
    subgraph Vault["Obsidian vault"]
        SQLite["SQLite (personal DB)"]
        MD["Markdown (notes, tasks, docs)"]
        CSV["CSV (tabular exports)"]
        Media["Media (photos, audio, video)"]
        Scripts["Scripts (Python)"]
    end
    Phone["Phone"]
    Backups["Backups (3-2-1)"]
    Vault <-->|Syncthing| Phone
    Vault --> Backups
```