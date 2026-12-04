# s142-api



## Stack
- Langage : ${{ values.language }}
- CI/CD : Tekton → Harbor → ArgoCD
- Plateforme : DxP

## Démarrage rapide
```bash
# Cloner le repo
git clone <repo-url>
cd s142-api

# Lancer en local
docker build -t s142-api .
docker run -p 8080:8080 s142-api
```
