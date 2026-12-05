# Звіт до практичної роботи 10 - рівень 75

# Тема

Kubernetes. Розгортання Node.js-застосунку в Minikube.

# Мета

Я запустив тестовий Node.js API, зібрав Docker-образ і розгорнув його в Minikube. Також перевірив Deployment, Service, ConfigMap, Secret, логи та probes.

# Рівні виконання

# Рівень 60 балів: базовий запуск

Виконав цей рівень: підготував Node.js-застосунок і Docker-образ, запустив Minikube, створив Namespace, Deployment і Service. Перевірив, що два Pod-и мають стан `Running`, а API відкривається через `kubectl port-forward`.

# Рівень 75 балів: ConfigMap, Secret і пошук помилок

Виконав цей рівень: підключив ConfigMap і Secret до Deployment, змінив `APP_MODE`, застосував ConfigMap і перезапустив Deployment. Перевірив змінну у новому Pod, переглянув `kubectl describe` та `kubectl logs`.

# 1. Підготовка і локальний запуск

Я відкрив форк репозиторію `k8s-demo` у папці `lab10` і встановив залежності командою:

```powershell
npm install
```

Після цього запустив локальний сервер:

```powershell
npm run dev
```

Перевірив такі адреси: `/api/status`, `/api/items`, `/api/slow`, `/api/error`, `/healthz` і `/ready`. Сервер повертав відповіді, а `/api/slow` відповідав із затримкою. Для `/api/error` у початковій конфігурації помилки вимкнені.

# 2. Docker

Зібрав образ:

```powershell
docker build -t k8s-demo-app:1.0.0 .
```

Запустив контейнер і перевірив API на порту 8080:

```powershell
docker run --rm -p 8080:8080 -e SECRET_TOKEN=local k8s-demo-app:1.0.0
curl.exe http://localhost:8080/api/status
```

API відповів статусом `ok`. Після перевірки зупинив локальний контейнер.

# 3. Minikube та ресурси Kubernetes

Я запустив кластер Minikube з Docker driver. Через обмеження доступної пам'яті Docker Desktop для кластера використав 1800 MiB і 2 CPU.

Застосував маніфести з папки `k8s`:

```powershell
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secret.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

У маніфесті Deployment вказаний образ `maxnavrotsky/k8s-demo-app:1.0.0`. Щоб не завантажувати його з Docker Hub, я зібрав такий образ безпосередньо для Minikube:

```powershell
& 'C:\Program Files\Kubernetes\Minikube\minikube.exe' image build -t maxnavrotsky/k8s-demo-app:1.0.0 .
```

Перевірив запуск:

```powershell
kubectl rollout status deployment/k8s-demo-api -n k8s-demo
kubectl get deployment,service -n k8s-demo
kubectl get pods -n k8s-demo -o wide
```

Deployment має 2 готові репліки з 2. Обидва Pod-и перебувають у стані `Running`, а Service `k8s-demo-api` має тип `ClusterIP` і порт `80`, який направляє запити на порт `8080` контейнера.

# 4. Доступ до API через port-forward

Запустив перенаправлення порту:

```powershell
kubectl port-forward svc/k8s-demo-api -n k8s-demo 8080:80
```

Поки ця команда працює у відкритому терміналі, API доступний локально за адресою `http://localhost:8080`.

Перевірив відповідь:

```powershell
Invoke-RestMethod http://localhost:8080/api/status
```

Отримав JSON зі статусом `ok`, режимом застосунку `dev` і версією `1.0.0`. Також запит `/api/items` повертає відповідь API.
Для перевірки HTTP-коду та тіла відповіді також запустив:

```powershell
curl.exe -i http://localhost:8080/api/status
curl.exe -i http://localhost:8080/api/items
```

Обидва запити повернули `HTTP/1.1 200 OK`. `/api/status` повернув `status: ok` і `appMode: dev`. `/api/items` повернув список із трьох тестових елементів.

# 5. ConfigMap та Secret

ConfigMap `k8s-demo-config` передає застосунку звичайні налаштування через змінні середовища. Secret `k8s-demo-secret` передає значення `SECRET_TOKEN`. Значення Secret у звіт не копіюю.

Початкове значення `APP_MODE` у ConfigMap було `prod`. Я перевірив його всередині Pod:

```powershell
kubectl exec -n k8s-demo k8s-demo-api-5c45559886-lb97x -- printenv APP_MODE
```

Результат: `prod`.

Я змінив `APP_MODE` на `dev` у файлі `k8s/configmap.yaml` і застосував зміни:

```powershell
kubectl apply -f k8s/configmap.yaml
kubectl get configmap k8s-demo-config -n k8s-demo -o yaml
```

У ConfigMap тепер збережене значення `dev`, але вже запущений Pod усе ще показував `prod`. Після цього перезапустив Deployment:

```powershell
kubectl rollout restart deployment/k8s-demo-api -n k8s-demo
kubectl rollout status deployment/k8s-demo-api -n k8s-demo
kubectl get pods -n k8s-demo -o wide
```

Після перезапуску перевірив змінну в новому Pod:

```powershell
kubectl exec -n k8s-demo k8s-demo-api-66d4f56d8f-26zn9 -- printenv APP_MODE
```

Результат: `dev`. Запит до `/api/status` також повернув `"appMode":"dev"`.

# 6. Перевірка Pod та журналу

Переглянув опис Pod:

```powershell
kubectl describe pod k8s-demo-api-66d4f56d8f-26zn9 -n k8s-demo
```

Pod має статус `Running`, стан `Ready: True`, образ `maxnavrotsky/k8s-demo-app:1.0.0`. У ньому налаштовані перевірки `/healthz` для liveness і `/ready` для readiness. Події показали, що контейнер успішно створився та запустився.

Переглянув журнал:

```powershell
kubectl logs k8s-demo-api-66d4f56d8f-26zn9 -n k8s-demo --tail=20
```

У журналі є повідомлення `App started on port 8080 in mode dev` та успішні запити до `/ready` і `/healthz`.



# 1. У чому відмінність між ConfigMap та Secret?

ConfigMap зберігає звичайні налаштування, наприклад режим роботи або затримку. Secret призначений для чутливих значень, наприклад токена. Secret треба додатково захищати правами доступу, бо саме його існування не означає автоматичного шифрування всіх даних у кластері.

# 2. У чому відмінність між liveness та readiness?

Liveness перевіряє, чи процес у контейнері працює. Якщо перевірка довго не проходить, Kubernetes може перезапустити контейнер. Readiness перевіряє, чи готовий застосунок приймати запити. Якщо readiness не проходить, Pod тимчасово прибирається зі списку адрес Service, але контейнер через це не перезапускається.

# 3. Який шлях запиту через port-forward?

Мій браузер або команда надсилає запит на `localhost:8080`. `kubectl port-forward` передає його до Service `k8s-demo-api` у namespace `k8s-demo`. Service спрямовує запит на порт `8080` одного з готових Pod-ів, де працює Node.js API.

# 4. Який шлях запиту через `http://k8s-demo.local`?

Для такого доступу потрібні DNS-запис або локальний запис у hosts, Ingress Controller і ресурс Ingress. Ingress приймає запит для домену `k8s-demo.local` і передає його до Service, а Service спрямовує запит до готового Pod-а. У цій роботі я перевіряв доступ через port-forward; Ingress окремо не налаштовував.

# 5. Як оновити конфігурацію з ConfigMap, якщо вона передається через змінні середовища?

Треба змінити ConfigMap і застосувати його командою `kubectl apply`. Уже запущені процеси не перечитують змінні середовища автоматично, тому Deployment треба перезапустити, наприклад `kubectl rollout restart deployment/k8s-demo-api -n k8s-demo`. Потім слід перевірити завершення rollout і значення змінної у новому Pod.

# Висновок

Я запустив Node.js-застосунок у Minikube, перевірив доступ до нього через Service і port-forward та переглянув стан Pod-ів і їхні логи. На прикладі `APP_MODE` побачив, що для застосування змін ConfigMap, переданих як змінні середовища, потрібно перезапустити Deployment.




