
Multi-Environment Helm Chart (kubernetes-helm-multi-env)

A production-ready, multi-environment Kubernetes Helm Chart managing a 3-tier application (Frontend, Backend, and Database) across Development, Staging, and Production environments using a single unified chart.

🏗️ Architecture & Environments Overview

The chart dynamically renders Kubernetes resources based on the selected environment values file:

Feature / Tier	Development (values-dev.yaml)	Staging (values-staging.yaml)	Production (values-prod.yaml)
Frontend (Node.js)
	1 Replica, No resource limits	2 Replicas, Soft limits (limits only)	3 Replicas, Hard limits (requests & limits) + PDB
Backend (Python)
	1 Replica, No resource limits	2 Replicas, Soft limits (limits only)	4 Replicas, Hard limits (requests & limits) + HPA
Database (PostgreSQL)
	Internal StatefulSet (1 Replica)	Internal StatefulSet + Daily CronJob Backup	External Managed DB (AWS RDS ConfigMap)
Networking & Ingress
	NodePort Services (30000, 30080, 30001), No Ingress	NodePort + NGINX Ingress (Self-Signed TLS)	ClusterIP + NGINX Ingress (cert-manager TLS)
Secrets Management
	Plain ConfigMap	Bitnami SealedSecret	ExternalSecret (AWS Secrets Manager)
Autoscaling & HA
	Disabled	Disabled	HorizontalPodAutoscaler (2–6) + PodDisruptionBudget
Monitoring & Alerts
	Disabled	ServiceMonitor enabled	ServiceMonitor + PrometheusRule alerts


📁 Project Structure


🚀 Usage & Validation Commands

Run all commands from inside the app/ directory:

1. Lint All Environments
![alt text](image.png)

🚀 Usage & Validation Commands

Run all commands from inside the app/ directory:

1. Lint All Environments

bash
helm lint . -f values-dev.yaml
helm lint . -f values-staging.yaml
helm lint . -f values-prod.yaml

2. Render Kubernetes Manifests (helm template)

bash
# Development
helm template myapp . -f values-dev.yaml

# Staging
helm template myapp . -f values-staging.yaml

# Production
helm template myapp . -f values-prod.yaml

3. Deploy Locally (Development Environment)

bash
helm install myapp . -f values-dev.yaml
kubectl get all

4. Validate required Guard on HPA

Removing autoscaling.targetCPU in values-prod.yaml triggers an explicit template validation failure:
bash
helm template . -s templates/hpa.yaml -f values-prod.yaml

📸 Screenshots & Execution Proof

Note: Replace the placeholder paths below with your actual screenshots uploaded to an images/ folder in the repository.

1. Helm Lint Validation (Dev, Staging & Prod)


2. Local Deployment on Minikube (kubectl get all)


3. Application Running in Browser


4. HPA required Validation Error Test


תיעוד הפרויקט בעברית — צ'ארט Helm רב-סביבתי

פרויקט זה מממש Helm Chart אחיד וגמיש לניהול אפליקציית 3 שכבות (Frontend, Backend, Database) על גבי Kubernetes עבור שלוש סביבות עבודה: פיתוח (Dev), בדיקות קדם-ייצור (Staging), וייצור (Production).

🎯 מה בוצע בפרויקט?

• הפרדה מלאה בין סביבות באמצעות קובצי Values: שימוש בתבניות דינמיות (if/else, required, default, quote) כך שכל סביבה מרנדרת אך ורק את המשאבים הנדרשים לה.
• ניהול מסדי נתונים וגיבויים:
	• בסביבות Dev ו-Staging מוקם StatefulSet פנימי של PostgreSQL עם אחסון קבוע (PersistentVolumeClaim).
	• בסביבת Staging מתווסף CronJob יומי לביצוע גיבויי pg_dump אוטומטיים.
	• בסביבת Prod ה-StatefulSet ושירות ה-DB הפנימי מנוטרלים, ובמקומם נוצר ConfigMap עם מחרוזת חיבור למסד נתונים מנוהל חיצוני (AWS RDS).
• ניהול סודות מאובטח: מעבר הדרגתי מ-ConfigMap רגיל ב-Dev, דרך SealedSecret מוצפן ב-Staging, ועד ExternalSecret המסתנכרן מול AWS Secrets Manager ב-Prod.
• זמינות גבוהה, גידול אוטומטי וניטור:
	• הוספת NGINX Ingress עם תעודת TLS בחתימה עצמית ב-Staging, ואוטומציה מלאה מול cert-manager ב-Prod.
	• הפעלת HPA (עם בדיקות required קשיחות) ו-PodDisruptionBudget להגנה על זמינות השירות ב-Prod.
	• הטמעת ServiceMonitor לאיסוף מדדים ו-PrometheusRule להתראות קריטיות ב-Prod.

🛠️ אימות והרצה

1. בדיקת תקינות תחבירית לכל הסביבות:bash
cd app
helm lint . -f values-dev.yaml
helm lint . -f values-staging.yaml
helm lint . -f values-prod.yaml

2. הדמיית משאבי ה-Kubernetes הנוצרים לכל סביבה:bash
helm template myapp . -f values-dev.yaml
helm template myapp . -f values-staging.yaml
helm template myapp . -f values-prod.yaml


3. פריסה מקומית של סביבת Dev על Minikube:bash
helm install myapp . -f values-dev.yaml
kubectl get all
