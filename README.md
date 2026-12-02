# Rescue Raptors — Central Repository

**NIDAR 2026 | RescueSwarm | Shah & Anchor Kutchhi Engineering College**



This repository is the central workspace for all departments. Every team member is responsible for uploading and regularly updating their respective work.

## 1. What to Upload and Where

| Folder           | Files to upload                                                                         |
| ---------------- | --------------------------------------------------------------------------------------- |
| `Frame/`         | CAD models, frame designs, dimensions, calculations, simulations and testing reports    |
| `Software/`      | Source code, custom QGC, dashboard, computer vision, scripts and software documentation |
| `Electronics/`   | Circuit diagrams, wiring diagrams, component lists, datasheets and testing results      |
| `Mechanism/`     | Mechanical designs, CAD models, prototype details, calculations and testing reports     |
| `Documentation/` | Technical reports, presentations, competition documents, photos and meeting notes       |
| `Integration/`   | System architecture, integration testing and flight test reports                        |

Always upload files inside the appropriate departmental subfolder.

## 2. How to Upload Your Work

All files must be uploaded directly to the `main` branch. There is no need to create separate branches or pull requests.

### Method 1 — Using the GitHub Website

1. Open the GitHub repository.
2. Navigate to your respective department folder.
3. Click **Add file → Upload files**.
4. Select or drag and drop your files.
5. Write a meaningful commit message describing your changes.
6. Select **Commit directly to the main branch**.
7. Click **Commit changes**.

### Method 2 — Using Git Commands

Clone the repository (only required the first time):
```
git clone <repository-url>
```

Open the repository folder and pull the latest changes before making any updates:
```
git pull origin main
```

Add or update files in your respective departmental folder.
```
git add .
git commit -m "Description of work completed"
git push origin main
```

## 3. Commit Message Examples

Use clear and descriptive commit messages.

- `Frame: Updated AURA CAD design`
- `Software: Added custom QGC source code`
- `Electronics: Updated wiring diagram`
- `Mechanism: Added prototype design`
- `Documentation: Updated technical report`



## 4. Repository Rules

- Upload all files directly to the `main` branch.
- Always pull the latest changes before modifying files locally.
- Upload files only to the appropriate departmental folders.
- Do not modify or delete another member's work without informing them.
- Use meaningful file names and commit messages.
- Upload editable source files wherever possible.
- Update existing files instead of creating unnecessary duplicates.
- Do not upload passwords, API keys, temporary files or unnecessary build files.
- Use Git LFS or approved external storage for large files.
- Verify your files before uploading.
- Keep your departmental documentation and progress updated regularly.

**Every team member is responsible for keeping their work organised, documented and up to date.**


