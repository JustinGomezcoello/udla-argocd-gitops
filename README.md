# Despliegue continuo de una aplicación web con Argo CD y Kubernetes (GitOps)

**Universidad de las Américas — UDLA**
**Asignatura:** Procesos de Software — ISWZ3205
**Actividad:** Automatización de la configuración continua 10 % P2
**Modalidad:** Individual
**Autor:** Justin Gomezcoello

---

> **Este repositorio contiene dos actividades de la misma asignatura.**
>
> | Actividad | Carpeta | Informe |
> |---|---|---|
> | 1. Automatización de la configuración continua (Argo CD) | `k8s/`, `argocd/` | `informe/informe.pdf` |
> | 2. Taller Argo Rollouts (despliegue progresivo) | `rollouts/`, `app-v2/` | `informe-rollouts/informe-rollouts.pdf` |
>
> Las secciones 1–13 documentan la **actividad 1**. La **sección 14** documenta el
> taller de Argo Rollouts (canario, Blue/Green, promoción manual y rollback). Los
> artefactos de la actividad 1 no fueron modificados.

---

## 1. Descripción

Este repositorio implementa un flujo **GitOps** completo: el repositorio Git es la
única fuente de verdad y **Argo CD** se encarga de sincronizar el estado declarado
con un clúster de Kubernetes. Cualquier cambio en los manifiestos de la carpeta
`k8s/` es detectado por Argo CD y aplicado automáticamente al clúster, sin ejecutar
`kubectl apply` de forma manual.

La aplicación desplegada es el **frontend de la tienda streetwear**
(`e-commerce`), un proyecto web desarrollado previamente en React 18 (Create React
App), servido por **nginx**. Es una aplicación 100 % estática, sin estado ni base de
datos, por lo que puede ejecutarse con varias réplicas idénticas detrás de un
Service de Kubernetes.

## 2. Objetivos

- Desplegar una aplicación web en Kubernetes mediante un Deployment con 2 réplicas.
- Exponer la aplicación con un Service de tipo NodePort.
- Configurar un Horizontal Pod Autoscaler entre 2 y 5 réplicas con objetivo de CPU del 50 %.
- Instalar Argo CD y registrar la aplicación apuntando a este repositorio.
- Habilitar la sincronización automática (Automated Sync) y demostrar que los cambios
  en Git se reflejan solos en el clúster.

## 3. Arquitectura

```
 Desarrollador
      │  git push
      ▼
 ┌──────────────────────────────┐
 │ GitHub (fuente de verdad)    │
 │  k8s/deployment.yml          │
 │  k8s/service.yml             │
 │  k8s/hpa.yml                 │
 └──────────────┬───────────────┘
                │  sondeo cada 3 min / webhook
                ▼
        ┌───────────────┐
        │   Argo CD     │  OutOfSync → Synced
        └───────┬───────┘
                │  aplica el estado declarado
                ▼
 ┌────────────────────────────────────────────┐
 │ Clúster Kubernetes (Minikube)              │
 │ namespace: streetwear-lab                  │
 │                                            │
 │  Service NodePort 30080 ──► Deployment     │
 │                              │             │
 │                              ├─ Pod 1      │
 │                              ├─ Pod 2      │
 │                              └─ … (hasta 5)│
 │                                            │
 │  HPA: 2 → 5 réplicas, CPU 50 %             │
 │  Metrics Server: provee las métricas       │
 └────────────────────────────────────────────┘
```

## 4. Estructura del repositorio

```
udla-argocd-gitops/
├── app/                    # Aplicación web (frontend React de e-commerce)
│   ├── Dockerfile          # Build multi-stage: node:18-alpine → nginx:alpine
│   ├── nginx.conf          # Servidor estático con fallback de SPA
│   ├── public/
│   └── src/
├── k8s/                    # Manifiestos gestionados por Argo CD
│   ├── deployment.yml      # 2 réplicas, labels, requests/limits, puerto 80
│   ├── service.yml         # NodePort 80 → targetPort 80
│   └── hpa.yml             # min 2, max 5, CPU 50 %
├── argocd/
│   └── application.yml     # Application de Argo CD (auto-sync)
├── evidencias/             # Capturas numeradas del proceso
└── README.md
```

### Recursos declarados

| Recurso | Configuración |
|---|---|
| Deployment | 2 réplicas, imagen `udla-web:1.0`, puerto 80 |
| requests | CPU `100m`, memoria `128Mi` |
| limits | CPU `500m`, memoria `320Mi` |
| Service | `NodePort`, puerto 80 → targetPort 80, nodePort 30080 |
| HPA | mínimo 2, máximo 5, objetivo de CPU 50 % |

## 5. Requisitos

| Herramienta | Versión usada |
|---|---|
| Docker Desktop | 29.6.2 |
| Minikube | v1.39.0 |
| kubectl | v1.36.1 |
| Kubernetes | v1.37.0 (runtime containerd) |
| Argo CD | manifiestos `stable` |

Se recomienda asignar al menos **4 CPU y 6 GB de RAM** a Minikube, porque Argo CD
agrega varios Pods al clúster.

## 6. Construcción de la imagen

La imagen se construye en el equipo y se carga en el runtime del clúster local
(containerd), sin necesidad de un registro externo:

```bash
docker build -t udla-web:1.0 -f app/Dockerfile app
minikube image load udla-web:1.0
minikube image ls | findstr udla-web
```

El Deployment usa `imagePullPolicy: IfNotPresent` para tomar esa imagen local.

## 7. Instalación de Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd get pods -w
```

Obtener la contraseña inicial del usuario `admin`:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

Abrir la interfaz:

```bash
kubectl -n argocd port-forward svc/argocd-server 8080:443
# https://localhost:8080  →  usuario: admin
```

## 8. Registro de la aplicación en Argo CD

```bash
kubectl apply -f argocd/application.yml
kubectl -n argocd get applications
```

La `Application` declara:

- `repoURL`: este repositorio público.
- `path: k8s` → ruta donde están los manifiestos.
- `targetRevision: main`.
- `syncPolicy.automated` con `prune` y `selfHeal` → sincronización automática y
  corrección de desviaciones manuales.

### Nota: Argo CD y el HPA sobre `spec.replicas`

El HPA modifica `spec.replicas` del Deployment en tiempo de ejecución. Si Argo CD
considerara ese campo, revertiría cada escalado del HPA y se produciría un bucle de
reconciliación (Argo pone 2, el HPA pone 5, Argo vuelve a 2…). Por eso la
`Application` excluye ese campo:

```yaml
ignoreDifferences:
  - group: apps
    kind: Deployment
    jsonPointers:
      - /spec/replicas
```

Con esta exclusión, Argo CD administra la plantilla del Deployment (imagen, recursos,
sondas, etiquetas) y el HPA administra el número de réplicas. Es la práctica
recomendada cuando ambos controladores conviven.

## 9. Verificación en el clúster

```bash
kubectl get applications -n argocd
kubectl get deployments,replicasets,pods -n streetwear-lab
kubectl get svc -n streetwear-lab
kubectl get hpa -n streetwear-lab
kubectl top pods -n streetwear-lab
minikube service streetwear-web -n streetwear-lab
```

## 10. Demostración del flujo GitOps

1. Editar un campo de la plantilla en `k8s/deployment.yml`, por ejemplo
   `limits.memory: 256Mi → 320Mi`.
2. Hacer `git commit` y `git push` a `main`.
3. En Argo CD, la aplicación pasa a `OutOfSync` y ejecuta la sincronización
   automática: crea un nuevo ReplicaSet y reemplaza los Pods.
4. `kubectl get pods -n streetwear-lab` muestra los Pods nuevos sin haber usado
   `kubectl apply`.

También se puede verificar la **autorreparación** (`selfHeal`): si se elimina un
objeto del clúster con `kubectl delete` (por ejemplo el Service), Argo CD lo vuelve a
crear para restablecer el estado declarado en Git.

## 11. Evidencias

27 capturas del entorno real, numeradas en orden de captura. Todas se usan en el
informe (`informe/informe.pdf`) con su número de figura.

| # | Archivo | Qué demuestra |
|---|---|---|
| 01 | `01-argocd-instalado.png` | Argo CD instalado y aplicación registrada (`Synced`) |
| 02 | `02-argocd-ui-sincronizado.jpeg` | Interfaz de Argo CD: `Healthy`, `Synced`, auto-sync activo |
| 03 | `03-deployment-replicaset-pods.png` | Deployment 2/2, ReplicaSet y Pods |
| 04 | `04-service-nodeport.png` | Service NodePort 30080, selector y endpoints |
| 05 | `05-aplicacion-en-navegador.jpeg` | Aplicación web accesible desde el navegador |
| 06 | `06-metricas-pods.png` | Métricas de CPU y memoria (`kubectl top`) |
| 07 | `07-hpa-configurado.png` | HPA: mínimo 2, máximo 5, objetivo 50 % |
| 08 | `08-cambio-en-el-repositorio.jpeg` | Commit del cambio en `main` |
| 09 | `09-sincronizacion-automatica.png` | Sincronización automática y nuevo ReplicaSet |
| 10 | `10-escalado-a-5-replicas.png` | Escalado automático 2 → 5 con carga (482 % de CPU) |
| 11 | `11-reduccion-a-2-replicas.png` | Reducción automática a 2 réplicas |
| 12 | `12-eliminacion-manual-del-service.png` | Eliminación manual del Service |
| 13 | `13-autorreparacion-selfheal.png` | Argo CD recrea el Service (selfHeal) |
| 14 | `14-entorno-nodo-y-versiones.png` | Versiones de minikube/kubectl y nodo `Ready` |
| 15 | `15-metrics-server.png` | Metrics Server habilitado y `kubectl top nodes` |
| 16 | `16-imagen-docker.png` | Imagen `udla-web:1.0` en el host y en el clúster |
| 17 | `17-estructura-repositorio.png` | Archivos versionados, ramas e historial |
| 18 | `18-namespace-y-recursos.png` | Namespace `streetwear-lab` y `kubectl get all` |
| 19 | `19-describe-deployment.png` | Etiquetas, réplicas, límites, requests y sondas |
| 20 | `20-historial-de-rollout.png` | Revisiones del Deployment y ReplicaSets |
| 21 | `21-logs-y-healthz.png` | Sondas en los logs y `/healthz` respondiendo `ok` |
| 22 | `22-selector-y-endpoints.png` | Selector del Service ↔ etiquetas de los Pods |
| 23 | `23-aplicacion-de-argocd.png` | `repoURL`, `path`, `targetRevision`, `prune` y `selfHeal` |
| 24 | `24-argo-ui-arbol-de-recursos.jpeg` | Árbol de recursos en Argo CD (`Synced`) |
| 25 | `25-argo-ui-historial.jpeg` | Historial sincronizado por *automated sync policy* |
| 26 | `26-eventos-del-hpa.png` | Estado y condiciones del HPA |
| 27 | `27-estado-final.png` | Estado final del despliegue |

## 11.1 Guía de ejecución desde cero

El informe incluye el **Anexo A**, una guía paso a paso (prerrequisitos → clúster →
Metrics Server → imagen → manifests → Argo CD → `Application` → verificación de cada
punto → limpieza) con los comandos exactos y qué debe observarse en cada paso, además
de una tabla de problemas frecuentes. El **Anexo B** mapea cada requisito de la
consigna con su evidencia y el **Anexo C** indexa las 27 capturas.

Resumen mínimo para reproducir el entorno:

```bash
minikube start --driver=docker --cpus=4 --memory=6144
minikube addons enable metrics-server
docker build -t udla-web:1.0 -f app/Dockerfile app
minikube image load udla-web:1.0
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl wait --for=condition=Ready pods --all -n argocd --timeout=600s
kubectl apply -f argocd/application.yml
kubectl get applications -n argocd
kubectl get all -n streetwear-lab
minikube service streetwear-web -n streetwear-lab --url
```

## 12. Conclusiones

El uso de Argo CD transforma la entrega en un proceso declarativo: el clúster deja de
configurarse con comandos manuales y pasa a reconciliarse continuamente contra Git.
Esto aporta trazabilidad (todo cambio queda en el historial de commits),
reproducibilidad (el mismo repositorio reconstruye el entorno) y recuperación ante
desviaciones (selfHeal).

## 13. Repositorio

<https://github.com/JustinGomezcoello/udla-argocd-gitops>

---

# Taller 2 — Despliegue progresivo con Argo Rollouts

## 14. Despliegue progresivo (Canary y Blue/Green)

### 14.1 Qué se implementó

Sobre la **misma aplicación streetwear** de la actividad 1 se implementaron dos
estrategias de entrega progresiva con **Argo Rollouts**:

| Estrategia | Recurso | Comportamiento |
|---|---|---|
| **Canary** | `streetwear-canary` | 5 réplicas; pesos **20 → 40 → 60 → 80 %** con una pausa de validación de **300 s** por etapa y promoción manual. |
| **Blue/Green** | `streetwear-bluegreen` | 3 réplicas activas + 2 de preview; `autoPromotionEnabled: false`, por lo que el tráfico solo cambia con `promote`. |

El reparto de tráfico **no es simulado**: se habilitó el addon `ingress` de minikube
(NGINX) y Argo Rollouts clona el Ingress estable escribiendo la anotación
`nginx.ingress.kubernetes.io/canary-weight`. Un pod medidor independiente
(`medidor-trafico`) envía 400 peticiones reales por etapa y cuenta cuántas respondió
cada versión, de modo que el porcentaje queda demostrado con números.

Se publicaron **dos imágenes distintas**: `udla-web:1.0` (estética original, con
`/version.txt` y cabecera `X-App-Version`) y `udla-web:2.0` (cinta violeta
«V2.0 · Nueva colección», acentos morados), construida desde `app-v2/`.

Finalmente se **simula una falla** desplegando la imagen inexistente `udla-web:9.9.9`,
se ejecuta `abort` y se vuelve a la versión anterior con `undo`.

### 14.2 Estructura añadida

```
udla-argocd-gitops/
├── app/                          # v1.0 (se añadió /version.txt y X-App-Version)
├── app-v2/                       # v2.0: misma app con identidad visual morada
├── rollouts/
│   ├── 00-namespace.yml          # streetwear-rollouts (aislado de streetwear-lab)
│   ├── 10-servicios.yml          # stable, canary, bg-active, bg-preview (NodePort)
│   ├── 20-ingress.yml            # streetwear-ingress (host streetwear.local)
│   ├── 30-rollout-canary.yml     # Rollout canario 20/40/60/80 + pausas de 300 s
│   ├── 40-rollout-bluegreen.yml  # Rollout Blue/Green con promoción manual
│   └── tests/medidor-trafico.yml # Deployment httpd que mide el reparto real
├── evidencias-rollouts/          # 31 capturas del taller
└── informe-rollouts/
    ├── informe.html
    └── informe-rollouts.pdf      # informe completo (36 páginas, 31 figuras)
```

### 14.3 Requisitos adicionales

| Herramienta | Versión usada |
|---|---|
| Argo Rollouts (controlador) | v1.10.2 |
| Plugin `kubectl-argo-rollouts` | v1.10.2 |
| NGINX Ingress (addon `ingress`) | incluido en minikube |

> La instalación de los CRD requiere `kubectl apply --server-side --force-conflicts`:
> los esquemas OpenAPI superan el límite de 262 144 bytes de la anotación
> `last-applied-configuration`.

### 14.4 Puesta en marcha

```bash
# 1. Clúster e Ingress
minikube start --cpus=2 --memory=4096
minikube addons enable ingress
kubectl get ingressclass            # debe existir "nginx"

# 2. Controlador de Argo Rollouts
kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts --server-side --force-conflicts \
  -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml
kubectl rollout status deploy/argo-rollouts -n argo-rollouts --timeout=180s

# 3. Imágenes
docker build -t udla-web:1.0 -f app/Dockerfile app
docker build -t udla-web:2.0 -f app-v2/Dockerfile app-v2
minikube image load udla-web:1.0
minikube image load udla-web:2.0

# 4. Manifiestos (el orden importa: namespace → servicios → ingress → rollouts)
kubectl apply -f rollouts/00-namespace.yml
kubectl apply -f rollouts/10-servicios.yml
kubectl apply -f rollouts/20-ingress.yml
kubectl apply -f rollouts/30-rollout-canary.yml
kubectl apply -f rollouts/40-rollout-bluegreen.yml
kubectl apply -f rollouts/tests/medidor-trafico.yml

# 5. Ver estado
kubectl argo rollouts list rollouts -n streetwear-rollouts
kubectl argo rollouts get rollout streetwear-canary -n streetwear-rollouts
```

### 14.5 Ejecutar el canario

```bash
# Terminal 1: reparto en vivo
kubectl logs -f deploy/medidor-trafico -n streetwear-rollouts

# Terminal 2: iniciar el canario (crea la revisión 2)
kubectl argo rollouts set image streetwear-canary web=udla-web:2.0 -n streetwear-rollouts

# Medir el peso real (400 peticiones al Ingress)
kubectl exec deploy/medidor-trafico -n streetwear-rollouts -- sh -c \
 'c1=0;c2=0;i=0;while [ $i -lt 400 ]; do v=$(wget -q -O - --header=Host:streetwear.local http://ingress-nginx-controller.ingress-nginx.svc.cluster.local/version.txt); case $v in 2.0) c2=$((c2+1));; *) c1=$((c1+1));; esac; i=$((i+1)); done; echo v1=$c1 v2=$c2'

# Promover etapa por etapa: 40 %, 60 %, 80 %, 100 %
kubectl argo rollouts promote streetwear-canary -n streetwear-rollouts
```

**Resultado medido:** 22,3 % → 39,0 % → 58,8 % → 83,5 % → 100 %, siguiendo los pesos
20/40/60/80/100.

### 14.6 Ejecutar el Blue/Green

```bash
kubectl argo rollouts set image streetwear-bluegreen web=udla-web:2.0 -n streetwear-rollouts
kubectl argo rollouts get rollout streetwear-bluegreen -n streetwear-rollouts
# active responde 1.0 y preview responde 2.0; el tráfico real NO cambió
kubectl argo rollouts promote streetwear-bluegreen -n streetwear-rollouts
```

### 14.7 Simular la falla y hacer rollback

```bash
kubectl argo rollouts set image streetwear-canary web=udla-web:9.9.9 -n streetwear-rollouts
kubectl get pods -n streetwear-rollouts -l app=streetwear-canary   # ImagePullBackOff
kubectl argo rollouts abort streetwear-canary -n streetwear-rollouts
kubectl argo rollouts undo streetwear-canary -n streetwear-rollouts
kubectl argo rollouts promote --full streetwear-canary -n streetwear-rollouts
```

### 14.8 Decisión de diseño: Argo CD no sincroniza los Rollouts

Argo CD sigue administrando la actividad 1, pero **no** los Rollouts de este taller.
Si los sincronizara, revertiría los cambios hechos con `set image` / `undo` y
pelearía con el controlador (se comprobó: un `kubectl apply` del manifiesto devolvió la
imagen de 2.0 a 1.0). Para producción la alternativa es declarar `ignoreDifferences`
sobre `spec.template.spec.containers[].image` y las anotaciones del Ingress canario, o
usar `managedFieldsManagers`.

### 14.9 Evidencias (31 capturas)

| # | Archivo | Qué demuestra |
|---|---|---|
| 01 | `01-entorno-y-versiones.png` | `kubectl`, nodo `Ready` e IngressClass `nginx` |
| 02 | `02-argo-rollouts-instalado.png` | Controlador y CRD de Argo Rollouts |
| 03 | `03-plugin-y-estado-inicial.png` | Plugin v1.10.2 y Rollouts en revisión 1 |
| 04 | `04-estructura-repo.png` | Manifiestos de `rollouts/` y código de `app-v2/` |
| 05 | `05-imagenes-v1-v2.png` | Dos imágenes con IDs distintos |
| 06 | `06-servicios-e-ingress.png` | Cuatro NodePort e Ingress |
| 07 | `07-selectores-hash-endpoints.png` | Hash inyectado en los selectores |
| 08 | `08-app-v1-estable.png` | Aplicación 1.0 en el navegador |
| 09 | `09-get-rollout-inicial.png` | Rollout en revisión 1, 5/5 pods |
| 10 | `10-describe-rollout-pasos.png` | Pasos, pausas y `trafficRouting` |
| 11 | `11-set-image-canary-20.png` | `set image` 2.0 y creación de la revisión 2 |
| 12 | `12-ingress-canario-peso-20.png` | Ingress clonado con `canary-weight: 20` |
| 13 | `13-medidor-20-porciento.png` | Tráfico real 311/89 (22,3 %) |
| 14 | `14-promote-40.png` | Promoción manual a 40 % |
| 15 | `15-medidor-40-porciento.png` | Tráfico real 244/156 (39,0 %) |
| 16 | `16-promote-60.png` | Promoción manual a 60 % |
| 17 | `17-medidor-60-porciento.png` | Tráfico real 165/235 (58,8 %) |
| 18 | `18-promote-80.png` | Promoción manual a 80 % |
| 19 | `19-medidor-80-porciento.png` | Tráfico real 66/334 (83,5 %) |
| 20 | `20-canario-100-porciento.png` | Canario completado, 8/8 |
| 21 | `21-estable-2.0-y-trafico-100.png` | Estable en 2.0 y tráfico 400/400 |
| 22 | `22-app-v2-estable.png` | Interfaz 2.0 en el navegador |
| 23 | `23-revisiones-canario.png` | Historial de revisiones |
| 24 | `24-bluegreen-set-image-2.0.png` | Blue/Green con preview y `BlueGreenPause` |
| 25 | `25-bluegreen-active-vs-preview.png` | `active=1.0`, `preview=2.0` |
| 26 | `26-app-v2-en-preview.png` | 2.0 validada en el preview |
| 27 | `27-bluegreen-promote.png` | Promoción y cambio de tráfico |
| 28 | `28-imagen-rota-9.9.9.png` | Falla simulada (`ImagePullBackOff`) |
| 29 | `29-abort.png` | `abort` y vuelta a la versión estable |
| 30 | `30-undo-a-version-anterior.png` | `undo` a 1.0 + `promote --full` |
| 31 | `31-estado-final.png` | Estado final del taller |

Todas se explican en `informe-rollouts/informe-rollouts.pdf`, cuyo **Anexo A** contiene
la guía de reproducción paso a paso y el **Anexo B** el checklist de las 7 condiciones
de la consigna.
