# Russian language pack for [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/russian?color=success&label=stable)](https://packagist.org/packages/flarum-lang/russian)
[![License](https://img.shields.io/packagist/l/flarum-lang/russian)](https://packagist.org/packages/flarum-lang/russian)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/russian)](https://packagist.org/packages/flarum-lang/russian/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/russian)](https://packagist.org/packages/flarum-lang/russian/stats)

Russian translations for Flarum and popular extensions ([full list](#translation-status)). Requires Flarum <!-- flarum-version-start -->`1.8.0`<!-- flarum-version-stop --> or newer.

[Читать на русском](https://github.com/flarum-lang/russian/blob/main/README-ru.md)

<!-- flarum-lines-start -->

You are viewing the language pack for **Flarum 1.x**. You can check which version your forum uses on the dashboard of the admin panel.

Does your forum use Flarum 2.x? [Go to the language pack for Flarum 2.x](https://github.com/flarum-lang/russian/tree/2.x).

<!-- flarum-lines-stop -->


## Translating

**[Translate to Russian on Weblate](https://weblate.rob006.net/languages/ru/flarum/)**

Translations are made on Weblate, no coding or Git knowledge is needed. You can also open a pull request in [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/master) (`master` branch, `translations/ru/` directory). Do not edit translation files in this repository, they are generated and your changes would be overwritten.


## Maintainers

<!-- maintainers-start -->

This language pack is maintained by [@KaiKimera](https://github.com/KaiKimera). New versions are published after a maintainer approves them, or automatically after about a week if nobody responds.

<!-- maintainers-stop -->


## Installation

With [Composer](https://getcomposer.org/), in the directory of your forum:

<!-- install-command-start -->

```console
composer require "flarum-lang/russian:*"
```

<!-- install-command-stop -->

With [Extension Manager](https://github.com/flarum/extension-manager): find `flarum-lang/russian` in the admin panel and install it.

Then enable the language pack in the admin panel. You can make it the default language on the *Basics* page.


## Updating

```console
composer update flarum-lang/russian
php flarum cache:clear
```

After updating with Extension Manager, clear the cache in the admin panel: open the *Tools* menu on the dashboard and select *Clear Cache*.


## Unstable version

The unstable version has the newest translations, before they are reviewed and released. Install it with Composer:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/russian:1.x-dev|2.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

To go back to stable releases, run the command from [Installation](#installation) and clear the cache.


## Problems and suggestions

Report them in [GitHub issues](https://github.com/flarum-lang/russian/issues) or on the [forum](https://discuss.flarum.org/d/1545).


## Translation status

### Flarum core

| Component | Status |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/core/ru/) |
| Validation | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/validation/ru/) |

### Official extensions

<!-- flarum-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-akismet/ru/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-approval/ru/) |
| [`flarum/audit`](https://github.com/flarum/audit) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/flarum-audit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-audit/ru/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-bbcode/ru/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-emoji/ru/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-extension-manager/ru/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-flags/ru/) |
| [`flarum/gdpr`](https://github.com/flarum/gdpr) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/flarum-gdpr/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-gdpr/ru/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-likes/ru/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-lock/ru/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-markdown/ru/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-mentions/ru/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-nicknames/ru/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-pusher/ru/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-statistics/ru/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-sticky/ru/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-subscriptions/ru/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-suspend/ru/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-tags/ru/) |

<!-- flarum-extensions-list-stop -->

### Friends of Flarum extensions

<!-- fof-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`fof/analytics`](https://github.com/FriendsOfFlarum/analytics) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-analytics/ru/) |
| [`fof/anti-spam`](https://github.com/FriendsOfFlarum/anti-spam) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-anti-spam/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-anti-spam/ru/) |
| [`fof/author-change`](https://github.com/FriendsOfFlarum/author-change) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-author-change/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-author-change/ru/) |
| [`fof/badges`](https://github.com/FriendsOfFlarum/badges) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-badges/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-badges/ru/) |
| [`fof/ban-ips`](https://github.com/FriendsOfFlarum/ban-ips) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-ban-ips/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-ban-ips/ru/) |
| [`fof/best-answer`](https://github.com/FriendsOfFlarum/best-answer) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-best-answer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-best-answer/ru/) |
| [`fof/blog`](https://github.com/FriendsOfFlarum/blog) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-blog/ru/) |
| [`fof/bookmarks`](https://github.com/FriendsOfFlarum/bookmarks) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-bookmarks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-bookmarks/ru/) |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-byobu/ru/) |
| [`fof/categories`](https://github.com/FriendsOfFlarum/categories) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-categories/ru/) |
| [`fof/checklist`](https://github.com/FriendsOfFlarum/checklist) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-checklist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-checklist/ru/) |
| [`fof/clockwork`](https://github.com/FriendsOfFlarum/clockwork) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-clockwork/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-clockwork/ru/) |
| [`fof/cookie-consent`](https://github.com/FriendsOfFlarum/cookie-consent) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-cookie-consent/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-cookie-consent/ru/) |
| [`fof/custom-footer`](https://github.com/FriendsOfFlarum/custom-footer) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-custom-footer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-custom-footer/ru/) |
| [`fof/default-group`](https://github.com/FriendsOfFlarum/default-group) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-default-group/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-default-group/ru/) |
| [`fof/default-user-preferences`](https://github.com/FriendsOfFlarum/default-user-preferences) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-default-user-preferences/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-default-user-preferences/ru/) |
| [`fof/discussion-language`](https://github.com/FriendsOfFlarum/discussion-language) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-discussion-language/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-language/ru/) |
| [`fof/discussion-templates`](https://github.com/FriendsOfFlarum/discussion-templates) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-discussion-templates/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-templates/ru/) |
| [`fof/discussion-thumbnail`](https://github.com/FriendsOfFlarum/discussion-thumbnail) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-discussion-thumbnail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-thumbnail/ru/) |
| [`fof/discussion-views`](https://github.com/FriendsOfFlarum/discussion-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-views/ru/) |
| [`fof/disposable-emails`](https://github.com/FriendsOfFlarum/disposable-emails) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-disposable-emails/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-disposable-emails/ru/) |
| [`fof/doorman`](https://github.com/FriendsOfFlarum/doorman) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-doorman/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-doorman/ru/) |
| [`fof/drafts`](https://github.com/FriendsOfFlarum/drafts) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-drafts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-drafts/ru/) |
| [`fof/filter`](https://github.com/FriendsOfFlarum/filter) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-filter/ru/) |
| [`fof/follow-tags`](https://github.com/FriendsOfFlarum/follow-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-follow-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-follow-tags/ru/) |
| [`fof/formatting`](https://github.com/FriendsOfFlarum/formatting) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-formatting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-formatting/ru/) |
| [`fof/forum-statistics-widget`](https://github.com/FriendsOfFlarum/forum-statistics-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-forum-statistics-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-forum-statistics-widget/ru/) |
| [`fof/forum-stats-widget`](https://github.com/FriendsOfFlarum/forum-stats-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-forum-stats-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-forum-stats-widget/ru/) |
| [`fof/forum-widgets-core`](https://github.com/FriendsOfFlarum/forum-widgets-core) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-forum-widgets-core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-forum-widgets-core/ru/) |
| [`fof/frontpage`](https://github.com/FriendsOfFlarum/frontpage) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-frontpage/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-frontpage/ru/) |
| [`fof/gamification`](https://github.com/FriendsOfFlarum/gamification) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-gamification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-gamification/ru/) |
| [`fof/geoip`](https://github.com/FriendsOfFlarum/geoip) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-geoip/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-geoip/ru/) |
| [`fof/github-sponsors`](https://github.com/FriendsOfFlarum/github-sponsors) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-github-sponsors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-github-sponsors/ru/) |
| [`fof/horizon`](https://github.com/FriendsOfFlarum/horizon) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-horizon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-horizon/ru/) |
| [`fof/html-errors`](https://github.com/FriendsOfFlarum/html-errors) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-html-errors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-html-errors/ru/) |
| [`fof/ignore-users`](https://github.com/FriendsOfFlarum/ignore-users) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-ignore-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-ignore-users/ru/) |
| [`fof/impersonate`](https://github.com/FriendsOfFlarum/impersonate) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-impersonate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-impersonate/ru/) |
| [`fof/linguist`](https://github.com/FriendsOfFlarum/linguist) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-linguist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-linguist/ru/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-links/ru/) |
| [`fof/mailing`](https://github.com/FriendsOfFlarum/mailing) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-mailing/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-mailing/ru/) |
| [`fof/mason`](https://github.com/FriendsOfFlarum/mason) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-mason/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-mason/ru/) |
| [`fof/masquerade`](https://github.com/FriendsOfFlarum/masquerade) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-masquerade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-masquerade/ru/) |
| [`fof/merge-discussions`](https://github.com/FriendsOfFlarum/merge-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-merge-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-merge-discussions/ru/) |
| [`fof/moderator-notes`](https://github.com/FriendsOfFlarum/moderator-notes) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-moderator-notes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-moderator-notes/ru/) |
| [`fof/moderator-warnings`](https://github.com/FriendsOfFlarum/moderator-warnings) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-moderator-warnings/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-moderator-warnings/ru/) |
| [`fof/move-posts`](https://github.com/FriendsOfFlarum/move-posts) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-move-posts/ru/) |
| [`fof/news-widget`](https://github.com/FriendsOfFlarum/news-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-news-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-news-widget/ru/) |
| [`fof/nightmode`](https://github.com/FriendsOfFlarum/nightmode) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-nightmode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-nightmode/ru/) |
| [`fof/oauth`](https://github.com/FriendsOfFlarum/oauth) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-oauth/ru/) |
| [`fof/online-users-widget`](https://github.com/FriendsOfFlarum/online-users-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-online-users-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-online-users-widget/ru/) |
| [`fof/open-collective`](https://github.com/FriendsOfFlarum/open-collective) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-open-collective/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-open-collective/ru/) |
| [`fof/pages`](https://github.com/FriendsOfFlarum/pages) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-pages/ru/) |
| [`fof/passport`](https://github.com/FriendsOfFlarum/passport) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-passport/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-passport/ru/) |
| [`fof/photoswipe`](https://github.com/FriendsOfFlarum/photoswipe) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-photoswipe/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-photoswipe/ru/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-polls/ru/) |
| [`fof/pretty-mail`](https://github.com/FriendsOfFlarum/pretty-mail) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-pretty-mail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-pretty-mail/ru/) |
| [`fof/prevent-necrobumping`](https://github.com/FriendsOfFlarum/prevent-necrobumping) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-prevent-necrobumping/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-prevent-necrobumping/ru/) |
| [`fof/profile-image-crop`](https://github.com/FriendsOfFlarum/profile-image-crop) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-profile-image-crop/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-profile-image-crop/ru/) |
| [`fof/pwa`](https://github.com/FriendsOfFlarum/pwa) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-pwa/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-pwa/ru/) |
| [`fof/pwned-passwords`](https://github.com/FriendsOfFlarum/pwned-passwords) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-pwned-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-pwned-passwords/ru/) |
| [`fof/reactions`](https://github.com/FriendsOfFlarum/reactions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-reactions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-reactions/ru/) |
| [`fof/recaptcha`](https://github.com/FriendsOfFlarum/recaptcha) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-recaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-recaptcha/ru/) |
| [`fof/rich-text`](https://github.com/FriendsOfFlarum/rich-text) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-rich-text/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-rich-text/ru/) |
| [`fof/secure-https`](https://github.com/FriendsOfFlarum/secure-https) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-secure-https/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-secure-https/ru/) |
| [`fof/sentry`](https://github.com/FriendsOfFlarum/sentry) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-sentry/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-sentry/ru/) |
| [`fof/seo`](https://github.com/FriendsOfFlarum/seo) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-seo/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-seo/ru/) |
| [`fof/share-social`](https://github.com/FriendsOfFlarum/share-social) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-share-social/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-share-social/ru/) |
| [`fof/signature`](https://github.com/FriendsOfFlarum/signature) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-signature/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-signature/ru/) |
| [`fof/sitemap`](https://github.com/FriendsOfFlarum/sitemap) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-sitemap/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-sitemap/ru/) |
| [`fof/socialprofile`](https://github.com/FriendsOfFlarum/socialprofile) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-socialprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-socialprofile/ru/) |
| [`fof/split`](https://github.com/FriendsOfFlarum/split) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-split/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-split/ru/) |
| [`fof/subscribed`](https://github.com/FriendsOfFlarum/subscribed) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-subscribed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-subscribed/ru/) |
| [`fof/synopsis`](https://github.com/FriendsOfFlarum/synopsis) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-synopsis/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-synopsis/ru/) |
| [`fof/terms`](https://github.com/FriendsOfFlarum/terms) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-terms/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-terms/ru/) |
| [`fof/top-posters-widget`](https://github.com/FriendsOfFlarum/top-posters-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-top-posters-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-top-posters-widget/ru/) |
| [`fof/upgrade-advisor`](https://github.com/FriendsOfFlarum/upgrade-advisor) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-upgrade-advisor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-upgrade-advisor/ru/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-upload/ru/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-user-bio/ru/) |
| [`fof/user-directory`](https://github.com/FriendsOfFlarum/user-directory) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-user-directory/ru/) |
| [`fof/usercard-stats`](https://github.com/FriendsOfFlarum/usercard-stats) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-usercard-stats/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-usercard-stats/ru/) |
| [`fof/username-request`](https://github.com/FriendsOfFlarum/username-request) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-username-request/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-username-request/ru/) |
| [`fof/webhooks`](https://github.com/FriendsOfFlarum/webhooks) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/fof-webhooks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-webhooks/ru/) |

<!-- fof-extensions-list-stop -->

### Community extensions

<!-- various-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`acpl/flarum-lscache`](https://github.com/android-com-pl/flarum-lscache) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/acpl-lscache/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-lscache/ru/) |
| [`acpl/mobile-tab`](https://github.com/android-com-pl/mobile-tab) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/acpl-mobile-tab/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-mobile-tab/ru/) |
| [`acpl/my-tags`](https://github.com/android-com-pl/my-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/acpl-my-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-my-tags/ru/) |
| [`akr/chevereto`](https://github.com/AKR-Developers/flarum-chevereto) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/akr-chevereto/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/akr-chevereto/ru/) |
| [`antoinefr/flarum-ext-money`](https://github.com/AntoineFr/flarum-ext-money) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/antoinefr-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/antoinefr-money/ru/) |
| [`archlinux-de/flarum-click-image`](https://github.com/archlinux-de/flarum-click-image) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/archlinux-de-click-image/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/archlinux-de-click-image/ru/) |
| [`askvortsov/flarum-article-series`](https://github.com/askvortsov1/flarum-article-series) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/askvortsov-article-series/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-article-series/ru/) |
| [`askvortsov/flarum-auto-moderator`](https://github.com/askvortsov1/flarum-automod) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/askvortsov-auto-moderator/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-auto-moderator/ru/) |
| [`askvortsov/flarum-help-tags`](https://github.com/askvortsov1/flarum-help-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/askvortsov-help-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-help-tags/ru/) |
| [`askvortsov/flarum-markdown-tables`](https://github.com/askvortsov1/flarum-markdown-tables) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/askvortsov-markdown-tables/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-markdown-tables/ru/) |
| [`askvortsov/flarum-pwa`](https://github.com/askvortsov1/flarum-pwa) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/askvortsov-pwa/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-pwa/ru/) |
| [`askvortsov/flarum-rich-text`](https://github.com/askvortsov1/flarum-rich-text) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/askvortsov-rich-text/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-rich-text/ru/) |
| [`askvortsov/flarum-saml`](https://github.com/askvortsov1/flarum-saml) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/askvortsov-saml/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-saml/ru/) |
| [`blomstra/conversations`](https://github.com/blomstra/flarum-ext-conversations) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/blomstra-conversations/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-conversations/ru/) |
| [`blomstra/database-queue`](https://github.com/blomstra/flarum-ext-database-queue) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/blomstra-database-queue/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-database-queue/ru/) |
| [`blomstra/flag-duplicates`](https://github.com/blomstra/flarum-ext-flag-duplicate) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/blomstra-flag-duplicates/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-flag-duplicates/ru/) |
| [`blomstra/fontawesome`](https://github.com/blomstra/flarum-ext-fontawesome) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/blomstra-fontawesome/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-fontawesome/ru/) |
| [`blomstra/mark-unread`](https://github.com/blomstra/flarum-ext-mark-unread) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/blomstra-mark-unread/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-mark-unread/ru/) |
| [`blomstra/search`](https://github.com/blomstra/flarum-ext-search) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/blomstra-search/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-search/ru/) |
| [`blomstra/secondary-tags-toggler`](https://github.com/blomstra/flarum-ext-secondary-tags-toggler) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/blomstra-secondary-tags-toggler/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-secondary-tags-toggler/ru/) |
| [`blomstra/sort-order-toggle`](https://github.com/blomstra/flarum-ext-sort-order-toggle) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/blomstra-sort-order-toggle/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-sort-order-toggle/ru/) |
| [`blomstra/trello`](https://github.com/blomstra/flarum-ext-trello) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/blomstra-trello/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-trello/ru/) |
| [`blomstra/welcome-login`](https://github.com/blomstra/flarum-ext-welcome-login) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/blomstra-welcome-login/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-welcome-login/ru/) |
| [`blt950/oauth-generic`](https://github.com/blt950/flarum-ext-oauth-generic) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/blt950-oauth-generic/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blt950-oauth-generic/ru/) |
| [`cadiducho/bbcode`](https://github.com/EdorasMinecraft/BBcode) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/cadiducho-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/cadiducho-bbcode/ru/) |
| [`cccyun/flarum-clogin-oauth`](https://github.com/netcccyun/flarum-clogin-oauth) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/cccyun-clogin-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/cccyun-clogin-oauth/ru/) |
| [`clarkwinkelmann/catch-the-fish`](https://github.com/clarkwinkelmann/catch-the-fish) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-catch-the-fish/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-catch-the-fish/ru/) |
| [`clarkwinkelmann/flarum-ext-anonymous-posting`](https://github.com/clarkwinkelmann/flarum-ext-anonymous-posting) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-anonymous-posting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-anonymous-posting/ru/) |
| [`clarkwinkelmann/flarum-ext-author-change`](https://github.com/clarkwinkelmann/flarum-ext-author-change) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-author-change/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-author-change/ru/) |
| [`clarkwinkelmann/flarum-ext-carving-contest`](https://github.com/clarkwinkelmann/flarum-ext-carving-contest) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-carving-contest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-carving-contest/ru/) |
| [`clarkwinkelmann/flarum-ext-clippy`](https://github.com/clarkwinkelmann/flarum-ext-clippy) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-clippy/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-clippy/ru/) |
| [`clarkwinkelmann/flarum-ext-collapsible-posts`](https://github.com/clarkwinkelmann/flarum-ext-collapsible-posts) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-collapsible-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-collapsible-posts/ru/) |
| [`clarkwinkelmann/flarum-ext-composer-page`](https://github.com/clarkwinkelmann/flarum-ext-composer-page) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-composer-page/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-composer-page/ru/) |
| [`clarkwinkelmann/flarum-ext-create-user-modal`](https://github.com/clarkwinkelmann/flarum-ext-create-user-modal) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-create-user-modal/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-create-user-modal/ru/) |
| [`clarkwinkelmann/flarum-ext-default-image-alt`](https://github.com/clarkwinkelmann/flarum-ext-default-image-alt) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-default-image-alt/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-default-image-alt/ru/) |
| [`clarkwinkelmann/flarum-ext-discussion-bookmarks`](https://github.com/clarkwinkelmann/flarum-ext-discussion-bookmarks) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-discussion-bookmarks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-discussion-bookmarks/ru/) |
| [`clarkwinkelmann/flarum-ext-discussion-open-position`](https://github.com/clarkwinkelmann/flarum-ext-discussion-open-position) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-discussion-open-position/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-discussion-open-position/ru/) |
| [`clarkwinkelmann/flarum-ext-email-as-display-name`](https://github.com/clarkwinkelmann/flarum-ext-email-as-display-name) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-email-as-display-name/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-email-as-display-name/ru/) |
| [`clarkwinkelmann/flarum-ext-email-whitelist`](https://github.com/clarkwinkelmann/flarum-ext-email-whitelist) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-email-whitelist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-email-whitelist/ru/) |
| [`clarkwinkelmann/flarum-ext-emojionearea`](https://github.com/clarkwinkelmann/flarum-ext-emojionearea) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-emojionearea/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-emojionearea/ru/) |
| [`clarkwinkelmann/flarum-ext-external-email-validation`](https://github.com/clarkwinkelmann/flarum-ext-external-email-validation) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-external-email-validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-external-email-validation/ru/) |
| [`clarkwinkelmann/flarum-ext-featured-discussions`](https://github.com/clarkwinkelmann/flarum-ext-featured-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-featured-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-featured-discussions/ru/) |
| [`clarkwinkelmann/flarum-ext-first-post-approval`](https://github.com/clarkwinkelmann/flarum-ext-first-post-approval) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-first-post-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-first-post-approval/ru/) |
| [`clarkwinkelmann/flarum-ext-follow-tags-prompt`](https://github.com/clarkwinkelmann/flarum-ext-follow-tags-prompt) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-follow-tags-prompt/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-follow-tags-prompt/ru/) |
| [`clarkwinkelmann/flarum-ext-formatted-banner`](https://github.com/clarkwinkelmann/flarum-ext-formatted-banner) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-formatted-banner/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-formatted-banner/ru/) |
| [`clarkwinkelmann/flarum-ext-group-invitation`](https://github.com/clarkwinkelmann/flarum-ext-group-invitation) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-group-invitation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-group-invitation/ru/) |
| [`clarkwinkelmann/flarum-ext-group-list`](https://github.com/clarkwinkelmann/flarum-ext-group-list) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-group-list/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-group-list/ru/) |
| [`clarkwinkelmann/flarum-ext-ipsum-autocomplete`](https://github.com/clarkwinkelmann/flarum-ext-ipsum-autocomplete) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-ipsum-autocomplete/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-ipsum-autocomplete/ru/) |
| [`clarkwinkelmann/flarum-ext-likes-received`](https://github.com/clarkwinkelmann/flarum-ext-likes-received) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-likes-received/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-likes-received/ru/) |
| [`clarkwinkelmann/flarum-ext-mass-actions`](https://github.com/clarkwinkelmann/flarum-ext-mass-actions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-mass-actions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-mass-actions/ru/) |
| [`clarkwinkelmann/flarum-ext-passwordless`](https://github.com/clarkwinkelmann/flarum-ext-passwordless) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-passwordless/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-passwordless/ru/) |
| [`clarkwinkelmann/flarum-ext-popular-discussion-badge`](https://github.com/clarkwinkelmann/flarum-ext-popular-discussion-badge) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-popular-discussion-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-popular-discussion-badge/ru/) |
| [`clarkwinkelmann/flarum-ext-post-bookmarks`](https://github.com/clarkwinkelmann/flarum-ext-post-bookmarks) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-post-bookmarks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-post-bookmarks/ru/) |
| [`clarkwinkelmann/flarum-ext-post-stream-search`](https://github.com/clarkwinkelmann/flarum-ext-post-stream-search) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-post-stream-search/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-post-stream-search/ru/) |
| [`clarkwinkelmann/flarum-ext-predefined-avatars`](https://github.com/clarkwinkelmann/flarum-ext-predefined-avatars) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-predefined-avatars/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-predefined-avatars/ru/) |
| [`clarkwinkelmann/flarum-ext-readonly-profile`](https://github.com/clarkwinkelmann/flarum-ext-readonly-profile) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-readonly-profile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-readonly-profile/ru/) |
| [`clarkwinkelmann/flarum-ext-roll-die`](https://github.com/clarkwinkelmann/flarum-ext-roll-die) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-roll-die/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-roll-die/ru/) |
| [`clarkwinkelmann/flarum-ext-scout`](https://github.com/clarkwinkelmann/flarum-ext-scout) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-scout/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-scout/ru/) |
| [`clarkwinkelmann/flarum-ext-see-past-first-post`](https://github.com/clarkwinkelmann/flarum-ext-see-past-first-post) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-see-past-first-post/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-see-past-first-post/ru/) |
| [`clarkwinkelmann/flarum-ext-selective-mediaembed`](https://github.com/clarkwinkelmann/flarum-ext-selective-mediaembed) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-selective-mediaembed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-selective-mediaembed/ru/) |
| [`clarkwinkelmann/flarum-ext-shadow-ban`](https://github.com/clarkwinkelmann/flarum-ext-shadow-ban) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-shadow-ban/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-shadow-ban/ru/) |
| [`clarkwinkelmann/flarum-ext-status`](https://github.com/clarkwinkelmann/flarum-ext-status) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-status/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-status/ru/) |
| [`clarkwinkelmann/flarum-ext-translation-inspector`](https://github.com/clarkwinkelmann/flarum-ext-translation-inspector) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-translation-inspector/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-translation-inspector/ru/) |
| [`clarkwinkelmann/flarum-ext-username-blacklist`](https://github.com/clarkwinkelmann/flarum-ext-username-blacklist) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-username-blacklist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-username-blacklist/ru/) |
| [`clarkwinkelmann/flarum-ext-who-read`](https://github.com/clarkwinkelmann/flarum-ext-who-read) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/clarkwinkelmann-who-read/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-who-read/ru/) |
| [`club-1/flarum-ext-cross-references`](https://github.com/club-1/flarum-ext-cross-references) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/club-1-cross-references/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/club-1-cross-references/ru/) |
| [`convo-extensions/flarum-ext-guest-posting`](https://github.com/convo-extensions/flarum-ext-guest-posting) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/convo-extensions-guest-posting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/convo-extensions-guest-posting/ru/) |
| [`datitisev/flarum-discussion-agree-message`](https://github.com/dsevillamartin/flarum-discussion-agree-message) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/datitisev-discussion-agree-message/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datitisev-discussion-agree-message/ru/) |
| [`datlechin/flarum-add-like-controls`](https://github.com/datlechin/flarum-add-like-controls) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/datlechin-add-like-controls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-add-like-controls/ru/) |
| [`datlechin/flarum-bbcode-hide-content`](https://github.com/datlechin/flarum-bbcode-hide-content) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/datlechin-bbcode-hide-content/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-bbcode-hide-content/ru/) |
| [`datlechin/flarum-birthdays`](https://github.com/datlechin/flarum-birthdays) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/datlechin-birthdays/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-birthdays/ru/) |
| [`datlechin/flarum-copy-links`](https://github.com/datlechin/flarum-copy-links) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/datlechin-copy-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-copy-links/ru/) |
| [`datlechin/flarum-discussion-overview`](https://github.com/datlechin/flarum-discussion-overview) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/datlechin-discussion-overview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-discussion-overview/ru/) |
| [`datlechin/flarum-link-preview`](https://github.com/datlechin/flarum-link-preview) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/datlechin-link-preview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-link-preview/ru/) |
| [`datlechin/flarum-more-discussions`](https://github.com/datlechin/flarum-more-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/datlechin-more-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-more-discussions/ru/) |
| [`datlechin/flarum-passkey`](https://github.com/datlechin/flarum-passkey) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/datlechin-passkey/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-passkey/ru/) |
| [`datlechin/flarum-posted-on`](https://github.com/datlechin/flarum-posted-on) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/datlechin-posted-on/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-posted-on/ru/) |
| [`datlechin/flarum-scroll-buttons`](https://github.com/datlechin/flarum-scroll-buttons) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/datlechin-scroll-buttons/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-scroll-buttons/ru/) |
| [`datlechin/flarum-signup-button`](https://github.com/datlechin/flarum-signup-button) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/datlechin-signup-button/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-signup-button/ru/) |
| [`datlechin/flarum-silent-edit`](https://github.com/datlechin/flarum-silent-edit) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/datlechin-silent-edit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-silent-edit/ru/) |
| [`datlechin/flarum-simple-tour-guide`](https://github.com/datlechin/flarum-simple-tour-guide) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/datlechin-simple-tour-guide/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-simple-tour-guide/ru/) |
| [`datlechin/flarum-tag-passwords`](https://github.com/datlechin/flarum-tag-passwords) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/datlechin-tag-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-tag-passwords/ru/) |
| [`datlechin/flarum-title-length`](https://github.com/datlechin/flarum-title-length) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/datlechin-title-length/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-title-length/ru/) |
| [`datlechin/flarum-usercard-uid`](https://github.com/datlechin/flarum-usercard-uid) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/datlechin-usercard-uid/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-usercard-uid/ru/) |
| [`davwheat/custom-sidenav-links`](https://github.com/davwheat/flarum-ext-custom-sidenav-links) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/davwheat-custom-sidenav-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/davwheat-custom-sidenav-links/ru/) |
| [`davwheat/flarum-ext-ads`](https://github.com/davwheat/flarum-ext-ads) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/davwheat-ads/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/davwheat-ads/ru/) |
| [`davwheat/flarum-ext-share`](https://github.com/davwheat/flarum-ext-share) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/davwheat-share/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/davwheat-share/ru/) |
| [`dem13n/topic-starter-label`](https://github.com/Dem13n/topic-starter-label) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/dem13n-topic-starter-label/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/dem13n-topic-starter-label/ru/) |
| [`ekumanov/flarum-ext-inline-audio`](https://github.com/ekumanov/flarum-ext-inline-audio) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ekumanov-inline-audio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ekumanov-inline-audio/ru/) |
| [`ekumanov/flarum-ext-new-posts-notice`](https://github.com/ekumanov/flarum-ext-new-posts-notice) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ekumanov-new-posts-notice/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ekumanov-new-posts-notice/ru/) |
| [`ernestdefoe/aurora`](https://github.com/ernestdefoe/aurora) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ernestdefoe-aurora/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ernestdefoe-aurora/ru/) |
| [`ffans/clipboardjs`](https://github.com/FFans/clipboardjs) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ffans-clipboardjs/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ffans-clipboardjs/ru/) |
| [`flamarkt/backoffice`](https://github.com/flamarkt/backoffice) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/flamarkt-backoffice/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flamarkt-backoffice/ru/) |
| [`flamarkt/taxonomies`](https://github.com/flamarkt/taxonomies) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/flamarkt-taxonomies/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flamarkt-taxonomies/ru/) |
| [`flarumite/simple-spoilers`](https://github.com/flarumite/simple-spoilers) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/flarumite-simple-spoilers/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarumite-simple-spoilers/ru/) |
| [`flectar/flarum-turnstile`](https://github.com/flectar/flarum-ext-turnstile) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/flectar-turnstile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flectar-turnstile/ru/) |
| [`forumaker/magicbb`](https://github.com/forumaker/magicbb) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/forumaker-magicbb/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/forumaker-magicbb/ru/) |
| [`forumaker/magicread`](https://github.com/forumaker/magicread) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/forumaker-magicread/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/forumaker-magicread/ru/) |
| [`forumaker/magicslider`](https://github.com/forumaker/magicslider) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/forumaker-magicslider/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/forumaker-magicslider/ru/) |
| [`foskym/flarum-custom-levels`](https://github.com/FoskyM/flarum-custom-levels) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/foskym-custom-levels/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/foskym-custom-levels/ru/) |
| [`foskym/flarum-sorts-for-user-directory`](https://github.com/FoskyM/flarum-sorts-for-user-directory) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/foskym-sorts-for-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/foskym-sorts-for-user-directory/ru/) |
| [`ganuonglachanh/sonic`](https://github.com/ganuonglachanh/flarum-sonic) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ganuonglachanh-sonic/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ganuonglachanh-sonic/ru/) |
| [`glowingblue/author-filter`](https://github.com/glowingblue/flarum-ext-author-filter) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/glowingblue-author-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/glowingblue-author-filter/ru/) |
| [`glowingblue/password-strength`](https://github.com/glowingblue/flarum-ext-password-strength) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/glowingblue-password-strength/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/glowingblue-password-strength/ru/) |
| [`gtdxyz/flarum-ext-badges`](https://github.com/daocatt/flarum-ext-badges) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/gtdxyz-badges/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/gtdxyz-badges/ru/) |
| [`gtdxyz/flarum-ext-login`](https://github.com/daocatt/flarum-ext-login) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/gtdxyz-login/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/gtdxyz-login/ru/) |
| [`huoxin/relative-url`](https://github.com/huoxin233/flarum-ext-relative-url) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/huoxin-relative-url/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huoxin-relative-url/ru/) |
| [`huseyinfiliz/awards`](https://github.com/huseyinfiliz/awards) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-awards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-awards/ru/) |
| [`huseyinfiliz/bump`](https://github.com/huseyinfiliz/bump) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-bump/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-bump/ru/) |
| [`huseyinfiliz/custom-profile-page`](https://github.com/huseyinfiliz/custom-profile-page) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-custom-profile-page/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-custom-profile-page/ru/) |
| [`huseyinfiliz/flagify`](https://github.com/huseyinfiliz/flagify) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-flagify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-flagify/ru/) |
| [`huseyinfiliz/flarum-diff`](https://github.com/huseyinfiliz/flarum-diff) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-diff/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-diff/ru/) |
| [`huseyinfiliz/guest`](https://github.com/huseyinfiliz/guest) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-guest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-guest/ru/) |
| [`huseyinfiliz/leaderboard`](https://github.com/huseyinfiliz/leaderboard) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-leaderboard/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-leaderboard/ru/) |
| [`huseyinfiliz/modern-footer`](https://github.com/huseyinfiliz/modern-footer) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-modern-footer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-modern-footer/ru/) |
| [`huseyinfiliz/notificationhub`](https://github.com/huseyinfiliz/notificationhub) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-notificationhub/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-notificationhub/ru/) |
| [`huseyinfiliz/pickem`](https://github.com/huseyinfiliz/pickem) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-pickem/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-pickem/ru/) |
| [`huseyinfiliz/private-profile`](https://github.com/huseyinfiliz/private-profile) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-private-profile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-private-profile/ru/) |
| [`huseyinfiliz/sort-changer`](https://github.com/huseyinfiliz/sort-changer) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-sort-changer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-sort-changer/ru/) |
| [`huseyinfiliz/stickiest`](https://github.com/huseyinfiliz/stickiest) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-stickiest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-stickiest/ru/) |
| [`huseyinfiliz/sticky-title`](https://github.com/huseyinfiliz/sticky-title) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-sticky-title/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-sticky-title/ru/) |
| [`huseyinfiliz/traderfeedback`](https://github.com/huseyinfiliz/traderfeedback) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/huseyinfiliz-traderfeedback/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-traderfeedback/ru/) |
| [`ianm/boring-avatars`](https://github.com/imorland/flarum-ext-boring-avatars) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ianm-boring-avatars/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-boring-avatars/ru/) |
| [`ianm/follow-users`](https://github.com/imorland/follow-users) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ianm-follow-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-follow-users/ru/) |
| [`ianm/html-head`](https://github.com/imorland/html-head) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ianm-html-head/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-html-head/ru/) |
| [`ianm/level-ranks`](https://github.com/imorland/level-ranks) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ianm-level-ranks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-level-ranks/ru/) |
| [`ianm/log-viewer`](https://github.com/imorland/flarum-ext-log-viewer) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ianm-log-viewer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-log-viewer/ru/) |
| [`ianm/oauth-amazon`](https://github.com/imorland/flarum-ext-oauth-amazon) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ianm-oauth-amazon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-oauth-amazon/ru/) |
| [`ianm/oauth-line`](https://github.com/imorland/flarum-ext-oauth-line) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ianm-oauth-line/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-oauth-line/ru/) |
| [`ianm/oauth-reddit`](https://github.com/imorland/flarum-ext-oauth-reddit) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ianm-oauth-reddit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-oauth-reddit/ru/) |
| [`ianm/syndication`](https://github.com/imorland/syndication) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ianm-syndication/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-syndication/ru/) |
| [`ianm/twofactor`](https://github.com/imorland/flarum-ext-twofactor) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ianm-twofactor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-twofactor/ru/) |
| [`imdong/flarum-ext-visible-to-op-only`](https://github.com/imdong/flarum-ext-visible-to-op-only) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/imdong-visible-to-op-only/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/imdong-visible-to-op-only/ru/) |
| [`import-ai/flarum-webhook-notification`](https://github.com/import-ai/flarum-webhook-notification) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/import-ai-webhook-notification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/import-ai-webhook-notification/ru/) |
| [`justoverclock/auto-post-count-badge`](https://github.com/justoverclockl/auto-post-count-badge) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-auto-post-count-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-auto-post-count-badge/ru/) |
| [`justoverclock/be-active-user-indicator`](https://github.com/justoverclockl/active-user-indicator) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-be-active-user-indicator/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-be-active-user-indicator/ru/) |
| [`justoverclock/best-answer-badge`](https://github.com/justoverclockl/best-answer-badge) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-best-answer-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-best-answer-badge/ru/) |
| [`justoverclock/composer-autocomplete`](https://github.com/justoverclockl/composer-autocomplete) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-composer-autocomplete/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-composer-autocomplete/ru/) |
| [`justoverclock/custom-header`](https://github.com/justoverclockl/custom-header) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-custom-header/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-custom-header/ru/) |
| [`justoverclock/custom-html-widget`](https://github.com/justoverclockl/custom-html-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-custom-html-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-custom-html-widget/ru/) |
| [`justoverclock/discussion-hero-showtags`](https://github.com/justoverclockl/discussion-hero-showtags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-discussion-hero-showtags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-discussion-hero-showtags/ru/) |
| [`justoverclock/discussion-info`](https://github.com/justoverclockl/discussions-info) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-discussion-info/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-discussion-info/ru/) |
| [`justoverclock/edit-posts`](https://github.com/justoverclockl/edit-posts) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-edit-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-edit-posts/ru/) |
| [`justoverclock/events-countdown`](https://github.com/justoverclockl/events-countdown) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-events-countdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-events-countdown/ru/) |
| [`justoverclock/feautured-discussions-widget`](https://github.com/justoverclockl/feautured-discussions-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-feautured-discussions-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-feautured-discussions-widget/ru/) |
| [`justoverclock/flachat`](https://github.com/justoverclockl/flachat) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-flachat/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-flachat/ru/) |
| [`justoverclock/flarum-ext-contactme`](https://github.com/justoverclockl/flarum-ext-contactme) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-contactme/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-contactme/ru/) |
| [`justoverclock/flarum-ext-feedback`](https://github.com/justoverclockl/flarum-ext-feedback) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-feedback/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-feedback/ru/) |
| [`justoverclock/flarum-ext-guestengagement`](https://github.com/justoverclockl/flarum-ext-guestengagement) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-guestengagement/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-guestengagement/ru/) |
| [`justoverclock/flarum-ext-hashtag`](https://github.com/justoverclockl/flarum-ext-hashtag) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-hashtag/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-hashtag/ru/) |
| [`justoverclock/flarum-ext-infocards`](https://github.com/justoverclockl/flarum-ext-infocards) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-infocards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-infocards/ru/) |
| [`justoverclock/flarum-ext-keywords`](https://github.com/justoverclockl/flarum-ext-keywords) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-keywords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-keywords/ru/) |
| [`justoverclock/flarum-ext-purify`](https://github.com/justoverclockl/flarum-ext-purify) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-purify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-purify/ru/) |
| [`justoverclock/flarum-ext-pwgen`](https://github.com/justoverclockl/flarum-ext-pwgen) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-pwgen/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-pwgen/ru/) |
| [`justoverclock/flarum-ext-realtimecode`](https://github.com/justoverclockl/flarum-ext-realtimecode) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-realtimecode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-realtimecode/ru/) |
| [`justoverclock/flarum-ext-welcomebox`](https://github.com/justoverclockl/flarum-ext-welcomebox) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-welcomebox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-welcomebox/ru/) |
| [`justoverclock/geo-weather`](https://github.com/justoverclockl/geo-weather) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-geo-weather/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-geo-weather/ru/) |
| [`justoverclock/header-slideshow`](https://github.com/justoverclockl/header-slideshow) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-header-slideshow/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-header-slideshow/ru/) |
| [`justoverclock/hot-discussions`](https://github.com/justoverclockl/hot-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-hot-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-hot-discussions/ru/) |
| [`justoverclock/hot-discussions-cards`](https://github.com/justoverclockl/hot-discussions-cards) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-hot-discussions-cards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-hot-discussions-cards/ru/) |
| [`justoverclock/imdb-api`](https://github.com/justoverclockl/imdb-api) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-imdb-api/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-imdb-api/ru/) |
| [`justoverclock/last-post-useravatar`](https://github.com/justoverclockl/last-post-useravatar) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-last-post-useravatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-last-post-useravatar/ru/) |
| [`justoverclock/last-registered-users`](https://github.com/justoverclockl/last-registered-users) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-last-registered-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-last-registered-users/ru/) |
| [`justoverclock/last-users-posts`](https://github.com/justoverclockl/last-users-posts) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-last-users-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-last-users-posts/ru/) |
| [`justoverclock/profile-stories`](https://github.com/justoverclockl/profile-stories) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-profile-stories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-profile-stories/ru/) |
| [`justoverclock/staff-members-widget`](https://github.com/justoverclockl/staff-member-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-staff-members-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-staff-members-widget/ru/) |
| [`justoverclock/theaudiodb-api`](https://github.com/justoverclockl/theaudiodb-api) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-theaudiodb-api/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-theaudiodb-api/ru/) |
| [`justoverclock/thread-read-time`](https://github.com/justoverclockl/thread-read-time) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-thread-read-time/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-thread-read-time/ru/) |
| [`justoverclock/user-pc-specs`](https://github.com/justoverclockl/user-pc-specs) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-user-pc-specs/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-user-pc-specs/ru/) |
| [`justoverclock/user-statistics`](https://github.com/justoverclockl/user-statistics) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-user-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-user-statistics/ru/) |
| [`justoverclock/youtube-video-feed`](https://github.com/justoverclockl/youtube-video-feed) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-youtube-video-feed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-youtube-video-feed/ru/) |
| [`katosdev/signature`](https://github.com/katosdev/signature) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/katosdev-signature/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/katosdev-signature/ru/) |
| [`kbexit/badge-labels`](https://linkrobins.com/KBExit/flarum-badge-labels.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/kbexit-badge-labels/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/kbexit-badge-labels/ru/) |
| [`kbexit/birdseye`](https://linkrobins.com/KBExit/flarum-birdseye.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/kbexit-birdseye/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/kbexit-birdseye/ru/) |
| [`kbexit/discussion-banners`](https://linkrobins.com/KBExit/flarum-discussion-banners.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/kbexit-discussion-banners/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/kbexit-discussion-banners/ru/) |
| [`klxf/flarum-maintenance`](https://github.com/klxf/flarum-maintenance) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/klxf-maintenance/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/klxf-maintenance/ru/) |
| [`litalino/flarum-blog-article-series`](https://github.com/Litalino/flarum-blog-article-series) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/litalino-blog-article-series/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/litalino-blog-article-series/ru/) |
| [`litalino/flarum-country-flags`](https://github.com/Litalino/flarum-country-flags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/litalino-country-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/litalino-country-flags/ru/) |
| [`litalino/flarum-related-discussions`](https://github.com/Litalino/flarum-related-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/litalino-related-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/litalino-related-discussions/ru/) |
| [`madeyedeer/flarum-pallet-theme`](https://github.com/MadEyeDeer/flarum-pallet-theme) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/madeyedeer-pallet-theme/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/madeyedeer-pallet-theme/ru/) |
| [`maicol07/flarum-ext-sso`](https://github.com/maicol07/flarum-ext-sso) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/maicol07-sso/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/maicol07-sso/ru/) |
| [`malago/flarum-ext-fancybox`](https://github.com/malago86/flarum-ext-fancybox) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/malago-fancybox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/malago-fancybox/ru/) |
| [`matteociaroni/flarum-old-content`](https://github.com/matteociaroni/flarum-old-content) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/matteociaroni-old-content/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/matteociaroni-old-content/ru/) |
| [`matteocontrini/flarum-imgur-upload`](https://github.com/matteocontrini/flarum-imgur-upload) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/matteocontrini-imgur-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/matteocontrini-imgur-upload/ru/) |
| [`michaelbelgium/flarum-discussion-views`](https://github.com/MichaelBelgium/flarum-discussion-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/michaelbelgium-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/michaelbelgium-discussion-views/ru/) |
| [`michaelbelgium/flarum-profile-views`](https://github.com/MichaelBelgium/flarum-profile-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/michaelbelgium-profile-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/michaelbelgium-profile-views/ru/) |
| [`migratetoflarum/canonical`](https://github.com/migratetoflarum/canonical) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/migratetoflarum-canonical/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/migratetoflarum-canonical/ru/) |
| [`migratetoflarum/fake-data`](https://github.com/migratetoflarum/fake-data) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/migratetoflarum-fake-data/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/migratetoflarum-fake-data/ru/) |
| [`miniflar/top-like-givers-widget`](https://github.com/miniflar/top-like-givers-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/miniflar-top-like-givers-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/miniflar-top-like-givers-widget/ru/) |
| [`nearata/flarum-ext-maintenance-mode`](https://github.com/Nearata/flarum-ext-maintenance-mode) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/nearata-maintenance-mode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-maintenance-mode/ru/) |
| [`nearata/flarum-ext-minecraft-avatars`](https://github.com/Nearata/flarum-ext-minecraft-avatars) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/nearata-minecraft-avatars/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-minecraft-avatars/ru/) |
| [`nearata/flarum-ext-password-strength-enforcer`](https://github.com/Nearata/flarum-ext-password-strength-enforcer) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/nearata-password-strength-enforcer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-password-strength-enforcer/ru/) |
| [`nearata/flarum-ext-signup-confirm-password`](https://github.com/Nearata/flarum-ext-signup-confirm-password) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/nearata-signup-confirm-password/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-signup-confirm-password/ru/) |
| [`neoncube/flarum-private-messages`](https://github.com/neoncube2/flarum-private-messages) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/neoncube-private-messages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/neoncube-private-messages/ru/) |
| [`nosun/reply-to-see`](https://github.com/nosun/flarum-ext-reply2see) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/nosun-reply-to-see/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nosun-reply-to-see/ru/) |
| [`ordinaryjellyfish/flarum-dicebear`](https://github.com/OrdinaryJellyfish/flarum-dicebear) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ordinaryjellyfish-dicebear/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ordinaryjellyfish-dicebear/ru/) |
| [`ordinaryjellyfish/sentra`](https://github.com/OrdinaryJellyfish/sentra) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ordinaryjellyfish-sentra/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ordinaryjellyfish-sentra/ru/) |
| [`pianotell/flarum-ext-flamoji`](https://github.com/PrimateCoder/flarum-flamoji) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/pianotell-flamoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/pianotell-flamoji/ru/) |
| [`quasimo/flarum-ext-carousel-grids`](https://github.com/Quasimo/flarum-ext-carousel-grids) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/quasimo-carousel-grids/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/quasimo-carousel-grids/ru/) |
| [`quasimo/flarum-ext-llms-txt`](https://github.com/Quasimo/flarum-ext-llms-txt) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/quasimo-llms-txt/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/quasimo-llms-txt/ru/) |
| [`quasimo/flarum-ext-tag-sidebar`](https://github.com/Quasimo/flarum-ext-tag-sidebar) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/quasimo-tag-sidebar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/quasimo-tag-sidebar/ru/) |
| [`ralkage/flarum-ext-account-lockout`](https://github.com/Ralkage/flarum-ext-account-lockout) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ralkage-account-lockout/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ralkage-account-lockout/ru/) |
| [`ralkage/flarum-ext-ad-management`](https://github.com/Ralkage/flarum-ext-ad-management) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ralkage-ad-management/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ralkage-ad-management/ru/) |
| [`ralkage/flarum-ext-cap-captcha`](https://github.com/Ralkage/flarum-ext-cap-captcha) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ralkage-cap-captcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ralkage-cap-captcha/ru/) |
| [`ralkage/flarum-ext-linked-accounts`](https://github.com/Ralkage/flarum-ext-linked-accounts) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ralkage-linked-accounts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ralkage-linked-accounts/ru/) |
| [`ralkage/flarum-ext-profile-messages`](https://github.com/Ralkage/flarum-ext-profile-messages) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ralkage-profile-messages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ralkage-profile-messages/ru/) |
| [`ralkage/flarum-ext-word-censor`](https://github.com/Ralkage/flarum-ext-word-censor) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ralkage-word-censor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ralkage-word-censor/ru/) |
| [`ralkage/flarum-ext-word-counter`](https://github.com/Ralkage/flarum-ext-word-counter) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ralkage-word-counter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ralkage-word-counter/ru/) |
| [`ralkage/flarum-hcaptcha`](https://github.com/Ralkage/flarum-hcaptcha) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ralkage-hcaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ralkage-hcaptcha/ru/) |
| [`rehiy/flarum-reply-to-see`](https://github.com/rehiy/flarum-reply-to-see) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/rehiy-reply-to-see/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/rehiy-reply-to-see/ru/) |
| [`resofire/blog-cards`](https://github.com/ResofireV2/blog-cards) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/resofire-blog-cards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/resofire-blog-cards/ru/) |
| [`resofire/digest-mail`](https://github.com/ResofireV2/digest-mail) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/resofire-digest-mail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/resofire-digest-mail/ru/) |
| [`resofire/menu-control`](https://github.com/ResofireV2/menu-control) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/resofire-menu-control/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/resofire-menu-control/ru/) |
| [`rob006/flarum-ext-last-post-avatar`](https://github.com/rob006-software/flarum-ext-last-post-avatar) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/rob006-last-post-avatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/rob006-last-post-avatar/ru/) |
| [`serakoi/flarum-hideprofile`](https://github.com/ThatKoffe/flarum-hideprofile) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/serakoi-hideprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/serakoi-hideprofile/ru/) |
| [`startracex/flarum-dark`](https://github.com/startracex/flarum-dark) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/startracex-dark/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/startracex-dark/ru/) |
| [`sycho/flarum-advanced-extension-categories`](https://github.com/SychO9/flarum-advanced-extension-categories) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/sycho-advanced-extension-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sycho-advanced-extension-categories/ru/) |
| [`sycho/flarum-github-milestone`](https://github.com/SychO9/flarum-github-milestone) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/sycho-github-milestone/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sycho-github-milestone/ru/) |
| [`sycho/flarum-private-facade`](https://github.com/SychO9/flarum-private-facade) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/sycho-private-facade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sycho-private-facade/ru/) |
| [`sycho/flarum-profile-cover`](https://github.com/SychO9/flarum-profile-cover) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/sycho-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sycho-profile-cover/ru/) |
| [`umhelper/oauth-clerk`](https://github.com/UMHelper/flarum-ext-oauth-clerk) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/umhelper-oauth-clerk/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/umhelper-oauth-clerk/ru/) |
| [`walsgit/flarum-discussion-cards`](https://github.com/WalsGit/flarum-discussion-cards) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/walsgit-discussion-cards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/walsgit-discussion-cards/ru/) |
| [`walsgit/recycle-bin`](https://github.com/WalsGit/recycle-bin) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/walsgit-recycle-bin/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/walsgit-recycle-bin/ru/) |
| [`webbinaro/flarum-calendar`](https://github.com/eddiewebb/flarum-calendar) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/webbinaro-calendar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/webbinaro-calendar/ru/) |
| [`xsoft-ict/mason-tag`](https://github.com/xsoft-ict/fof-mason-tag) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/xsoft-ict-mason-tag/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/xsoft-ict-mason-tag/ru/) |
| [`ziiven/flarum-post-number`](https://github.com/Ziiven/flarum-post-number) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ziiven-post-number/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ziiven-post-number/ru/) |

<!-- various-extensions-list-stop -->

### Premium extensions

<!-- premium-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`blomstra/payments`](https://flarum.org/extension/blomstra/payments) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/blomstra-payments/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-payments/ru/) |
| [`blomstra/readme`](https://flarum.org/extension/blomstra/readme) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/blomstra-readme/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-readme/ru/) |
| [`blomstra/realtime`](https://flarum.org/extension/blomstra/realtime) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/blomstra-realtime/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-realtime/ru/) |
| [`datitisev/flarum-backup`](https://flarum.org/extension/datitisev/flarum-backup) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/datitisev-backup/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datitisev-backup/ru/) |
| [`datitisev/flarum-maintenance`](https://flarum.org/extension/datitisev/flarum-maintenance) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/datitisev-maintenance/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datitisev-maintenance/ru/) |
| [`davwheat/virtual-authors`](https://flarum.org/extension/davwheat/virtual-authors) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/davwheat-virtual-authors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/davwheat-virtual-authors/ru/) |
| [`glowingblue/localizd`](https://flarum.org/extension/glowingblue/localizd) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/glowingblue-localizd/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/glowingblue-localizd/ru/) |
| [`ianm/translate`](https://flarum.org/extension/ianm/translate) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/ianm-translate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-translate/ru/) |
| [`justoverclock/auto-post-badge-pro`](https://flarum.org/extension/justoverclock/auto-post-badge-pro) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-auto-post-badge-pro/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-auto-post-badge-pro/ru/) |
| [`justoverclock/discussion-tags`](https://flarum.org/extension/justoverclock/discussion-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-discussion-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-discussion-tags/ru/) |
| [`justoverclock/frontend-blog`](https://flarum.org/extension/justoverclock/frontend-blog) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-frontend-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-frontend-blog/ru/) |
| [`justoverclock/related-discussions`](https://flarum.org/extension/justoverclock/related-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-related-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-related-discussions/ru/) |
| [`justoverclock/reputation-score`](https://flarum.org/extension/justoverclock/reputation-score) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-reputation-score/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-reputation-score/ru/) |
| [`justoverclock/website-live-screenshot`](https://flarum.org/extension/justoverclock/website-live-screenshot) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/justoverclock-website-live-screenshot/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-website-live-screenshot/ru/) |
| [`kilowhat/flarum-ext-cimaise`](https://flarum.org/extension/kilowhat/flarum-ext-cimaise) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/kilowhat-cimaise/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/kilowhat-cimaise/ru/) |
| [`v17development/flarum-support`](https://flarum.org/extension/v17development/flarum-support) | [![Translation status](https://weblate.rob006.net/widgets/flarum/ru/v17development-support/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/v17development-support/ru/) |

<!-- premium-extensions-list-stop -->


## Credits

This language pack is part of the [Flarum translations collective](https://github.com/rob006-software/flarum-translations).

Translations of dates come from [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/ru.js).
