# Route_rule

**Правила маршрутизации для Clash / Mihomo** · [Каталог](Clash/) · [Подключение](Clash/README.md#setup) · [Проверка](Clash/README.md#check) · [GPL-3.0](LICENSE)

Выберите набор доменов или сетей и назначьте ему действие в конфигурации ядра. Один и тот же список можно использовать для разных маршрутов.

| Задача | По домену · `classical` | По сети · `ipcidr` |
| --- | --- | --- |
| ИИ и онлайн-инструменты | [AI](Clash/AI.yaml) | — |
| Discord | [Discord-domain](Clash/Discord-domain.yaml) | [Discord-ip](Clash/Discord-ip.yaml) |
| Telegram и WhatsApp | [Messengers](Clash/Messengers.yaml) | [proxy-ip](Clash/proxy-ip.yaml) |
| Разные сайты | [proxy-domain](Clash/proxy-domain.yaml) | — |
| Инфраструктура CDN | — | [IP-CIDR-CDN](Clash/IP-CIDR-CDN.yaml) |

> [!TIP]
> Для одного сервиса начните с доменов. Добавляйте IP-сети, когда соединение приходит без имени и вы проверили, кому ещё принадлежат адреса в диапазоне.

<details>
<summary><strong>Как выбрать набор для Discord</strong></summary>

Если в карточке соединения видно `gateway.discord.gg`, суффикс `discord.gg` из доменного списка подходит для проверки. При подключении непосредственно к IP сравните адрес с сетями в `Discord-ip.yaml`. В этот файл входят общие диапазоны облачных платформ, поэтому через выбранную группу могут пойти и другие сервисы.

<details>
<summary>⚙️ Где ядро принимает решение</summary>

```mermaid
flowchart TD
    A["Соединение дошло до ядра"] --> B{"Есть совпадение выше RULE-SET?"}
    B -->|Да| C["Действие более раннего правила"]
    B -->|Нет| D{"Совпадение в наборе?"}
    D -->|Да| E["Действие RULE-SET"]
    D -->|Нет| F["Следующее правило"]
    style E fill:#115e59,color:#fff
```

В режиме `rule` порядок задаёт секция `rules`. На роутере сначала проверьте, попало ли подключение в ядро. При обходе на уровне ОС правила ядра не участвуют. [Пример для ASClash и проверка результата](Clash/README.md#check).

</details>

</details>
