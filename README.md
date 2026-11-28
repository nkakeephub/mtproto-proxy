> [!IMPORTANT]
> Этот проект предназначен только для **личного использования**.  
> Данный материал создан *исключительно в образовательных целях*.  
> Автор не несёт ответственности за возможные последствия использования.  
> Применяйте только в рамках законного тестирования и легальных задач.

**Настраиваем MTProto прокси с Fake TLS**


Проверка обновлений && установка обновлений
```
sudo apt update && sudo apt full-upgrade -y && sudo apt autoremove -y
```

Установка
```
apt install fail2ban -y
```

Конфигурация (Создание jail.local)
По умолчанию настройки хранятся в файле /etc/etc/fail2ban/jail.conf. Этот файл нельзя редактировать напрямую, так как он заменяется при обновлении программы. Вместо этого создайте локальную копию:

```
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
```

Теперь откройте созданный файл /etc/fail2ban/jail.local в текстовом редакторе (например, nano):

```
sudo nano /etc/fail2ban/jail.local
```

Альтернатива: Очистить файл в один клик без Nano

Если вы хотите полностью очистить файл и сразу записать туда правильные настройки (без необходимости нажимать кнопки удаления внутри редактора), просто вставьте в консоль эту команду. Она сама всё сотрет и запишет идеальный конфиг:

```
sudo bash -c 'cat << EOF > /etc/fail2ban/jail.local
[DEFAULT]
bantime = 1d
ignoreip = 127.0.0.1/8 ::1

[sshd]
enabled = true
port = ssh
filter = sshd
logpath = %(sshd_log)s
maxretry = 3
bantime = 1d
EOF'
```

Проверка статуса (должна загореться зеленая надпись active (running)):bash

```
sudo systemctl status fail2ban
```

Если статус active (running):
Значит, всё в порядке! Теперь команда проверки забаненных ботов сработает без ошибок:

```
sudo fail2ban-client status sshd
```

Проверяем файл конфигурации на ошибки
Эта команда проверит, правильно ли написан ваш файл jail.local и нет ли там опечаток:

```
sudo fail2ban-client --test
```

Запускаем службу заново

```
sudo systemctl restart fail2ban
```
Эта команда следит за действиями ботов (атакующих) в реальном времени.

```
sudo tail -f /var/log/auth.log | grep -E "Failed|Invalid"
```

Эта команда следит за работой защитника (Fail2ban) в реальном времени.

```
sudo tail -f /var/log/fail2ban.log
```

Ставим MTproxy
```
bash <(curl -s "https://raw.githubusercontent.com/nkakeephub/mtproto-proxy/main/start-mtproxy.sh")
```

Проверяем работает ли MTproxy

    sudo docker ps

В ответе мы должны увидеть STATUS UP
