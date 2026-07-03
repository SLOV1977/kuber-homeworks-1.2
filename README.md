# Домашнее задание к занятию `«Базовые объекты K8S»` - `Рахманов Александр`

### Цель задания

В тестовой среде для работы с Kubernetes, установленной в предыдущем ДЗ, необходимо развернуть Pod с приложением и подключиться к нему со своего локального компьютера. 

------

### Чеклист готовности к домашнему заданию

1. Установленное k8s-решение (например, MicroK8S).
2. Установленный локальный kubectl.
3. Редактор YAML-файлов с подключенным Git-репозиторием.

------

### Инструменты и дополнительные материалы, которые пригодятся для выполнения задания

1. Описание [Pod](https://kubernetes.io/docs/concepts/workloads/pods/) и примеры манифестов.
2. Описание [Service](https://kubernetes.io/docs/concepts/services-networking/service/).

------

### Задание 1. Создать Pod с именем hello-world

1. Создать манифест (yaml-конфигурацию) Pod.
2. Использовать image - gcr.io/kubernetes-e2e-test-images/echoserver:2.2.
3. Подключиться локально к Pod с помощью `kubectl port-forward` и вывести значение (curl или в браузере).

------

### Решение.  

[**hello-world-pod.yaml**](https://github.com/SLOV1977/kuber-homeworks-1.2/tree/main/task1/hello-world-pod.yaml)


![Создание Pod `hello-world` на API-сервере `Kubernetes`](https://github.com/SLOV1977/kuber-homeworks-1.2/tree/main/img/001.png)

![Создание Pod `hello-world` на API-сервере `Kubernetes`](img/001.png)


![Выполнение kubectl port-forward для Pod `hello-world` + получение значения через `curl`](https://github.com/SLOV1977/kuber-homeworks-1.2/tree/main/img/002.png)

![Выполнение kubectl port-forward для Pod `hello-world` + получение значения через `curl`](img/002.png)


![Получение значения выполнение kubectl port-forward для Pod `hello-world` в браузере](https://github.com/SLOV1977/kuber-homeworks-1.2/tree/main/img/003.png)

![Получение значения выполнение kubectl port-forward для Pod `hello-world` в браузере](img/003.png)

------

### Задание 2. Создать Service и подключить его к Pod

1. Создать Pod с именем netology-web.
2. Использовать image — gcr.io/kubernetes-e2e-test-images/echoserver:2.2.
3. Создать Service с именем netology-svc и подключить к netology-web.
4. Подключиться локально к Service с помощью `kubectl port-forward` и вывести значение (curl или в браузере).

------

### Решение.

[**netology-web-pod.yaml**](https://github.com/SLOV1977/kuber-homeworks-1.2/tree/main/task2/netology-web-pod.yaml)

[**netology-svc.yaml**](https://github.com/SLOV1977/kuber-homeworks-1.2/tree/main/task2/netology-svc.yaml)


![Создание Pod `netology-web` и Service `netology-svc` на API-сервере `Kubernetes`](https://github.com/SLOV1977/kuber-homeworks-1.2/tree/main/img/004.png)

![Создание Pod `netology-web` и Service `netology-svc` на API-сервере `Kubernetes`](img/004.png)


![Подробная информация о Pod `netology-web`](https://github.com/SLOV1977/kuber-homeworks-1.2/tree/main/img/005.png)

![Подробная информация о Pod `netology-web`](img/005.png)


![Подробная информация о Service `netology-svc`](https://github.com/SLOV1977/kuber-homeworks-1.2/tree/main/img/006.png)

![Подробная информация о Service `netology-svc`](img/006.png)


![Выполнение kubectl port-forward для Service `netology-svc` + получение значения через `curl`](https://github.com/SLOV1977/kuber-homeworks-1.2/tree/main/img/007.png)

![Выполнение kubectl port-forward для Service `netology-svc` + получение значения через `curl`](img/007.png)


![Получение значения выполнение kubectl port-forward для Service `netology-svc` в браузере](https://github.com/SLOV1977/kuber-homeworks-1.2/tree/main/img/008.png)

![Получение значения выполнение kubectl port-forward для Service `netology-svc` в браузере](img/008.png)

------

### Правила приёма работы

1. Домашняя работа оформляется в своем Git-репозитории в файле README.md. Выполненное домашнее задание пришлите ссылкой на .md-файл в вашем репозитории.
2. Файл README.md должен содержать скриншоты вывода команд `kubectl get pods`, а также скриншот результата подключения.
3. Репозиторий должен содержать файлы манифестов и ссылки на них в файле README.md.

------

### Критерии оценки
Зачёт — выполнены все задания, ответы даны в развернутой форме, приложены соответствующие скриншоты и файлы проекта, в выполненных заданиях нет противоречий и нарушения логики.

На доработку — задание выполнено частично или не выполнено, в логике выполнения заданий есть противоречия, существенные недостатки.
