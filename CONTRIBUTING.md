# Development workflow

- `main`: stable production code.
- `develop`: integration and testing.
- `feature/<name>`: branch from develop for new functionality.
- `fix/<name>`: branch from develop for bug fixes.

Open pull requests into develop, test changes, then open a release pull request into main. Avoid force pushes and keep commits focused. Use prefixes `feat:`, `fix:`, `docs:`, `style:`, `refactor:`, `chore:`.

Never commit credentials, private prospect data, trade screenshots or personal backups. The current website lives in `mvp-hq/`; open its index.html locally to test.
