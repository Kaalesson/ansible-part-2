# Домашнее задание к занятию «Ansible. Часть 2» — Александр Королев

## Задание 1

* Плейбук 1 (скачивание и распаковка архива): [playbook_1_archive.yml](task1/playbook_1_archive.yml)
![Результат выполнения плейбука 1](img/Task_1_1.png)

* Плейбук 2 (установка и запуск демона tuned): [playbook_2_tuned.yml](task1/playbook_2_tuned.yml)
![Результат выполнения плейбука 2](img/Task_1_2.png)

* Плейбук 3 (изменение приветствия MOTD): [playbook_3_motd.yml](task1/playbook_3_motd.yml)
![Результат выполнения плейбука 3](img/Task_1_3.png)

---

## Задание 2

* Модифицированный плейбук с использованием Ansible Facts: [playbook_motd_facts.yml](task2/playbook_motd_facts.yml)
![Результат выполнения и проверка MOTD](img/Task_2_2.png)

---

## Задание 3

* Основной плейбук с ролью: [playbook_apache_role.yml](task3/playbook_apache_role.yml)
* Исходный код роли: [apache_role/](task3/apache_role/)
* Архив с ролью: [apache_role.tar.gz](task3/apache_role.tar.gz)

**Вывод выполнения плейбука:**
![Выполнение роли Apache](img/Task_3_1.png)

**Проверка работы веб-сервера в браузере:**
![Веб-страница с характеристиками сервера](img/Task_3_2.png)
