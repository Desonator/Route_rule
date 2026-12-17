# Clash / Mihomo · подключение списков

[← Каталог наборов](../README.md) · [Пример YAML](#setup) · [Диагностика](#check)

Все файлы содержат YAML со списком `payload`. Для доменных правил с указанием типа используйте `behavior: classical`. Для записей вида `5.28.192.0/18` используйте `behavior: ipcidr`.

<a id="setup"></a>

## Два набора для Discord

Добавьте провайдеры в существующий `rule-providers`, а строки `RULE-SET` поместите в `rules` выше общего `MATCH`. Замените `VPN` именем своей группы. Для подключения только по доменам оставьте первый провайдер и первое правило.

```yaml
rule-providers:
  discord-domains:
    type: http
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/Desonator/Route_rule/main/Clash/Discord-domain.yaml
    path: ./rule-providers/discord-domains.yaml
    interval: 86400
  discord-networks:
    type: http
    behavior: ipcidr
    format: yaml
    url: https://raw.githubusercontent.com/Desonator/Route_rule/main/Clash/Discord-ip.yaml
    path: ./rule-providers/discord-networks.yaml
    interval: 86400

rules:
  - RULE-SET,discord-domains,VPN
  - RULE-SET,discord-networks,VPN,no-resolve
```

<details>
<summary><strong>Как адаптировать пример под другие файлы</strong></summary>

| Файлы | Как проверяется совпадение |
| --- | --- |
| [AI](AI.yaml), [Messengers](Messengers.yaml), [proxy-domain](proxy-domain.yaml), [Discord-domain](Discord-domain.yaml) | `DOMAIN` проверяет точное имя, `DOMAIN-SUFFIX` — домен и его поддомены, `DOMAIN-KEYWORD` — подстроку в имени. |
| [Discord-ip](Discord-ip.yaml), [proxy-ip](proxy-ip.yaml), [IP-CIDR-CDN](IP-CIDR-CDN.yaml) | Проверяется принадлежность адреса сети. Совпадение с CDN не устанавливает, каким приложением создан запрос. |

Для каждого нового набора задайте отдельное имя и путь, замените имя файла в URL с учётом регистра. В примере `interval` равен суткам. `no-resolve` позволяет проверить уже известный IP без дополнительного DNS-запроса ради этого правила.

<details>
<summary>⚙️ Загрузка, файловая система и порядок обработки</summary>

Ядро загружает данные по `url` и использует `path` для локальной копии. Проверьте доступ к GitHub с устройства, где работает ядро, и права процесса на каталог провайдеров. Ссылка на `main` отслеживает изменения списка. Для воспроизводимого теста замените `main` в URL идентификатором нужного коммита.

В ASClash при выборочном перехвате поддерживаемые IP-CIDR из правил и используемых провайдеров участвуют в автоматическом формировании внутренних списков. Управляйте перехватом через конфигурацию ядра. Доменный набор сам по себе не задаёт диапазон IPv4 для nftables.

</details>

</details>

<a id="check"></a>

## Проверка нового подключения

1. После применения профиля найдите оба имени провайдеров в панели ядра. Проверьте загрузку и число записей.
2. Откройте новое соединение и найдите в карточке сработавшее правило и цепочку прокси.
3. Если выбрано другое правило, проверьте его положение относительно `RULE-SET`. Если записи совсем нет, проверьте попадание трафика в ядро.

<details>
<summary>⚙️ Что проверить на OpenWrt с ASClash</summary>

В «Статусе» сравните источник IP-CIDR и условия AND, в «Диагностике» — последний цикл применения. Через SSH можно посмотреть действующие наборы и сообщения службы.

```sh
nft list table inet clash
logread | grep 'clash-rules' | tail -30
```

Счётчики nftables помогают проверить перехват. Для определения конечного маршрута смотрите карточку соединения ядра. [Документация ASClash](https://github.com/Desonator/ASClash).

</details>
