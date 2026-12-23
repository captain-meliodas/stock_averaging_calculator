# Stock Averaging Calculator (Android APK via GitHub Actions)

This project wraps the offline **Stock Averaging Calculator** in a lightweight Android WebView app and includes a GitHub Actions workflow that compiles the `.apk` automatically.

## How to Build Your APK (No PC Setup Required)

1. Create a new repository on [GitHub](https://github.com/new) (public or private).
2. Extract this `.zip` file on your phone or computer.
3. Upload all files and folders (including the hidden `.github/workflows/build.yml` folder) to the root of your repository.
   - **Tip:** If uploading via the GitHub web UI and it hides dotfiles like `.github`, click **Add file -> Create new file**, type `.github/workflows/build.yml`, and paste the contents of `build.yml`.
4. Open the **Actions** tab in your GitHub repository.
5. Wait ~2 minutes for **Build Android APK** to finish (green checkmark).
6. Click the completed workflow run and download **StockAveragingCalculator-APK** under **Artifacts**.
7. Unzip the downloaded artifact and install `app-debug.apk` on your Android phone (enable *Install unknown apps* if prompted).
