# Русский языковой пакет для [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/russian?color=success&label=stable)](https://packagist.org/packages/flarum-lang/russian)
[![License](https://img.shields.io/packagist/l/flarum-lang/russian)](https://packagist.org/packages/flarum-lang/russian)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/russian)](https://packagist.org/packages/flarum-lang/russian/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/russian)](https://packagist.org/packages/flarum-lang/russian/stats)

Русский перевод Flarum и популярных расширений ([полный список](#статус-перевода)). Требуется Flarum <!-- flarum-version-start -->`1.8.0`<!-- flarum-version-stop --> или новее.

[Read in English](https://github.com/flarum-lang/russian/blob/main/README.md)

<!-- flarum-lines-start -->

Вы просматриваете языковой пакет для **Flarum 1.x**. Узнать, какую версию использует ваш форум, можно на главной странице панели администратора.

Ваш форум использует Flarum 2.x? [Перейти к языковому пакету для Flarum 2.x](https://github.com/flarum-lang/russian/tree/2.x).

<!-- flarum-lines-stop -->


## Перевод

**[Переводить на русский в Weblate](https://weblate.rob006.net/languages/ru/flarum/)**

Переводы делаются в Weblate, уметь программировать или знать Git не нужно. Также можно открыть pull request в [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/master) (ветка `master`, каталог `translations/ru/`). Не редактируйте файлы перевода в этом репозитории: они создаются автоматически, и ваши изменения будут перезаписаны.


## Сопровождающие

<!-- maintainers-start -->

Этот языковой пакет сопровождают: [@KaiKimera](https://github.com/KaiKimera). Новые версии публикуются после одобрения сопровождающим или автоматически примерно через неделю, если никто не ответит.

<!-- maintainers-stop -->


## Установка

С помощью [Composer](https://getcomposer.org/), в каталоге вашего форума:

<!-- install-command-start -->

```console
composer require "flarum-lang/russian:*"
```

<!-- install-command-stop -->

С помощью [Extension Manager](https://github.com/flarum/extension-manager): найдите `flarum-lang/russian` в панели администратора и установите.

Затем включите языковой пакет в панели администратора. На странице *Основные* (*Basics*) его можно выбрать языком по умолчанию.


## Обновление

```console
composer update flarum-lang/russian
php flarum cache:clear
```

После обновления через Extension Manager очистите кэш в панели администратора: откройте меню *Инструменты* (*Tools*) на главной странице и выберите *Очистить кэш* (*Clear Cache*).


## Нестабильная версия

Нестабильная версия содержит самые новые переводы, ещё не проверенные и не выпущенные. Установите её с помощью Composer:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/russian:1.x-dev|2.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

Чтобы вернуться к стабильным версиям, выполните команду из раздела [Установка](#установка) и очистите кэш.


## Проблемы и предложения

Сообщайте о них на [GitHub](https://github.com/flarum-lang/russian/issues) или на [форуме](https://discuss.flarum.org/d/1545).


## Статус перевода

### Ядро Flarum

| Компонент | Статус |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/core/ru/) |
| Validation | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/validation/ru/) |

### Официальные расширения

<!-- flarum-extensions-list-start -->

| Расширение | Статус |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-akismet/ru/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-approval/ru/) |
| [`flarum/audit`](https://github.com/flarum/audit) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/flarum-audit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-audit/ru/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-bbcode/ru/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-emoji/ru/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-extension-manager/ru/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-flags/ru/) |
| [`flarum/gdpr`](https://github.com/flarum/gdpr) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/flarum-gdpr/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-gdpr/ru/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-likes/ru/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-lock/ru/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-markdown/ru/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-mentions/ru/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-nicknames/ru/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-pusher/ru/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-statistics/ru/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-sticky/ru/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-subscriptions/ru/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-suspend/ru/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-tags/ru/) |

<!-- flarum-extensions-list-stop -->

### Расширения Friends of Flarum

<!-- fof-extensions-list-start -->

| Расширение | Статус |
| --- | --- |
| [`fof/analytics`](https://github.com/FriendsOfFlarum/analytics) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-analytics/ru/) |
| [`fof/anti-spam`](https://github.com/FriendsOfFlarum/anti-spam) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-anti-spam/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-anti-spam/ru/) |
| [`fof/author-change`](https://github.com/FriendsOfFlarum/author-change) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-author-change/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-author-change/ru/) |
| [`fof/badges`](https://github.com/FriendsOfFlarum/badges) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-badges/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-badges/ru/) |
| [`fof/ban-ips`](https://github.com/FriendsOfFlarum/ban-ips) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-ban-ips/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-ban-ips/ru/) |
| [`fof/best-answer`](https://github.com/FriendsOfFlarum/best-answer) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-best-answer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-best-answer/ru/) |
| [`fof/blog`](https://github.com/FriendsOfFlarum/blog) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-blog/ru/) |
| [`fof/bookmarks`](https://github.com/FriendsOfFlarum/bookmarks) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-bookmarks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-bookmarks/ru/) |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-byobu/ru/) |
| [`fof/categories`](https://github.com/FriendsOfFlarum/categories) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-categories/ru/) |
| [`fof/checklist`](https://github.com/FriendsOfFlarum/checklist) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-checklist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-checklist/ru/) |
| [`fof/clockwork`](https://github.com/FriendsOfFlarum/clockwork) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-clockwork/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-clockwork/ru/) |
| [`fof/cookie-consent`](https://github.com/FriendsOfFlarum/cookie-consent) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-cookie-consent/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-cookie-consent/ru/) |
| [`fof/custom-footer`](https://github.com/FriendsOfFlarum/custom-footer) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-custom-footer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-custom-footer/ru/) |
| [`fof/default-group`](https://github.com/FriendsOfFlarum/default-group) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-default-group/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-default-group/ru/) |
| [`fof/default-user-preferences`](https://github.com/FriendsOfFlarum/default-user-preferences) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-default-user-preferences/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-default-user-preferences/ru/) |
| [`fof/discussion-language`](https://github.com/FriendsOfFlarum/discussion-language) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-discussion-language/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-language/ru/) |
| [`fof/discussion-templates`](https://github.com/FriendsOfFlarum/discussion-templates) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-discussion-templates/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-templates/ru/) |
| [`fof/discussion-thumbnail`](https://github.com/FriendsOfFlarum/discussion-thumbnail) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-discussion-thumbnail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-thumbnail/ru/) |
| [`fof/discussion-views`](https://github.com/FriendsOfFlarum/discussion-views) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-views/ru/) |
| [`fof/disposable-emails`](https://github.com/FriendsOfFlarum/disposable-emails) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-disposable-emails/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-disposable-emails/ru/) |
| [`fof/doorman`](https://github.com/FriendsOfFlarum/doorman) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-doorman/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-doorman/ru/) |
| [`fof/drafts`](https://github.com/FriendsOfFlarum/drafts) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-drafts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-drafts/ru/) |
| [`fof/filter`](https://github.com/FriendsOfFlarum/filter) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-filter/ru/) |
| [`fof/follow-tags`](https://github.com/FriendsOfFlarum/follow-tags) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-follow-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-follow-tags/ru/) |
| [`fof/formatting`](https://github.com/FriendsOfFlarum/formatting) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-formatting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-formatting/ru/) |
| [`fof/forum-statistics-widget`](https://github.com/FriendsOfFlarum/forum-statistics-widget) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-forum-statistics-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-forum-statistics-widget/ru/) |
| [`fof/forum-stats-widget`](https://github.com/FriendsOfFlarum/forum-stats-widget) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-forum-stats-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-forum-stats-widget/ru/) |
| [`fof/forum-widgets-core`](https://github.com/FriendsOfFlarum/forum-widgets-core) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-forum-widgets-core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-forum-widgets-core/ru/) |
| [`fof/frontpage`](https://github.com/FriendsOfFlarum/frontpage) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-frontpage/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-frontpage/ru/) |
| [`fof/gamification`](https://github.com/FriendsOfFlarum/gamification) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-gamification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-gamification/ru/) |
| [`fof/geoip`](https://github.com/FriendsOfFlarum/geoip) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-geoip/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-geoip/ru/) |
| [`fof/github-sponsors`](https://github.com/FriendsOfFlarum/github-sponsors) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-github-sponsors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-github-sponsors/ru/) |
| [`fof/horizon`](https://github.com/FriendsOfFlarum/horizon) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-horizon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-horizon/ru/) |
| [`fof/html-errors`](https://github.com/FriendsOfFlarum/html-errors) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-html-errors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-html-errors/ru/) |
| [`fof/ignore-users`](https://github.com/FriendsOfFlarum/ignore-users) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-ignore-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-ignore-users/ru/) |
| [`fof/impersonate`](https://github.com/FriendsOfFlarum/impersonate) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-impersonate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-impersonate/ru/) |
| [`fof/linguist`](https://github.com/FriendsOfFlarum/linguist) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-linguist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-linguist/ru/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-links/ru/) |
| [`fof/mailing`](https://github.com/FriendsOfFlarum/mailing) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-mailing/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-mailing/ru/) |
| [`fof/mason`](https://github.com/FriendsOfFlarum/mason) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-mason/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-mason/ru/) |
| [`fof/masquerade`](https://github.com/FriendsOfFlarum/masquerade) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-masquerade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-masquerade/ru/) |
| [`fof/merge-discussions`](https://github.com/FriendsOfFlarum/merge-discussions) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-merge-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-merge-discussions/ru/) |
| [`fof/moderator-notes`](https://github.com/FriendsOfFlarum/moderator-notes) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-moderator-notes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-moderator-notes/ru/) |
| [`fof/moderator-warnings`](https://github.com/FriendsOfFlarum/moderator-warnings) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-moderator-warnings/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-moderator-warnings/ru/) |
| [`fof/move-posts`](https://github.com/FriendsOfFlarum/move-posts) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-move-posts/ru/) |
| [`fof/news-widget`](https://github.com/FriendsOfFlarum/news-widget) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-news-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-news-widget/ru/) |
| [`fof/nightmode`](https://github.com/FriendsOfFlarum/nightmode) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-nightmode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-nightmode/ru/) |
| [`fof/oauth`](https://github.com/FriendsOfFlarum/oauth) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-oauth/ru/) |
| [`fof/online-users-widget`](https://github.com/FriendsOfFlarum/online-users-widget) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-online-users-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-online-users-widget/ru/) |
| [`fof/open-collective`](https://github.com/FriendsOfFlarum/open-collective) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-open-collective/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-open-collective/ru/) |
| [`fof/pages`](https://github.com/FriendsOfFlarum/pages) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-pages/ru/) |
| [`fof/passport`](https://github.com/FriendsOfFlarum/passport) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-passport/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-passport/ru/) |
| [`fof/photoswipe`](https://github.com/FriendsOfFlarum/photoswipe) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-photoswipe/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-photoswipe/ru/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-polls/ru/) |
| [`fof/pretty-mail`](https://github.com/FriendsOfFlarum/pretty-mail) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-pretty-mail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-pretty-mail/ru/) |
| [`fof/prevent-necrobumping`](https://github.com/FriendsOfFlarum/prevent-necrobumping) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-prevent-necrobumping/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-prevent-necrobumping/ru/) |
| [`fof/profile-image-crop`](https://github.com/FriendsOfFlarum/profile-image-crop) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-profile-image-crop/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-profile-image-crop/ru/) |
| [`fof/pwa`](https://github.com/FriendsOfFlarum/pwa) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-pwa/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-pwa/ru/) |
| [`fof/pwned-passwords`](https://github.com/FriendsOfFlarum/pwned-passwords) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-pwned-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-pwned-passwords/ru/) |
| [`fof/reactions`](https://github.com/FriendsOfFlarum/reactions) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-reactions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-reactions/ru/) |
| [`fof/recaptcha`](https://github.com/FriendsOfFlarum/recaptcha) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-recaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-recaptcha/ru/) |
| [`fof/rich-text`](https://github.com/FriendsOfFlarum/rich-text) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-rich-text/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-rich-text/ru/) |
| [`fof/secure-https`](https://github.com/FriendsOfFlarum/secure-https) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-secure-https/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-secure-https/ru/) |
| [`fof/sentry`](https://github.com/FriendsOfFlarum/sentry) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-sentry/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-sentry/ru/) |
| [`fof/seo`](https://github.com/FriendsOfFlarum/seo) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-seo/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-seo/ru/) |
| [`fof/share-social`](https://github.com/FriendsOfFlarum/share-social) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-share-social/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-share-social/ru/) |
| [`fof/signature`](https://github.com/FriendsOfFlarum/signature) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-signature/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-signature/ru/) |
| [`fof/sitemap`](https://github.com/FriendsOfFlarum/sitemap) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-sitemap/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-sitemap/ru/) |
| [`fof/socialprofile`](https://github.com/FriendsOfFlarum/socialprofile) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-socialprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-socialprofile/ru/) |
| [`fof/split`](https://github.com/FriendsOfFlarum/split) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-split/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-split/ru/) |
| [`fof/subscribed`](https://github.com/FriendsOfFlarum/subscribed) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-subscribed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-subscribed/ru/) |
| [`fof/synopsis`](https://github.com/FriendsOfFlarum/synopsis) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-synopsis/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-synopsis/ru/) |
| [`fof/terms`](https://github.com/FriendsOfFlarum/terms) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-terms/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-terms/ru/) |
| [`fof/top-posters-widget`](https://github.com/FriendsOfFlarum/top-posters-widget) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-top-posters-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-top-posters-widget/ru/) |
| [`fof/upgrade-advisor`](https://github.com/FriendsOfFlarum/upgrade-advisor) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-upgrade-advisor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-upgrade-advisor/ru/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-upload/ru/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-user-bio/ru/) |
| [`fof/user-directory`](https://github.com/FriendsOfFlarum/user-directory) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-user-directory/ru/) |
| [`fof/usercard-stats`](https://github.com/FriendsOfFlarum/usercard-stats) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-usercard-stats/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-usercard-stats/ru/) |
| [`fof/username-request`](https://github.com/FriendsOfFlarum/username-request) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-username-request/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-username-request/ru/) |
| [`fof/webhooks`](https://github.com/FriendsOfFlarum/webhooks) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/fof-webhooks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-webhooks/ru/) |

<!-- fof-extensions-list-stop -->

### Расширения сообщества

<!-- various-extensions-list-start -->

| Расширение | Статус |
| --- | --- |
| [`acpl/flarum-lscache`](https://github.com/android-com-pl/flarum-lscache) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/acpl-lscache/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-lscache/ru/) |
| [`acpl/mobile-tab`](https://github.com/android-com-pl/mobile-tab) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/acpl-mobile-tab/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-mobile-tab/ru/) |
| [`acpl/my-tags`](https://github.com/android-com-pl/my-tags) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/acpl-my-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-my-tags/ru/) |
| [`akr/chevereto`](https://github.com/AKR-Developers/flarum-chevereto) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/akr-chevereto/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/akr-chevereto/ru/) |
| [`antoinefr/flarum-ext-money`](https://github.com/AntoineFr/flarum-ext-money) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/antoinefr-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/antoinefr-money/ru/) |
| [`archlinux-de/flarum-click-image`](https://github.com/archlinux-de/flarum-click-image) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/archlinux-de-click-image/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/archlinux-de-click-image/ru/) |
| [`askvortsov/flarum-article-series`](https://github.com/askvortsov1/flarum-article-series) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/askvortsov-article-series/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-article-series/ru/) |
| [`askvortsov/flarum-auto-moderator`](https://github.com/askvortsov1/flarum-automod) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/askvortsov-auto-moderator/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-auto-moderator/ru/) |
| [`askvortsov/flarum-help-tags`](https://github.com/askvortsov1/flarum-help-tags) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/askvortsov-help-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-help-tags/ru/) |
| [`askvortsov/flarum-markdown-tables`](https://github.com/askvortsov1/flarum-markdown-tables) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/askvortsov-markdown-tables/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-markdown-tables/ru/) |
| [`askvortsov/flarum-pwa`](https://github.com/askvortsov1/flarum-pwa) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/askvortsov-pwa/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-pwa/ru/) |
| [`askvortsov/flarum-rich-text`](https://github.com/askvortsov1/flarum-rich-text) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/askvortsov-rich-text/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-rich-text/ru/) |
| [`askvortsov/flarum-saml`](https://github.com/askvortsov1/flarum-saml) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/askvortsov-saml/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-saml/ru/) |
| [`blomstra/conversations`](https://github.com/blomstra/flarum-ext-conversations) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/blomstra-conversations/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-conversations/ru/) |
| [`blomstra/database-queue`](https://github.com/blomstra/flarum-ext-database-queue) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/blomstra-database-queue/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-database-queue/ru/) |
| [`blomstra/flag-duplicates`](https://github.com/blomstra/flarum-ext-flag-duplicate) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/blomstra-flag-duplicates/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-flag-duplicates/ru/) |
| [`blomstra/fontawesome`](https://github.com/blomstra/flarum-ext-fontawesome) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/blomstra-fontawesome/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-fontawesome/ru/) |
| [`blomstra/mark-unread`](https://github.com/blomstra/flarum-ext-mark-unread) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/blomstra-mark-unread/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-mark-unread/ru/) |
| [`blomstra/search`](https://github.com/blomstra/flarum-ext-search) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/blomstra-search/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-search/ru/) |
| [`blomstra/secondary-tags-toggler`](https://github.com/blomstra/flarum-ext-secondary-tags-toggler) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/blomstra-secondary-tags-toggler/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-secondary-tags-toggler/ru/) |
| [`blomstra/sort-order-toggle`](https://github.com/blomstra/flarum-ext-sort-order-toggle) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/blomstra-sort-order-toggle/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-sort-order-toggle/ru/) |
| [`blomstra/trello`](https://github.com/blomstra/flarum-ext-trello) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/blomstra-trello/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-trello/ru/) |
| [`blomstra/welcome-login`](https://github.com/blomstra/flarum-ext-welcome-login) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/blomstra-welcome-login/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-welcome-login/ru/) |
| [`blt950/oauth-generic`](https://github.com/blt950/flarum-ext-oauth-generic) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/blt950-oauth-generic/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blt950-oauth-generic/ru/) |
| [`cadiducho/bbcode`](https://github.com/EdorasMinecraft/BBcode) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/cadiducho-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/cadiducho-bbcode/ru/) |
| [`cccyun/flarum-clogin-oauth`](https://github.com/netcccyun/flarum-clogin-oauth) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/cccyun-clogin-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/cccyun-clogin-oauth/ru/) |
| [`clarkwinkelmann/catch-the-fish`](https://github.com/clarkwinkelmann/catch-the-fish) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-catch-the-fish/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-catch-the-fish/ru/) |
| [`clarkwinkelmann/flarum-ext-anonymous-posting`](https://github.com/clarkwinkelmann/flarum-ext-anonymous-posting) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-anonymous-posting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-anonymous-posting/ru/) |
| [`clarkwinkelmann/flarum-ext-author-change`](https://github.com/clarkwinkelmann/flarum-ext-author-change) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-author-change/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-author-change/ru/) |
| [`clarkwinkelmann/flarum-ext-carving-contest`](https://github.com/clarkwinkelmann/flarum-ext-carving-contest) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-carving-contest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-carving-contest/ru/) |
| [`clarkwinkelmann/flarum-ext-clippy`](https://github.com/clarkwinkelmann/flarum-ext-clippy) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-clippy/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-clippy/ru/) |
| [`clarkwinkelmann/flarum-ext-collapsible-posts`](https://github.com/clarkwinkelmann/flarum-ext-collapsible-posts) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-collapsible-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-collapsible-posts/ru/) |
| [`clarkwinkelmann/flarum-ext-composer-page`](https://github.com/clarkwinkelmann/flarum-ext-composer-page) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-composer-page/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-composer-page/ru/) |
| [`clarkwinkelmann/flarum-ext-create-user-modal`](https://github.com/clarkwinkelmann/flarum-ext-create-user-modal) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-create-user-modal/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-create-user-modal/ru/) |
| [`clarkwinkelmann/flarum-ext-default-image-alt`](https://github.com/clarkwinkelmann/flarum-ext-default-image-alt) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-default-image-alt/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-default-image-alt/ru/) |
| [`clarkwinkelmann/flarum-ext-discussion-bookmarks`](https://github.com/clarkwinkelmann/flarum-ext-discussion-bookmarks) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-discussion-bookmarks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-discussion-bookmarks/ru/) |
| [`clarkwinkelmann/flarum-ext-discussion-open-position`](https://github.com/clarkwinkelmann/flarum-ext-discussion-open-position) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-discussion-open-position/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-discussion-open-position/ru/) |
| [`clarkwinkelmann/flarum-ext-email-as-display-name`](https://github.com/clarkwinkelmann/flarum-ext-email-as-display-name) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-email-as-display-name/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-email-as-display-name/ru/) |
| [`clarkwinkelmann/flarum-ext-email-whitelist`](https://github.com/clarkwinkelmann/flarum-ext-email-whitelist) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-email-whitelist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-email-whitelist/ru/) |
| [`clarkwinkelmann/flarum-ext-emojionearea`](https://github.com/clarkwinkelmann/flarum-ext-emojionearea) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-emojionearea/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-emojionearea/ru/) |
| [`clarkwinkelmann/flarum-ext-external-email-validation`](https://github.com/clarkwinkelmann/flarum-ext-external-email-validation) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-external-email-validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-external-email-validation/ru/) |
| [`clarkwinkelmann/flarum-ext-featured-discussions`](https://github.com/clarkwinkelmann/flarum-ext-featured-discussions) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-featured-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-featured-discussions/ru/) |
| [`clarkwinkelmann/flarum-ext-first-post-approval`](https://github.com/clarkwinkelmann/flarum-ext-first-post-approval) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-first-post-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-first-post-approval/ru/) |
| [`clarkwinkelmann/flarum-ext-follow-tags-prompt`](https://github.com/clarkwinkelmann/flarum-ext-follow-tags-prompt) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-follow-tags-prompt/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-follow-tags-prompt/ru/) |
| [`clarkwinkelmann/flarum-ext-formatted-banner`](https://github.com/clarkwinkelmann/flarum-ext-formatted-banner) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-formatted-banner/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-formatted-banner/ru/) |
| [`clarkwinkelmann/flarum-ext-group-invitation`](https://github.com/clarkwinkelmann/flarum-ext-group-invitation) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-group-invitation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-group-invitation/ru/) |
| [`clarkwinkelmann/flarum-ext-group-list`](https://github.com/clarkwinkelmann/flarum-ext-group-list) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-group-list/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-group-list/ru/) |
| [`clarkwinkelmann/flarum-ext-ipsum-autocomplete`](https://github.com/clarkwinkelmann/flarum-ext-ipsum-autocomplete) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-ipsum-autocomplete/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-ipsum-autocomplete/ru/) |
| [`clarkwinkelmann/flarum-ext-likes-received`](https://github.com/clarkwinkelmann/flarum-ext-likes-received) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-likes-received/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-likes-received/ru/) |
| [`clarkwinkelmann/flarum-ext-mass-actions`](https://github.com/clarkwinkelmann/flarum-ext-mass-actions) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-mass-actions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-mass-actions/ru/) |
| [`clarkwinkelmann/flarum-ext-passwordless`](https://github.com/clarkwinkelmann/flarum-ext-passwordless) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-passwordless/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-passwordless/ru/) |
| [`clarkwinkelmann/flarum-ext-popular-discussion-badge`](https://github.com/clarkwinkelmann/flarum-ext-popular-discussion-badge) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-popular-discussion-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-popular-discussion-badge/ru/) |
| [`clarkwinkelmann/flarum-ext-post-bookmarks`](https://github.com/clarkwinkelmann/flarum-ext-post-bookmarks) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-post-bookmarks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-post-bookmarks/ru/) |
| [`clarkwinkelmann/flarum-ext-post-stream-search`](https://github.com/clarkwinkelmann/flarum-ext-post-stream-search) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-post-stream-search/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-post-stream-search/ru/) |
| [`clarkwinkelmann/flarum-ext-predefined-avatars`](https://github.com/clarkwinkelmann/flarum-ext-predefined-avatars) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-predefined-avatars/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-predefined-avatars/ru/) |
| [`clarkwinkelmann/flarum-ext-readonly-profile`](https://github.com/clarkwinkelmann/flarum-ext-readonly-profile) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-readonly-profile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-readonly-profile/ru/) |
| [`clarkwinkelmann/flarum-ext-roll-die`](https://github.com/clarkwinkelmann/flarum-ext-roll-die) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-roll-die/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-roll-die/ru/) |
| [`clarkwinkelmann/flarum-ext-scout`](https://github.com/clarkwinkelmann/flarum-ext-scout) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-scout/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-scout/ru/) |
| [`clarkwinkelmann/flarum-ext-see-past-first-post`](https://github.com/clarkwinkelmann/flarum-ext-see-past-first-post) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-see-past-first-post/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-see-past-first-post/ru/) |
| [`clarkwinkelmann/flarum-ext-selective-mediaembed`](https://github.com/clarkwinkelmann/flarum-ext-selective-mediaembed) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-selective-mediaembed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-selective-mediaembed/ru/) |
| [`clarkwinkelmann/flarum-ext-shadow-ban`](https://github.com/clarkwinkelmann/flarum-ext-shadow-ban) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-shadow-ban/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-shadow-ban/ru/) |
| [`clarkwinkelmann/flarum-ext-status`](https://github.com/clarkwinkelmann/flarum-ext-status) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-status/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-status/ru/) |
| [`clarkwinkelmann/flarum-ext-translation-inspector`](https://github.com/clarkwinkelmann/flarum-ext-translation-inspector) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-translation-inspector/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-translation-inspector/ru/) |
| [`clarkwinkelmann/flarum-ext-username-blacklist`](https://github.com/clarkwinkelmann/flarum-ext-username-blacklist) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-username-blacklist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-username-blacklist/ru/) |
| [`clarkwinkelmann/flarum-ext-who-read`](https://github.com/clarkwinkelmann/flarum-ext-who-read) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-who-read/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-who-read/ru/) |
| [`club-1/flarum-ext-cross-references`](https://github.com/club-1/flarum-ext-cross-references) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/club-1-cross-references/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/club-1-cross-references/ru/) |
| [`convo-extensions/flarum-ext-guest-posting`](https://github.com/convo-extensions/flarum-ext-guest-posting) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/convo-extensions-guest-posting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/convo-extensions-guest-posting/ru/) |
| [`datitisev/flarum-discussion-agree-message`](https://github.com/dsevillamartin/flarum-discussion-agree-message) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/datitisev-discussion-agree-message/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datitisev-discussion-agree-message/ru/) |
| [`datlechin/flarum-add-like-controls`](https://github.com/datlechin/flarum-add-like-controls) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/datlechin-add-like-controls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-add-like-controls/ru/) |
| [`datlechin/flarum-bbcode-hide-content`](https://github.com/datlechin/flarum-bbcode-hide-content) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/datlechin-bbcode-hide-content/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-bbcode-hide-content/ru/) |
| [`datlechin/flarum-birthdays`](https://github.com/datlechin/flarum-birthdays) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/datlechin-birthdays/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-birthdays/ru/) |
| [`datlechin/flarum-copy-links`](https://github.com/datlechin/flarum-copy-links) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/datlechin-copy-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-copy-links/ru/) |
| [`datlechin/flarum-discussion-overview`](https://github.com/datlechin/flarum-discussion-overview) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/datlechin-discussion-overview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-discussion-overview/ru/) |
| [`datlechin/flarum-link-preview`](https://github.com/datlechin/flarum-link-preview) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/datlechin-link-preview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-link-preview/ru/) |
| [`datlechin/flarum-more-discussions`](https://github.com/datlechin/flarum-more-discussions) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/datlechin-more-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-more-discussions/ru/) |
| [`datlechin/flarum-passkey`](https://github.com/datlechin/flarum-passkey) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/datlechin-passkey/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-passkey/ru/) |
| [`datlechin/flarum-posted-on`](https://github.com/datlechin/flarum-posted-on) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/datlechin-posted-on/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-posted-on/ru/) |
| [`datlechin/flarum-scroll-buttons`](https://github.com/datlechin/flarum-scroll-buttons) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/datlechin-scroll-buttons/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-scroll-buttons/ru/) |
| [`datlechin/flarum-signup-button`](https://github.com/datlechin/flarum-signup-button) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/datlechin-signup-button/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-signup-button/ru/) |
| [`datlechin/flarum-silent-edit`](https://github.com/datlechin/flarum-silent-edit) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/datlechin-silent-edit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-silent-edit/ru/) |
| [`datlechin/flarum-simple-tour-guide`](https://github.com/datlechin/flarum-simple-tour-guide) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/datlechin-simple-tour-guide/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-simple-tour-guide/ru/) |
| [`datlechin/flarum-tag-passwords`](https://github.com/datlechin/flarum-tag-passwords) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/datlechin-tag-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-tag-passwords/ru/) |
| [`datlechin/flarum-title-length`](https://github.com/datlechin/flarum-title-length) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/datlechin-title-length/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-title-length/ru/) |
| [`datlechin/flarum-usercard-uid`](https://github.com/datlechin/flarum-usercard-uid) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/datlechin-usercard-uid/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-usercard-uid/ru/) |
| [`davwheat/custom-sidenav-links`](https://github.com/davwheat/flarum-ext-custom-sidenav-links) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/davwheat-custom-sidenav-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/davwheat-custom-sidenav-links/ru/) |
| [`davwheat/flarum-ext-ads`](https://github.com/davwheat/flarum-ext-ads) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/davwheat-ads/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/davwheat-ads/ru/) |
| [`davwheat/flarum-ext-share`](https://github.com/davwheat/flarum-ext-share) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/davwheat-share/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/davwheat-share/ru/) |
| [`dem13n/topic-starter-label`](https://github.com/Dem13n/topic-starter-label) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/dem13n-topic-starter-label/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/dem13n-topic-starter-label/ru/) |
| [`ekumanov/flarum-ext-inline-audio`](https://github.com/ekumanov/flarum-ext-inline-audio) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ekumanov-inline-audio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ekumanov-inline-audio/ru/) |
| [`ekumanov/flarum-ext-new-posts-notice`](https://github.com/ekumanov/flarum-ext-new-posts-notice) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ekumanov-new-posts-notice/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ekumanov-new-posts-notice/ru/) |
| [`ernestdefoe/aurora`](https://github.com/ernestdefoe/aurora) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ernestdefoe-aurora/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ernestdefoe-aurora/ru/) |
| [`ffans/clipboardjs`](https://github.com/FFans/clipboardjs) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ffans-clipboardjs/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ffans-clipboardjs/ru/) |
| [`flamarkt/backoffice`](https://github.com/flamarkt/backoffice) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/flamarkt-backoffice/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flamarkt-backoffice/ru/) |
| [`flamarkt/taxonomies`](https://github.com/flamarkt/taxonomies) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/flamarkt-taxonomies/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flamarkt-taxonomies/ru/) |
| [`flarumite/simple-spoilers`](https://github.com/flarumite/simple-spoilers) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/flarumite-simple-spoilers/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarumite-simple-spoilers/ru/) |
| [`flectar/flarum-turnstile`](https://github.com/flectar/flarum-ext-turnstile) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/flectar-turnstile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flectar-turnstile/ru/) |
| [`forumaker/magicbb`](https://github.com/forumaker/magicbb) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/forumaker-magicbb/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/forumaker-magicbb/ru/) |
| [`forumaker/magicread`](https://github.com/forumaker/magicread) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/forumaker-magicread/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/forumaker-magicread/ru/) |
| [`forumaker/magicslider`](https://github.com/forumaker/magicslider) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/forumaker-magicslider/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/forumaker-magicslider/ru/) |
| [`foskym/flarum-custom-levels`](https://github.com/FoskyM/flarum-custom-levels) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/foskym-custom-levels/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/foskym-custom-levels/ru/) |
| [`foskym/flarum-sorts-for-user-directory`](https://github.com/FoskyM/flarum-sorts-for-user-directory) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/foskym-sorts-for-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/foskym-sorts-for-user-directory/ru/) |
| [`ganuonglachanh/sonic`](https://github.com/ganuonglachanh/flarum-sonic) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ganuonglachanh-sonic/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ganuonglachanh-sonic/ru/) |
| [`glowingblue/author-filter`](https://github.com/glowingblue/flarum-ext-author-filter) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/glowingblue-author-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/glowingblue-author-filter/ru/) |
| [`glowingblue/password-strength`](https://github.com/glowingblue/flarum-ext-password-strength) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/glowingblue-password-strength/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/glowingblue-password-strength/ru/) |
| [`gtdxyz/flarum-ext-badges`](https://github.com/daocatt/flarum-ext-badges) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/gtdxyz-badges/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/gtdxyz-badges/ru/) |
| [`gtdxyz/flarum-ext-login`](https://github.com/daocatt/flarum-ext-login) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/gtdxyz-login/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/gtdxyz-login/ru/) |
| [`huoxin/relative-url`](https://github.com/huoxin233/flarum-ext-relative-url) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/huoxin-relative-url/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huoxin-relative-url/ru/) |
| [`huseyinfiliz/awards`](https://github.com/huseyinfiliz/awards) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-awards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-awards/ru/) |
| [`huseyinfiliz/bump`](https://github.com/huseyinfiliz/bump) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-bump/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-bump/ru/) |
| [`huseyinfiliz/custom-profile-page`](https://github.com/huseyinfiliz/custom-profile-page) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-custom-profile-page/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-custom-profile-page/ru/) |
| [`huseyinfiliz/flagify`](https://github.com/huseyinfiliz/flagify) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-flagify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-flagify/ru/) |
| [`huseyinfiliz/flarum-diff`](https://github.com/huseyinfiliz/flarum-diff) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-diff/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-diff/ru/) |
| [`huseyinfiliz/guest`](https://github.com/huseyinfiliz/guest) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-guest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-guest/ru/) |
| [`huseyinfiliz/leaderboard`](https://github.com/huseyinfiliz/leaderboard) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-leaderboard/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-leaderboard/ru/) |
| [`huseyinfiliz/modern-footer`](https://github.com/huseyinfiliz/modern-footer) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-modern-footer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-modern-footer/ru/) |
| [`huseyinfiliz/notificationhub`](https://github.com/huseyinfiliz/notificationhub) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-notificationhub/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-notificationhub/ru/) |
| [`huseyinfiliz/pickem`](https://github.com/huseyinfiliz/pickem) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-pickem/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-pickem/ru/) |
| [`huseyinfiliz/private-profile`](https://github.com/huseyinfiliz/private-profile) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-private-profile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-private-profile/ru/) |
| [`huseyinfiliz/sort-changer`](https://github.com/huseyinfiliz/sort-changer) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-sort-changer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-sort-changer/ru/) |
| [`huseyinfiliz/stickiest`](https://github.com/huseyinfiliz/stickiest) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-stickiest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-stickiest/ru/) |
| [`huseyinfiliz/sticky-title`](https://github.com/huseyinfiliz/sticky-title) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-sticky-title/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-sticky-title/ru/) |
| [`huseyinfiliz/traderfeedback`](https://github.com/huseyinfiliz/traderfeedback) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-traderfeedback/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-traderfeedback/ru/) |
| [`ianm/boring-avatars`](https://github.com/imorland/flarum-ext-boring-avatars) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ianm-boring-avatars/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-boring-avatars/ru/) |
| [`ianm/follow-users`](https://github.com/imorland/follow-users) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ianm-follow-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-follow-users/ru/) |
| [`ianm/html-head`](https://github.com/imorland/html-head) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ianm-html-head/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-html-head/ru/) |
| [`ianm/level-ranks`](https://github.com/imorland/level-ranks) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ianm-level-ranks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-level-ranks/ru/) |
| [`ianm/log-viewer`](https://github.com/imorland/flarum-ext-log-viewer) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ianm-log-viewer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-log-viewer/ru/) |
| [`ianm/oauth-amazon`](https://github.com/imorland/flarum-ext-oauth-amazon) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ianm-oauth-amazon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-oauth-amazon/ru/) |
| [`ianm/oauth-line`](https://github.com/imorland/flarum-ext-oauth-line) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ianm-oauth-line/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-oauth-line/ru/) |
| [`ianm/oauth-reddit`](https://github.com/imorland/flarum-ext-oauth-reddit) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ianm-oauth-reddit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-oauth-reddit/ru/) |
| [`ianm/syndication`](https://github.com/imorland/syndication) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ianm-syndication/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-syndication/ru/) |
| [`ianm/twofactor`](https://github.com/imorland/flarum-ext-twofactor) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ianm-twofactor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-twofactor/ru/) |
| [`imdong/flarum-ext-visible-to-op-only`](https://github.com/imdong/flarum-ext-visible-to-op-only) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/imdong-visible-to-op-only/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/imdong-visible-to-op-only/ru/) |
| [`import-ai/flarum-webhook-notification`](https://github.com/import-ai/flarum-webhook-notification) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/import-ai-webhook-notification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/import-ai-webhook-notification/ru/) |
| [`justoverclock/auto-post-count-badge`](https://github.com/justoverclockl/auto-post-count-badge) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-auto-post-count-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-auto-post-count-badge/ru/) |
| [`justoverclock/be-active-user-indicator`](https://github.com/justoverclockl/active-user-indicator) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-be-active-user-indicator/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-be-active-user-indicator/ru/) |
| [`justoverclock/best-answer-badge`](https://github.com/justoverclockl/best-answer-badge) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-best-answer-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-best-answer-badge/ru/) |
| [`justoverclock/composer-autocomplete`](https://github.com/justoverclockl/composer-autocomplete) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-composer-autocomplete/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-composer-autocomplete/ru/) |
| [`justoverclock/custom-header`](https://github.com/justoverclockl/custom-header) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-custom-header/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-custom-header/ru/) |
| [`justoverclock/custom-html-widget`](https://github.com/justoverclockl/custom-html-widget) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-custom-html-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-custom-html-widget/ru/) |
| [`justoverclock/discussion-hero-showtags`](https://github.com/justoverclockl/discussion-hero-showtags) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-discussion-hero-showtags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-discussion-hero-showtags/ru/) |
| [`justoverclock/discussion-info`](https://github.com/justoverclockl/discussions-info) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-discussion-info/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-discussion-info/ru/) |
| [`justoverclock/edit-posts`](https://github.com/justoverclockl/edit-posts) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-edit-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-edit-posts/ru/) |
| [`justoverclock/events-countdown`](https://github.com/justoverclockl/events-countdown) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-events-countdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-events-countdown/ru/) |
| [`justoverclock/feautured-discussions-widget`](https://github.com/justoverclockl/feautured-discussions-widget) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-feautured-discussions-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-feautured-discussions-widget/ru/) |
| [`justoverclock/flachat`](https://github.com/justoverclockl/flachat) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-flachat/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-flachat/ru/) |
| [`justoverclock/flarum-ext-contactme`](https://github.com/justoverclockl/flarum-ext-contactme) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-contactme/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-contactme/ru/) |
| [`justoverclock/flarum-ext-feedback`](https://github.com/justoverclockl/flarum-ext-feedback) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-feedback/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-feedback/ru/) |
| [`justoverclock/flarum-ext-guestengagement`](https://github.com/justoverclockl/flarum-ext-guestengagement) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-guestengagement/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-guestengagement/ru/) |
| [`justoverclock/flarum-ext-hashtag`](https://github.com/justoverclockl/flarum-ext-hashtag) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-hashtag/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-hashtag/ru/) |
| [`justoverclock/flarum-ext-infocards`](https://github.com/justoverclockl/flarum-ext-infocards) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-infocards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-infocards/ru/) |
| [`justoverclock/flarum-ext-keywords`](https://github.com/justoverclockl/flarum-ext-keywords) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-keywords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-keywords/ru/) |
| [`justoverclock/flarum-ext-purify`](https://github.com/justoverclockl/flarum-ext-purify) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-purify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-purify/ru/) |
| [`justoverclock/flarum-ext-pwgen`](https://github.com/justoverclockl/flarum-ext-pwgen) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-pwgen/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-pwgen/ru/) |
| [`justoverclock/flarum-ext-realtimecode`](https://github.com/justoverclockl/flarum-ext-realtimecode) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-realtimecode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-realtimecode/ru/) |
| [`justoverclock/flarum-ext-welcomebox`](https://github.com/justoverclockl/flarum-ext-welcomebox) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-welcomebox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-welcomebox/ru/) |
| [`justoverclock/geo-weather`](https://github.com/justoverclockl/geo-weather) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-geo-weather/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-geo-weather/ru/) |
| [`justoverclock/header-slideshow`](https://github.com/justoverclockl/header-slideshow) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-header-slideshow/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-header-slideshow/ru/) |
| [`justoverclock/hot-discussions`](https://github.com/justoverclockl/hot-discussions) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-hot-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-hot-discussions/ru/) |
| [`justoverclock/hot-discussions-cards`](https://github.com/justoverclockl/hot-discussions-cards) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-hot-discussions-cards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-hot-discussions-cards/ru/) |
| [`justoverclock/imdb-api`](https://github.com/justoverclockl/imdb-api) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-imdb-api/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-imdb-api/ru/) |
| [`justoverclock/last-post-useravatar`](https://github.com/justoverclockl/last-post-useravatar) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-last-post-useravatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-last-post-useravatar/ru/) |
| [`justoverclock/last-registered-users`](https://github.com/justoverclockl/last-registered-users) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-last-registered-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-last-registered-users/ru/) |
| [`justoverclock/last-users-posts`](https://github.com/justoverclockl/last-users-posts) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-last-users-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-last-users-posts/ru/) |
| [`justoverclock/profile-stories`](https://github.com/justoverclockl/profile-stories) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-profile-stories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-profile-stories/ru/) |
| [`justoverclock/staff-members-widget`](https://github.com/justoverclockl/staff-member-widget) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-staff-members-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-staff-members-widget/ru/) |
| [`justoverclock/theaudiodb-api`](https://github.com/justoverclockl/theaudiodb-api) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-theaudiodb-api/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-theaudiodb-api/ru/) |
| [`justoverclock/thread-read-time`](https://github.com/justoverclockl/thread-read-time) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-thread-read-time/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-thread-read-time/ru/) |
| [`justoverclock/user-pc-specs`](https://github.com/justoverclockl/user-pc-specs) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-user-pc-specs/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-user-pc-specs/ru/) |
| [`justoverclock/user-statistics`](https://github.com/justoverclockl/user-statistics) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-user-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-user-statistics/ru/) |
| [`justoverclock/youtube-video-feed`](https://github.com/justoverclockl/youtube-video-feed) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-youtube-video-feed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-youtube-video-feed/ru/) |
| [`katosdev/signature`](https://github.com/katosdev/signature) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/katosdev-signature/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/katosdev-signature/ru/) |
| [`kbexit/badge-labels`](https://linkrobins.com/KBExit/flarum-badge-labels.git) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/kbexit-badge-labels/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/kbexit-badge-labels/ru/) |
| [`kbexit/birdseye`](https://linkrobins.com/KBExit/flarum-birdseye.git) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/kbexit-birdseye/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/kbexit-birdseye/ru/) |
| [`kbexit/discussion-banners`](https://linkrobins.com/KBExit/flarum-discussion-banners.git) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/kbexit-discussion-banners/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/kbexit-discussion-banners/ru/) |
| [`klxf/flarum-maintenance`](https://github.com/klxf/flarum-maintenance) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/klxf-maintenance/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/klxf-maintenance/ru/) |
| [`litalino/flarum-blog-article-series`](https://github.com/Litalino/flarum-blog-article-series) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/litalino-blog-article-series/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/litalino-blog-article-series/ru/) |
| [`litalino/flarum-country-flags`](https://github.com/Litalino/flarum-country-flags) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/litalino-country-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/litalino-country-flags/ru/) |
| [`litalino/flarum-related-discussions`](https://github.com/Litalino/flarum-related-discussions) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/litalino-related-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/litalino-related-discussions/ru/) |
| [`madeyedeer/flarum-pallet-theme`](https://github.com/MadEyeDeer/flarum-pallet-theme) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/madeyedeer-pallet-theme/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/madeyedeer-pallet-theme/ru/) |
| [`maicol07/flarum-ext-sso`](https://github.com/maicol07/flarum-ext-sso) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/maicol07-sso/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/maicol07-sso/ru/) |
| [`malago/flarum-ext-fancybox`](https://github.com/malago86/flarum-ext-fancybox) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/malago-fancybox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/malago-fancybox/ru/) |
| [`matteociaroni/flarum-old-content`](https://github.com/matteociaroni/flarum-old-content) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/matteociaroni-old-content/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/matteociaroni-old-content/ru/) |
| [`matteocontrini/flarum-imgur-upload`](https://github.com/matteocontrini/flarum-imgur-upload) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/matteocontrini-imgur-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/matteocontrini-imgur-upload/ru/) |
| [`michaelbelgium/flarum-discussion-views`](https://github.com/MichaelBelgium/flarum-discussion-views) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/michaelbelgium-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/michaelbelgium-discussion-views/ru/) |
| [`michaelbelgium/flarum-profile-views`](https://github.com/MichaelBelgium/flarum-profile-views) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/michaelbelgium-profile-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/michaelbelgium-profile-views/ru/) |
| [`migratetoflarum/canonical`](https://github.com/migratetoflarum/canonical) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/migratetoflarum-canonical/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/migratetoflarum-canonical/ru/) |
| [`migratetoflarum/fake-data`](https://github.com/migratetoflarum/fake-data) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/migratetoflarum-fake-data/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/migratetoflarum-fake-data/ru/) |
| [`miniflar/top-like-givers-widget`](https://github.com/miniflar/top-like-givers-widget) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/miniflar-top-like-givers-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/miniflar-top-like-givers-widget/ru/) |
| [`nearata/flarum-ext-maintenance-mode`](https://github.com/Nearata/flarum-ext-maintenance-mode) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/nearata-maintenance-mode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-maintenance-mode/ru/) |
| [`nearata/flarum-ext-minecraft-avatars`](https://github.com/Nearata/flarum-ext-minecraft-avatars) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/nearata-minecraft-avatars/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-minecraft-avatars/ru/) |
| [`nearata/flarum-ext-password-strength-enforcer`](https://github.com/Nearata/flarum-ext-password-strength-enforcer) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/nearata-password-strength-enforcer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-password-strength-enforcer/ru/) |
| [`nearata/flarum-ext-signup-confirm-password`](https://github.com/Nearata/flarum-ext-signup-confirm-password) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/nearata-signup-confirm-password/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-signup-confirm-password/ru/) |
| [`neoncube/flarum-private-messages`](https://github.com/neoncube2/flarum-private-messages) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/neoncube-private-messages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/neoncube-private-messages/ru/) |
| [`nosun/reply-to-see`](https://github.com/nosun/flarum-ext-reply2see) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/nosun-reply-to-see/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nosun-reply-to-see/ru/) |
| [`ordinaryjellyfish/flarum-dicebear`](https://github.com/OrdinaryJellyfish/flarum-dicebear) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ordinaryjellyfish-dicebear/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ordinaryjellyfish-dicebear/ru/) |
| [`ordinaryjellyfish/sentra`](https://github.com/OrdinaryJellyfish/sentra) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ordinaryjellyfish-sentra/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ordinaryjellyfish-sentra/ru/) |
| [`pianotell/flarum-ext-flamoji`](https://github.com/PrimateCoder/flarum-flamoji) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/pianotell-flamoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/pianotell-flamoji/ru/) |
| [`quasimo/flarum-ext-carousel-grids`](https://github.com/Quasimo/flarum-ext-carousel-grids) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/quasimo-carousel-grids/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/quasimo-carousel-grids/ru/) |
| [`quasimo/flarum-ext-llms-txt`](https://github.com/Quasimo/flarum-ext-llms-txt) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/quasimo-llms-txt/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/quasimo-llms-txt/ru/) |
| [`quasimo/flarum-ext-tag-sidebar`](https://github.com/Quasimo/flarum-ext-tag-sidebar) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/quasimo-tag-sidebar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/quasimo-tag-sidebar/ru/) |
| [`ralkage/flarum-ext-account-lockout`](https://github.com/Ralkage/flarum-ext-account-lockout) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ralkage-account-lockout/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ralkage-account-lockout/ru/) |
| [`ralkage/flarum-ext-ad-management`](https://github.com/Ralkage/flarum-ext-ad-management) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ralkage-ad-management/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ralkage-ad-management/ru/) |
| [`ralkage/flarum-ext-cap-captcha`](https://github.com/Ralkage/flarum-ext-cap-captcha) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ralkage-cap-captcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ralkage-cap-captcha/ru/) |
| [`ralkage/flarum-ext-linked-accounts`](https://github.com/Ralkage/flarum-ext-linked-accounts) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ralkage-linked-accounts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ralkage-linked-accounts/ru/) |
| [`ralkage/flarum-ext-profile-messages`](https://github.com/Ralkage/flarum-ext-profile-messages) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ralkage-profile-messages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ralkage-profile-messages/ru/) |
| [`ralkage/flarum-ext-word-censor`](https://github.com/Ralkage/flarum-ext-word-censor) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ralkage-word-censor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ralkage-word-censor/ru/) |
| [`ralkage/flarum-ext-word-counter`](https://github.com/Ralkage/flarum-ext-word-counter) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ralkage-word-counter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ralkage-word-counter/ru/) |
| [`ralkage/flarum-hcaptcha`](https://github.com/Ralkage/flarum-hcaptcha) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ralkage-hcaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ralkage-hcaptcha/ru/) |
| [`rehiy/flarum-reply-to-see`](https://github.com/rehiy/flarum-reply-to-see) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/rehiy-reply-to-see/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/rehiy-reply-to-see/ru/) |
| [`resofire/blog-cards`](https://github.com/ResofireV2/blog-cards) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/resofire-blog-cards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/resofire-blog-cards/ru/) |
| [`resofire/digest-mail`](https://github.com/ResofireV2/digest-mail) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/resofire-digest-mail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/resofire-digest-mail/ru/) |
| [`resofire/menu-control`](https://github.com/ResofireV2/menu-control) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/resofire-menu-control/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/resofire-menu-control/ru/) |
| [`rob006/flarum-ext-last-post-avatar`](https://github.com/rob006-software/flarum-ext-last-post-avatar) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/rob006-last-post-avatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/rob006-last-post-avatar/ru/) |
| [`serakoi/flarum-hideprofile`](https://github.com/ThatKoffe/flarum-hideprofile) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/serakoi-hideprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/serakoi-hideprofile/ru/) |
| [`startracex/flarum-dark`](https://github.com/startracex/flarum-dark) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/startracex-dark/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/startracex-dark/ru/) |
| [`sycho/flarum-advanced-extension-categories`](https://github.com/SychO9/flarum-advanced-extension-categories) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/sycho-advanced-extension-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sycho-advanced-extension-categories/ru/) |
| [`sycho/flarum-github-milestone`](https://github.com/SychO9/flarum-github-milestone) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/sycho-github-milestone/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sycho-github-milestone/ru/) |
| [`sycho/flarum-private-facade`](https://github.com/SychO9/flarum-private-facade) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/sycho-private-facade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sycho-private-facade/ru/) |
| [`sycho/flarum-profile-cover`](https://github.com/SychO9/flarum-profile-cover) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/sycho-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sycho-profile-cover/ru/) |
| [`umhelper/oauth-clerk`](https://github.com/UMHelper/flarum-ext-oauth-clerk) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/umhelper-oauth-clerk/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/umhelper-oauth-clerk/ru/) |
| [`walsgit/flarum-discussion-cards`](https://github.com/WalsGit/flarum-discussion-cards) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/walsgit-discussion-cards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/walsgit-discussion-cards/ru/) |
| [`walsgit/recycle-bin`](https://github.com/WalsGit/recycle-bin) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/walsgit-recycle-bin/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/walsgit-recycle-bin/ru/) |
| [`webbinaro/flarum-calendar`](https://github.com/eddiewebb/flarum-calendar) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/webbinaro-calendar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/webbinaro-calendar/ru/) |
| [`xsoft-ict/mason-tag`](https://github.com/xsoft-ict/fof-mason-tag) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/xsoft-ict-mason-tag/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/xsoft-ict-mason-tag/ru/) |
| [`ziiven/flarum-post-number`](https://github.com/Ziiven/flarum-post-number) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ziiven-post-number/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ziiven-post-number/ru/) |

<!-- various-extensions-list-stop -->

### Премиум-расширения

<!-- premium-extensions-list-start -->

| Расширение | Статус |
| --- | --- |
| [`blomstra/payments`](https://flarum.org/extension/blomstra/payments) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/blomstra-payments/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-payments/ru/) |
| [`blomstra/readme`](https://flarum.org/extension/blomstra/readme) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/blomstra-readme/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-readme/ru/) |
| [`blomstra/realtime`](https://flarum.org/extension/blomstra/realtime) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/blomstra-realtime/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-realtime/ru/) |
| [`datitisev/flarum-backup`](https://flarum.org/extension/datitisev/flarum-backup) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/datitisev-backup/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datitisev-backup/ru/) |
| [`datitisev/flarum-maintenance`](https://flarum.org/extension/datitisev/flarum-maintenance) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/datitisev-maintenance/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datitisev-maintenance/ru/) |
| [`davwheat/virtual-authors`](https://flarum.org/extension/davwheat/virtual-authors) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/davwheat-virtual-authors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/davwheat-virtual-authors/ru/) |
| [`glowingblue/localizd`](https://flarum.org/extension/glowingblue/localizd) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/glowingblue-localizd/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/glowingblue-localizd/ru/) |
| [`ianm/translate`](https://flarum.org/extension/ianm/translate) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/ianm-translate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-translate/ru/) |
| [`justoverclock/auto-post-badge-pro`](https://flarum.org/extension/justoverclock/auto-post-badge-pro) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-auto-post-badge-pro/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-auto-post-badge-pro/ru/) |
| [`justoverclock/discussion-tags`](https://flarum.org/extension/justoverclock/discussion-tags) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-discussion-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-discussion-tags/ru/) |
| [`justoverclock/frontend-blog`](https://flarum.org/extension/justoverclock/frontend-blog) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-frontend-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-frontend-blog/ru/) |
| [`justoverclock/related-discussions`](https://flarum.org/extension/justoverclock/related-discussions) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-related-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-related-discussions/ru/) |
| [`justoverclock/reputation-score`](https://flarum.org/extension/justoverclock/reputation-score) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-reputation-score/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-reputation-score/ru/) |
| [`justoverclock/website-live-screenshot`](https://flarum.org/extension/justoverclock/website-live-screenshot) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-website-live-screenshot/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-website-live-screenshot/ru/) |
| [`kilowhat/flarum-ext-cimaise`](https://flarum.org/extension/kilowhat/flarum-ext-cimaise) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/kilowhat-cimaise/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/kilowhat-cimaise/ru/) |
| [`v17development/flarum-support`](https://flarum.org/extension/v17development/flarum-support) | [![Статус перевода](https://weblate.rob006.net/widgets/flarum/ru/v17development-support/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/v17development-support/ru/) |

<!-- premium-extensions-list-stop -->


## Благодарности

Этот языковой пакет — часть [коллективного проекта по переводу Flarum](https://github.com/rob006-software/flarum-translations).

Переводы дат взяты из [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/ru.js).
