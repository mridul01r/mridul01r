# MRIDUL.EXE GitHub Profile — Setup

## 1. Create the profile repository
Create a **public** GitHub repository named exactly `mridul01r` (your GitHub username). Enable "Add a README" if creating it from the GitHub UI.

## 2. Upload these files
Upload `README.md` and the entire `assets/` folder to the root of that repository, preserving the folder structure:

```text
mridul01r/
├── README.md
└── assets/
    ├── mridul-header.svg
    ├── mridul-boot.gif
    ├── capability-scan.gif
    ├── engineering-map.svg
    ├── project-1.svg
    ├── project-2.svg
    └── project-3.svg
```

Commit to the `main` branch. The images are referenced with relative paths, so they will render from the repository.

## 3. Verify repository links
The README uses these repository URLs from the resume:
- `TrustKhata`: https://github.com/mridul01r/TrustKhata
- `MenuFlow`: https://github.com/mridul01r/menuflow-
- Third project: currently links to your repositories page because the exact repository URL was not specified.

If any repository is private, readers will not be able to inspect it. Make it public or replace the link with a public demo.

## 4. Optional: contribution snake
The README does not depend on the snake animation. If you want it, add a separate GitHub Actions workflow and enable read/write workflow permissions. The snake can take a few minutes to generate on its first run.

## Notes
- GitHub sanitizes README HTML and does not allow arbitrary JavaScript or custom CSS. The animated GIFs are the reliable animation layer; SVGs are custom static visual assets.
- GitHub statistics and streak images come from third-party services and may occasionally be unavailable or rate-limited.
- Check the profile in both GitHub light and dark mode. This design is optimized for dark mode.
- Skills are represented conservatively: Docker is hands-on image creation; System Design and Microservices are conceptual knowledge; CI/CD is currently being explored.
