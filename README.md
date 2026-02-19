# Базовый шаблон для деплоя приложения

Этот шаблон содержит стандартную структуру для деплоя приложения в Kubernetes через ArgoCD.

## Структура

```
base_template/
├── dev/          # Окружение разработки
├── uat/          # Окружение тестирования
└── prod/         # Продакшн окружение

Каждое окружение содержит:
├── argocd/
│   └── application.yaml              # ArgoCD Application с настройками image-updater
└── infra/charts/service/
    ├── Chart.yaml                    # Helm chart метаданные
    ├── values.yaml                   # Значения для Helm chart
    └── templates/
        ├── deployment.yaml           # Deployment манифест
        ├── service.yaml              # Service манифест
        ├── ingress.yaml              # Ingress манифест (опционально)
        ├── configmap-env.yaml        # ConfigMap для переменных окружения
        └── secret-env.yaml           # Secret для секретных переменных
```

## Как использовать шаблон

### 1. Скопируйте шаблон

Скопируйте папку `base_template` и переименуйте её в имя вашего сервиса (например, `my-service`).

### 2. Замените placeholder значения

Найдите и замените следующие значения во всех файлах:

#### В файлах `argocd/application.yaml`:
- `SERVICE_NAME` → имя вашего сервиса (например, `my-service`)
- `SERVICE_ALIAS` → алиас для image-updater (например, `my_service`)
- `PATH/TO/IMAGE` → путь к образу в registry (например, `products/my-group/my-service`)
- `ENV` → окружение (`dev`, `uat` или `prod`)

#### В файлах `infra/charts/service/Chart.yaml`:
- `SERVICE_NAME` → имя вашего сервиса
- `SERVICE_DESCRIPTION` → описание вашего сервиса

#### В файлах `infra/charts/service/values.yaml`:
- `namespace` → namespace для деплоя (обычно совпадает с окружением)
- `image.repository` → полный путь к образу в registry
- `image.tag` → начальный тег образа
- `service.port` → порт вашего сервиса
- `ingress.host` → хост для ingress (например, `api-my-service.nch-monitoring.ru`)
- `env` → добавьте необходимые переменные окружения
- `secrets` → добавьте необходимые секретные переменные (значения будут заполнены отдельно)

### 3. Настройте специфичные параметры

#### В `values.yaml`:
- Установите `replicaCount` в зависимости от нагрузки
- Настройте `resources` (requests/limits) в `deployment.yaml` при необходимости
- Включите `probes.enabled: true` если у вашего сервиса есть `/health` endpoint
- Настройте `ingress.enabled: false` если ingress не нужен

#### В `deployment.yaml`:
- При необходимости измените пути для health probes
- Настройте ресурсы (CPU/memory) под ваше приложение

### 4. Заполните секреты

В файле `values.yaml` в секции `secrets` укажите ключи, но оставьте значения пустыми:
```yaml
secrets:
  DATABASE_PASSWORD: ""
  API_KEY: ""
```

Значения секретов должны быть заполнены через ArgoCD или другой механизм управления секретами.

### 5. Примените через ArgoCD

После коммита изменений в репозиторий, ArgoCD автоматически подхватит изменения и задеплоит приложение.

## Пример замены

Для сервиса `user-service` с образом `registry.nch-monitoring.ru:443/products/auth/user-service`:

1. Скопировать: `cp -r base_template user-service`
2. В `application.yaml`:
   - `SERVICE_NAME` → `user-service`
   - `SERVICE_ALIAS` → `user_service`
   - `PATH/TO/IMAGE` → `products/auth/user-service`
3. В `Chart.yaml`:
   - `SERVICE_NAME` → `user-service`
   - `SERVICE_DESCRIPTION` → `User service`
4. В `values.yaml`:
   - `image.repository` → `registry.nch-monitoring.ru:443/products/auth/user-service`
   - `ingress.host` → `api-user-service.nch-monitoring.ru`

## Примечания

- Image-updater автоматически обновляет образы при появлении новых тегов в registry
- Для работы image-updater может потребоваться настройка registry credentials (см. `image-updater-registry-secret.yaml`)
- Все окружения (dev/uat/prod) настраиваются одинаково, меняются только namespace и некоторые параметры
