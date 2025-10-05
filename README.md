# MLOps Infrastructure with ArgoCD, MLflow, and AWS Lambda Pipeline

Цей репозиторій містить повну MLOps інфраструктуру з двома основними компонентами:

1. **Kubernetes-based MLOps** (ArgoCD + MLflow) - для локальної розробки
2. **AWS Lambda Pipeline** - для автоматизації ML train процесів

## 🏗️ Архітектура

### Kubernetes Stack (Lesson 7):
- **Kubernetes кластер**: Minikube (локальний розробницький кластер)
- **ArgoCD**: GitOps контролер для автоматичного розгортання додатків
- **MLflow**: Платформа для управління ML експериментами та моделями
- **Terraform**: Infrastructure as Code для управління інфраструктурою
- **Docker**: Контейнеризація додатків

### AWS Lambda Stack (Lesson 10):
- **AWS Lambda**: Serverless функції для ML обробки
- **Step Functions**: Оркестрація ML training pipeline
- **Terraform**: Автоматичне розгортання AWS ресурсів
- **GitLab CI/CD**: Автоматичне тригерування train pipeline

## 📁 Структура проекту

```
├── argocd/                     # Terraform конфігурація для ArgoCD (AWS EKS)
├── argocd-local/               # Terraform конфігурація для локального ArgoCD
├── applications/               # Kubernetes маніфести для MLflow
├── eks/                        # EKS кластер конфігурація (опціонально)
├── terraform/                  # AWS Lambda + Step Functions інфраструктура
│   ├── main.tf                 # Основна конфігурація Lambda та Step Functions
│   ├── variables.tf            # Змінні Terraform
│   ├── terraform.tf            # Backend та провайдери
│   └── lambda/                 # Lambda функції
│       ├── validate.py         # Функція валідації даних
│       └── log_metrics.py      # Функція логування метрик
├── images/                     # Скріншоти роботи системи
├── .gitlab-ci.yml              # GitLab CI/CD pipeline
└── .gitignore                  # Git ignore rules
```

## 🚀 Розгортання

### Lesson 7: Kubernetes MLOps Stack

Детальні інструкції дивіться в гілці `lesson-7`

### Lesson 10: AWS Lambda Pipeline

1. **Підготовка AWS credentials**
```bash
# Встановіть змінні середовища або додайте в GitLab CI/CD Variables:
# AWS_ACCESS_KEY_ID
# AWS_SECRET_ACCESS_KEY  
# AWS_DEFAULT_REGION=us-east-1
# AWS_ACCOUNT_ID
```

2. **Розгортання Lambda інфраструктури**
```bash
cd terraform
terraform init
terraform plan
terraform apply
```

3. **Тестування pipeline**
```bash
# Вручну через AWS Console або GitLab CI/CD
aws stepfunctions start-execution \
  --state-machine-arn "arn:aws:states:us-east-1:ACCOUNT_ID:stateMachine:mlops-train-pipeline" \
  --input '{"source": "manual", "commit": "local"}'
```

## 🔄 GitLab CI/CD Pipeline

Pipeline включає 4 стадії:
1. **Validate** - Перевірка Terraform конфігурації
2. **Build** - Збірка Lambda пакетів  
3. **Deploy** - Розгортання AWS інфраструктури
4. **Trigger** - Запуск ML training pipeline

## 📊 Результати роботи

### ArgoCD Dashboard
![ArgoCD Applications](images/argocd-applications.png)

### MLflow UI
![MLflow Experiments](images/mlflow-experiments.png)

### GitLab Repository
![GitLab Repo](images/gitlab-repo.png)

## 🔧 Інтеграція компонентів

### Lesson 7 → Lesson 10 Migration

Проект еволюціонував з локального Kubernetes стеку до повноцінної AWS serverless архітектури:

1. **Локальна розробка (lesson-7)**:
   - Minikube для локального K8s кластеру
   - ArgoCD для GitOps workflow
   - MLflow для експериментів

2. **Production AWS (lesson-10)**:
   - Lambda функції для ML обробки
   - Step Functions для оркестрації
   - GitLab CI/CD для автоматизації

### Особливості інтеграції

- **State Management**: Terraform використовує S3 backend
- **CI/CD Variables**: AWS credentials через GitLab змінні
- **Packaging**: Lambda функції архівуються автоматично
- **Monitoring**: CloudWatch для логів та метрик

## 💡 Рекомендації

1. **Для розробки**: Використовуйте lesson-7 (Kubernetes стек)
2. **Для production**: Переходьте на lesson-10 (AWS Lambda)
3. **Для гібридного підходу**: Комбінуйте обидва - K8s для експериментів, Lambda для inference

## 🎯 Використання

- **lesson-7**: Локальна розробка з Kubernetes + ArgoCD + MLflow
- **lesson-10**: Production AWS Lambda pipeline з автоматизацією через GitLab CI/CD
- **GitLab CI/CD**: Автоматичне тригерування train pipeline
