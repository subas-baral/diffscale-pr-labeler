# DiffScale PR Labeler
Automatically label GitHub Pull Requests based on the number of changed lines.

## Features
- Automatically calculates changed lines.
- Adds size labels to Pull Requests.
- Supports XS, S, M, L, and XL sizes.
- Automatically creates missing labels.
- Updates labels when a Pull Request changes.
- Easy to integrate into any GitHub repository.
- Size Categories
- Changed Lines	Label
- 1–10	size/XS
- 11–50	size/S
- 51–200	size/M
- 201–500	size/L
- 501+	size/XL
## Usage

Add the following workflow to your repository.

### 1. Create the Workflow File

Create the following file:

`.github/workflows/diffscale-pr-labeler.yml`

### 2. Add the Workflow Configuration
```
name: DiffScale PR Labeler

on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  contents: read
  pull-requests: write
  issues: write

jobs:
  label:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Run PR Size Labeler
        uses: subas-baral/diffscale-pr-labeler@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          
```

### 3. Configure the Action



## How It Works
1. A developer creates a Pull Request.
2. The Action retrieves changed file information.
3. It calculates additions and deletions.
4. It determines the appropriate size category.
5. It applies the corresponding size label.

## Requirements
A GitHub repository.
GitHub Actions enabled.
Appropriate GitHub token permissions.

## License

This project is licensed under the MIT License.
