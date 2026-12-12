

### Допишите playbook: нужно сделать ещё один play, который устанавливает и настраивает LightHouse.
```
- name: Install and setup Lighthouse
  hosts: lighthouse
  become: true
  tasks:
    - name: Prepare unzip and Nginx
      ansible.builtin.apt:
        name:
          - unzip
          - nginx
        state: present
        update_cache: true
    - name: Create Lighthouse dir
      ansible.builtin.file:
        path: "/var/www/lighthouse"
        state: directory
        owner: www-data
        group: www-data
        mode: "0755"
    - name: Download Lighthouse archive
      ansible.builtin.get_url:
        url: "https://github.com/VKCOM/lighthouse/archive/refs/heads/master.zip"
        dest: "/tmp/lighthouse.zip"
        mode: "0644"
    - name: Unarchive lighthouse
      ansible.builtin.unarchive:
        src: "/tmp/lighthouse.zip"
        dest: "/var/www/lighthouse"
        remote_src: true
        creates: /var/www/lighthouse/lighthouse-master/index.html
    - name: Remove default Nginx congig
      ansible.builtin.file:
        path: /etc/nginx/sites-enabled/default
        state: absent
      notify: Reload Nginx

    - name: Apply Lighthouse Nginx config from template
      ansible.builtin.template:
        src: lighthouse.conf.j2
        dest: /etc/nginx/sites-available/lighthouse.conf
        mode: "0644"
      notify: Reload Nginx

    - name: Enable Lighthouse Nginx site
      ansible.builtin.file:
        src: /etc/nginx/sites-available/lighthouse.conf
        dest: /etc/nginx/sites-enabled/lighthouse.conf
        state: link
      notify: Reload Nginx
    - name: Ensure Nginx running & enabled
      ansible.builtin.systemd:
        name: nginx
        state: started
        enabled: true
  handlers:
    - name: Reload Nginx
      ansible.builtin.systemd:
        name: nginx
        state: reloaded
```
---
### Подготовьте свой inventory-файл prod.yml
```
clickhouse:
  hosts:
    clickhouse-0:
      ansible_host: 153.51.168.101
lighthouse:
  hosts:
    lighthouse-0:
      ansible_host: 81.26.186.15
vector:
  hosts:
    vector-0:
      ansible_host: 81.26.180.54
```
---
### Запустите ansible-lint site.yml и исправьте ошибки, если они есть.
![lint](images/lint.png)
---
### Повторный запуск плейбука с флагом --diff
![diff](images/diff.png)
