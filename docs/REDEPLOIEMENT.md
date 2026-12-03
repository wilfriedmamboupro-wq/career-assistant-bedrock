# Redéployer Career Assistant sur AWS

La stack `CareerAssistant` a été supprimée le 3 décembre 2026 avec `cdk destroy` pour ne plus rien
payer. Tout est décrit dans le code : ce guide la recrée à l'identique, en 10 minutes environ.

## Ce qui reste dans le compte (rien à refaire)

| Élément | État |
|---|---|
| Profil AWS CLI `career-demo` (`ca-central-1`) | conservé sur le poste |
| Stack `CDKToolkit` (bootstrap CDK) | conservée, coût quasi nul |
| Accès Bedrock à Nova Lite et Titan Text Embeddings v2 | conservé |
| Budget `career-assistant-demo` (50 $, alertes 20 $ et 50 $) | conservé |

Si le profil a expiré : `aws configure --profile career-demo`, puis vérifier avec
`aws sts get-caller-identity --profile career-demo`.

## Étapes

Depuis la racine du dépôt, dans Git Bash :

```bash
export AWS_PROFILE=career-demo AWS_REGION=ca-central-1

# 1. Vérifier le code (ce que fait la CI)
(cd backend && .venv/Scripts/python -m pytest -q)
(cd frontend && npm ci && npm test && npm run build)   # crée frontend/dist, publié par CDK

# 2. Déployer (~5 min) : Guardrail, base de connaissances et ingestion, Lambda, API, DynamoDB, site
cd infra
npm ci
npx cdk deploy CareerAssistant --outputs-file cdk-outputs.json
```

`npx cdk bootstrap` n'est à relancer que si la stack `CDKToolkit` a été supprimée.

## Vérifier

```bash
cat infra/cdk-outputs.json                       # SiteUrl, ApiUrl, KnowledgeBaseId, ModelId
curl -s https://<SiteUrl>/api/health             # "mode": "aws"
python backend/eval/run_eval.py https://<SiteUrl>/api   # 21 questions, appelle Bedrock
```

Puis dérouler la démo dans le navigateur (skill `demo-navigateur`).

**Attention :** l'URL CloudFront (`SiteUrl`), l'API et l'identifiant de la base de connaissances
**changent** à chaque recréation. L'ancienne adresse `d2yrgx6jb59gr7.cloudfront.net` ne marchera plus :
mettre à jour les liens partagés (CV, courriel, diapositives). Les conversations DynamoDB précédentes
sont perdues (elles expiraient de toute façon après 7 jours).

Changer de modèle au déploiement : `npx cdk deploy -c modelId=ca.anthropic.claude-haiku-5-5`
(Haiku exige d'abord le formulaire Anthropic dans la console Bedrock).

## Supprimer de nouveau

```bash
cd infra && AWS_PROFILE=career-demo npx cdk destroy CareerAssistant --force
```

Toutes les ressources ont `RemovalPolicy.DESTROY` et les buckets sont vidés automatiquement.
Seuls restent les groupes de logs des fonctions internes de CDK, recréés pendant la suppression.
Pour les effacer (Git Bash) :

```bash
export MSYS_NO_PATHCONV=1   # sinon Git Bash réécrit « /aws/lambda/… » en chemin Windows
for g in $(aws logs describe-log-groups --profile career-demo --region ca-central-1 \
  --query "logGroups[?contains(logGroupName,'CareerAssistant')].logGroupName" --output text | tr -d '\r'); do
  aws logs delete-log-group --log-group-name "$g" --profile career-demo --region ca-central-1
done
```
