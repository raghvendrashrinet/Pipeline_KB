## Using Kustomize to CI CD in git action

Directory
```
├── Overlay
│   ├── dev
│   │   ├── deployment.yaml
│   │   ├── kustomization.yaml
│   │   ├── namespace.yaml
│   │   └── replica-patch.yaml
│   └── prod
│       ├── deployment.yaml
│       ├── kustomization.yaml
│       ├── namespace.yaml
│       └── replica-patch.yaml
└── base
    ├── deployment.yaml
    ├── kustomization.yaml
    ├── namespace.yaml
    └── service.yaml
```
---
# Step 1 Branching Strategy and Environment Mapping

## Branches
- **main** → Production-ready code
- **dev** → Development / integration environment
- **feature/*** → Temporary branches for new changes

## Workflow
1. **Clone the repo**
   ```bash
   git clone <repo-url>
   cd <repo>

2. **Checkout the branch you want to work on**
   - Default branch after clone is usually main.
   - To work on dev:  
  ```
   git checkout dev
  ```
  - To start a feature branch from dev:
  ```
  git checkout dev
  git checkout -b feature/my-change
  ```
3 **Once ready  push feature branch**
  ```
  git push origin feature/my-change
  ```
4 **PR flow**
 - PR from `feature/* `→ into `dev` → triggers Dev environment deployment.
 - PR from `dev `→ into `main` → triggers Prod environment deployment.

---
# 🔑 Step Two: GitHub Environments
**named contexts inside GitHub Actions (dev, prod).**
 - Each environment can hold secrets (like kubeconfig, DB passwords).
 - Each environment can enforce rules (like requiring manual approval before prod deploy).  
   **Logical Flow** 
```
feature/* branch ---> PR into dev ---> GitHub Environment: dev ---> overlay/dev ---> dev namespace
dev branch --------> PR into main ---> GitHub Environment: prod ---> overlay/prod ---> prod namespace
```
### How They Map to Branches
- **dev branch → GitHub environment: dev**
  * Secrets: DEV_DB_PASSWORD, DEV_KUBE_CONFIG
  * No approval needed, auto-deploy on merge.
- **main branch → GitHub environment: prod**
  * Secrets: PROD_DB_PASSWORD, PROD_KUBE_CONFIG
  * Approval required before deployment runs.
 
  #### 1. Create environments in GitHub (dev, prod).  
         `Repo → Settings → Environments → New environment`
       2. Add secrets to each environment (like kubeconfig, DB creds).
        `Repo → Settings → Environments → Select environment → Add secret`
       3. Write  workflow that uses those secrets when deploying
  ---
## How to use env and secrets in the workflow
 1. Tell GitHub Actions which environment to use when running a job.
   `In workflow YAML: environment: dev or environment: prod`
 2. Use Secrets in Workflow Steps  
   - `Workflow YAML → env: or directly in run commands`
   - `env: KUBECONFIG: ${{ secrets.DEV_KUBE_CONFIG }`
 3. Add Approval Rule for Prod
   `Repo → Settings → Environments → prod → Required reviewers`
---
## Workflows    
`deploy-dev.yaml`
```YAML
name: Deploy to Dev

on:
  push:
    branches:
      - dev   # trigger when code is merged into dev

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: dev   # GitHub environment

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up kubectl
        uses: azure/setup-kubectl@v3

      - name: Authenticate to cluster
        run: |
          # Example: use secret from GitHub environment
          echo "${{ secrets.KUBE_CONFIG_DEV }}" > kubeconfig
          export KUBECONFIG=kubeconfig

      - name: Deploy with Kustomize
        run: |
          kubectl apply -k overlay/dev

```

`deploy-prod.yaml`  
```YAML
name: Deploy to Prod

on:
  push:
    branches:
      - main   # trigger when code is merged into main

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: prod   # GitHub environment

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up kubectl
        uses: azure/setup-kubectl@v3

      - name: Authenticate to cluster
        run: |
          echo "${{ secrets.KUBE_CONFIG_PROD }}" > kubeconfig
          export KUBECONFIG=kubeconfig

      - name: Deploy with Kustomize
        run: |
          kubectl apply -k overlay/prod
```

#### Workflow (Single File)
```YAML
name: CI/CD Deployments

on:
  push:
    branches:
      - dev
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up kubectl
        uses: azure/setup-kubectl@v3

      - name: Select environment
        id: envselect
        run: |
          if [[ "${GITHUB_REF}" == "refs/heads/dev" ]]; then
            echo "env=dev" >> $GITHUB_OUTPUT
            echo "overlay=overlay/dev" >> $GITHUB_OUTPUT
          elif [[ "${GITHUB_REF}" == "refs/heads/main" ]]; then
            echo "env=prod" >> $GITHUB_OUTPUT
            echo "overlay=overlay/prod" >> $GITHUB_OUTPUT
          fi

      - name: Authenticate to cluster
        run: |
          echo "${{ secrets.KUBE_CONFIG_${{ steps.envselect.outputs.env | upper }} }}" > kubeconfig
          export KUBECONFIG=kubeconfig

      - name: Deploy with Kustomize
        run: |
          kubectl apply -k ${{ steps.envselect.outputs.overlay }}
```



  

  

  

