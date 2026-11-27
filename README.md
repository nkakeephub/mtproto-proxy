> [!IMPORTANT]
> Этот проект предназначен только для **личного использования**.  
> Данный материал создан *исключительно в образовательных целях*.  
> Автор не несёт ответственности за возможные последствия использования.  
> Применяйте только в рамках законного тестирования и легальных задач.

**Настраиваем MTProto прокси с Fake TLS**


Проверка обновлений && установка обновлений
```
sudo apt update && sudo apt upgrade -y
```

Ставим MTproxy
```
bash <(curl -s "https://raw.githubusercontent.com/nkakeephub/mtproto-proxy/main/start-mtproxy.sh")
```

Проверяем работает ли MTproxy

    sudo docker ps

В ответе мы должны увидеть STATUS UP
https://t.me/proxy?server=31.56.117.141&port=9443&secret=eea8b01261a6353f43351f10e51522a9
