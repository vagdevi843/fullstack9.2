# fullstack9.2
name: CI/CD Pipeline

on:
  push:
    branches: 
      - main
  pull_request:
    branches:
      - main

jobs:
  # ===============================
  # 1️⃣ CI — Continuous Integration
  # ===============================
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      # Step 1: Checkout the code
      - name: Checkout repository
        uses: actions/checkout@v4

      # Step 2: Setup Node.js environment
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 18

      # Step 3: Install dependencies
      - name: Install dependencies
        run: npm ci

      # Step 4: Run tests
      - name: Run tests
        run: npm test --if-present

      # Step 5: Build app (React or Node build)
      - name: Build project
        run: npm run build --if-present

      # Step 6: Upload build artifact (for deployment)
      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: build
          path: |
            build
            dist
            .next

  # ===============================
  # 2️⃣ CD — Continuous Deployment
  # ===============================
  deploy:
    runs-on: ubuntu-latest
    needs: build-and-test  # run only if tests pass
    if: github.ref == 'refs/heads/main'

    steps:
      # Step 1: Download the build artifact
      - name: Download build artifact
        uses: actions/download-artifact@v4
        with:
          name: build
          path: ./build

      # Step 2: Deploy using your platform
      # Example for GitHub Pages (React)
      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./build

      # You can replace the above block with your own:
      # For AWS S3:  use `jakejarvis/s3-sync-action`
      # For Vercel:  use `amondnet/vercel-action`
      # For Render:  use webhooks or API triggers

