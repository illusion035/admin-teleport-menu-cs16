# Админ меню за телепорт за CS 1.6 – AMXX плъгин

[English](README.md) | **Български**

Телепортирай се до играч или го доведи при теб от едно меню, после върни всеки на мястото му с един клик. За админи на Counter-Strike 1.6 сървъри.

**Безплатен, с включен сорс код (`.sma`).**

<p align="center">
  <a href="https://codestrike.store/bg/resource/amxx-admin-teleport-menu"><img src="https://codestrike.store/uploads/resources/amxx-admin-teleport-menu_1768829339.png" alt="Плъгин Admin Teleport Menu" width="640"></a>
</p>

> Тук е само документацията. Файловете са на [страницата на продукта](https://codestrike.store/bg/resource/amxx-admin-teleport-menu). Изтеглянето е безплатно и иска безплатен профил.

## ✨ Възможности

- **Телепорт до играч** – намира безопасно място до него
- **Довеждане на играч** при теб
- **Връщане** – връща теб или играча точно на предишното място
- **Пази посоката, скоростта и клякането**, така че никой не засяда във вентилация
- **Режим „призрак“** – 2 секунди след телепорт играчите минават един през друг
- **Проверки** – пропуска ботовете и проверява дали играчът е жив

## 📋 Изисквания

- AMX Mod X **1.8.2 или по-нов**
- Модули `fakemeta` и `hamsandwich`

## 🚀 Инсталация

1. [Изтегли плъгина](https://codestrike.store/bg/resource/amxx-admin-teleport-menu)
2. Компилирай `admin_teleport_menu.sma` и качи `admin_teleport_menu.amxx` в `addons/amxmodx/plugins/`
3. Добави `admin_teleport_menu.amxx` в `addons/amxmodx/configs/plugins.ini`
4. Рестартирай сървъра или смени картата

## 🎮 Използване

| Команда или настройка | Какво прави |
|---|---|
| `/tp` в чата | Отваря менюто; нужен е флаг `ADMIN_BAN` |
| `tp_nocollision_on_return` | Режим „призрак“ след телепорт: `1` включен (по подразбиране), `0` изключен |

Режимът „призрак“ не е noclip: стените и предметите пак спират играча.

## 🔗 Връзки

- [Изтегляне и пълна документация](https://codestrike.store/bg/resource/amxx-admin-teleport-menu)
- [Още плъгини за CS 1.6](https://codestrike.store/bg/resources/cs16-amxx-plugins)

Направено от **illusion @ [CodeStrike.STORE](https://codestrike.store/bg/)**
