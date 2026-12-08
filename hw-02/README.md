# Домашнее задание к занятию 2 «Работа с Playbook»


1. Подготовьте свой inventory-файл `prod.yml`.
![image-1](images/task-1.png)
2. Допишите playbook: нужно сделать ещё один play, который устанавливает и настраивает [vector](https://vector.dev). Конфигурация vector должна деплоиться через template файл jinja2. От вас не требуется использовать все возможности шаблонизатора, просто вставьте стандартный конфиг в template файл. Информация по шаблонам по [ссылке](https://www.dmosk.ru/instruktions.php?object=ansible-nginx-install). не забудьте сделать handler на перезапуск vector в случае изменения конфигурации!
3. При создании tasks рекомендую использовать модули: `get_url`, `template`, `unarchive`, `file`.
4. Tasks должны: скачать дистрибутив нужной версии, выполнить распаковку в выбранную директорию, установить vector.
```

- name: Install and setup Vector
  hosts: vector
  become: true
  tasks:
    - name: Prepare vector dirs
      ansible.builtin.file:
        path: "{{ item }}"
        state: directory
        mode: "0755"
      loop:
        - "{{ vector_install_dir }}"
        - "{{ vector_config_dir }}"
        - "{{ vector_data_dir }}"
    - name: Download vector distr
      ansible.builtin.get_url:
        url: "https://packages.timber.io/vector/{{ vector_version }}/vector-{{ vector_version }}-{{ vector_arch }}.tar.gz"
        dest: "/tmp/vector-{{ vector_version }}.tar.gz"
        mode: "0644"
    - name: Unpack vector archive
      ansible.builtin.unarchive:
        src: "/tmp/vector-{{ vector_version }}.tar.gz"
        dest: "{{ vector_install_dir }}"
        remote_src: true
        extra_opts: ["--strip-components=2"]
        creates: "{{ vector_install_dir }}/bin/vector"
    - name: Setup vector template
      ansible.builtin.template:
        src: "templates/vector.yml.j2"
        dest: "{{ vector_config_dir }}/vector.yaml"
        mode: "0644"
      notify: Restart vector
    - name: Create service file
      ansible.builtin.template:
        src: "templates/vector.service.j2"
        dest: "/etc/systemd/system/vector.service"
        mode: "0644"
      notify: Restart vector
    - name: Create vector service 2
      ansible.builtin.systemd:
        name: vector
        state: started
        enabled: true
        daemon_reload: true
  handlers:
    - name: Restart vector
      ansible.builtin.systemd:
        name: vector
        state: restarted
        daemon_reload: true
```

5. Запустите `ansible-lint site.yml` и исправьте ошибки, если они есть.
![image-5](images/task-5.png)
6. Попробуйте запустить playbook на этом окружении с флагом `--check`.
```
maks@MacBook-Air hw-02 % ansible-playbook -i playbook/inventory/prod.yml playbook/site.yml --check

PLAY [Install Clickhouse] **********************************************************************************************

TASK [Gathering Facts] *************************************************************************************************
ok: [clickhouse-0]

TASK [Get clickhouse distrib] ******************************************************************************************
changed: [clickhouse-0] => (item=clickhouse-client)
changed: [clickhouse-0] => (item=clickhouse-server)
[ERROR]: Task failed: Module failed: Request failed with msg HTTP Error 404: Not Found
Origin: /Users/maks/Documents/Netology/Ansible/hw-02/playbook/site.yml:13:11

11     - name: Download clickhouse
12       block:
13         - name: Get clickhouse distrib
             ^ column 11

failed: [clickhouse-0] (item=clickhouse-common-static) => {"ansible_loop_var": "item", "changed": false, "dest": "./clickhouse-common-static-22.3.3.44.rpm", "elapsed": 0, "item": "clickhouse-common-static", "msg": "Request failed with msg HTTP Error 404: Not Found", "response": "HTTP Error 404: Not Found", "status_code": 404, "url": "https://packages.clickhouse.com/rpm/stable/clickhouse-common-static-22.3.3.44.noarch.rpm"}

TASK [Get clickhouse distrib] ******************************************************************************************
changed: [clickhouse-0]

TASK [Install clickhouse packages] *************************************************************************************
[ERROR]: Task failed: Module failed: Error occurred attempting remote rpm operation: Could not open: clickhouse-common-static-22.3.3.44.rpm clickhouse-client-22.3.3.44.rpm clickhouse-server-22.3.3.44.rpm
Origin: /Users/maks/Documents/Netology/Ansible/hw-02/playbook/site.yml:25:7

23             dest: "./clickhouse-common-static-{{ clickhouse_version }}.rpm"
24             mode: "0644"
25     - name: Install clickhouse packages
         ^ column 7

fatal: [clickhouse-0]: FAILED! => {"changed": false, "msg": "Error occurred attempting remote rpm operation: Could not open: clickhouse-common-static-22.3.3.44.rpm clickhouse-client-22.3.3.44.rpm clickhouse-server-22.3.3.44.rpm", "rc": 1, "results": []}

PLAY RECAP *************************************************************************************************************
clickhouse-0               : ok=2    changed=1    unreachable=0    failed=1    skipped=0    rescued=1    ignored=0   
```

7. Запустите playbook на `prod.yml` окружении с флагом `--diff`. Убедитесь, что изменения на системе произведены.
```
maks@MacBook-Air hw-02 % ansible-playbook -i playbook/inventory/prod.yml playbook/site.yml --diff 

PLAY [Install Clickhouse] **********************************************************************************************

TASK [Gathering Facts] *************************************************************************************************
ok: [clickhouse-0]

TASK [Get clickhouse distrib] ******************************************************************************************
changed: [clickhouse-0] => (item=clickhouse-client)
changed: [clickhouse-0] => (item=clickhouse-server)
[ERROR]: Task failed: Module failed: Request failed with msg HTTP Error 404: Not Found
Origin: /Users/maks/Documents/Netology/Ansible/hw-02/playbook/site.yml:13:11

11     - name: Download clickhouse
12       block:
13         - name: Get clickhouse distrib
             ^ column 11

failed: [clickhouse-0] (item=clickhouse-common-static) => {"ansible_loop_var": "item", "changed": false, "dest": "./clickhouse-common-static-22.3.3.44.rpm", "elapsed": 0, "item": "clickhouse-common-static", "msg": "Request failed with msg HTTP Error 404: Not Found", "response": "HTTP Error 404: Not Found", "status_code": 404, "url": "https://packages.clickhouse.com/rpm/stable/clickhouse-common-static-22.3.3.44.noarch.rpm"}

TASK [Get clickhouse distrib] ******************************************************************************************
changed: [clickhouse-0]

TASK [Install clickhouse packages] *************************************************************************************
changed: [clickhouse-0]

TASK [Flush handlers] **************************************************************************************************

RUNNING HANDLER [Start clickhouse service] *****************************************************************************
changed: [clickhouse-0]

TASK [Create database] *************************************************************************************************
[ERROR]: Task failed: Module failed: A 'failed_when' expression evaluated to 'True'.
Origin: /Users/maks/Documents/Netology/Ansible/hw-02/playbook/site.yml:36:7

34     - name: Flush handlers
35       ansible.builtin.meta: flush_handlers
36     - name: Create database
         ^ column 7

fatal: [clickhouse-0]: FAILED! => {"changed": false, "changed_when_result": false, "cmd": ["clickhouse-client", "-q", "create database logs;"], "delta": "0:00:00.507284", "end": "2026-12-08 22:01:30.667171", "failed_when_result": true, "failed_when_suppressed_exception": "(traceback unavailable)", "msg": "The command exited with a non-zero return code.", "rc": 210, "start": "2026-12-08 22:01:30.159887", "stderr": "Code: 210. DB::NetException: Connection refused (localhost:9000). (NETWORK_ERROR)", "stderr_lines": ["Code: 210. DB::NetException: Connection refused (localhost:9000). (NETWORK_ERROR)"], "stdout": "", "stdout_lines": []}

PLAY RECAP *************************************************************************************************************
clickhouse-0               : ok=4    changed=3    unreachable=0    failed=1    skipped=0    rescued=1    ignored=0   
```

8. Повторно запустите playbook с флагом `--diff` и убедитесь, что playbook идемпотентен.
```
maks@MacBook-Air hw-02 % ansible-playbook -i playbook/inventory/prod.yml playbook/site.yml --diff

PLAY [Install Clickhouse] **********************************************************************************************

TASK [Gathering Facts] *************************************************************************************************
ok: [clickhouse-0]

TASK [Get clickhouse distrib] ******************************************************************************************
ok: [clickhouse-0] => (item=clickhouse-client)
ok: [clickhouse-0] => (item=clickhouse-server)
[ERROR]: Task failed: Module failed: Request failed with msg HTTP Error 404: Not Found
Origin: /Users/maks/Documents/Netology/Ansible/hw-02/playbook/site.yml:13:11

11     - name: Download clickhouse
12       block:
13         - name: Get clickhouse distrib
             ^ column 11

failed: [clickhouse-0] (item=clickhouse-common-static) => {"ansible_loop_var": "item", "changed": false, "dest": "./clickhouse-common-static-22.3.3.44.rpm", "elapsed": 0, "gid": 1000, "group": "mmr", "item": "clickhouse-common-static", "mode": "0644", "msg": "Request failed with msg HTTP Error 404: Not Found", "owner": "mmr", "response": "HTTP Error 404: Not Found", "secontext": "unconfined_u:object_r:user_home_t:s0", "size": 246310036, "state": "file", "status_code": 404, "uid": 1000, "url": "https://packages.clickhouse.com/rpm/stable/clickhouse-common-static-22.3.3.44.noarch.rpm"}

TASK [Get clickhouse distrib] ******************************************************************************************
ok: [clickhouse-0]

TASK [Install clickhouse packages] *************************************************************************************
ok: [clickhouse-0]

TASK [Flush handlers] **************************************************************************************************

TASK [Create database] *************************************************************************************************
ok: [clickhouse-0]

PLAY [Install and setup Vector] ****************************************************************************************

TASK [Gathering Facts] *************************************************************************************************
ok: [vector-0]

TASK [Prepare vector dirs] *********************************************************************************************
ok: [vector-0] => (item=/opt/vector)
ok: [vector-0] => (item=/etc/vector)
ok: [vector-0] => (item=/var/lib/vector)

TASK [Download vector distr] *******************************************************************************************
ok: [vector-0]

TASK [Unpack vector archive] *******************************************************************************************
skipping: [vector-0]

TASK [Setup vector template] *******************************************************************************************
ok: [vector-0]

TASK [Create service file] *********************************************************************************************
ok: [vector-0]

TASK [Create vector service 2] *****************************************************************************************
ok: [vector-0]

PLAY RECAP *************************************************************************************************************
clickhouse-0               : ok=4    changed=0    unreachable=0    failed=0    skipped=0    rescued=1    ignored=0   
vector-0                   : ok=6    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0   
```
