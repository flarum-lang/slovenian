# Slovenian language pack for [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/slovenian?color=success&label=stable)](https://packagist.org/packages/flarum-lang/slovenian)
[![License](https://img.shields.io/packagist/l/flarum-lang/slovenian)](https://packagist.org/packages/flarum-lang/slovenian)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/slovenian)](https://packagist.org/packages/flarum-lang/slovenian/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/slovenian)](https://packagist.org/packages/flarum-lang/slovenian/stats)

Slovenian translations for Flarum and popular extensions ([full list](#translation-status)). Requires Flarum <!-- flarum-version-start -->`1.6.0`<!-- flarum-version-stop --> or newer.

<!-- flarum-lines-start -->

You are viewing the language pack for **Flarum 1.x**. You can check which version your forum uses on the dashboard of the admin panel.

Does your forum use Flarum 2.x? [Go to the language pack for Flarum 2.x](https://github.com/flarum-lang/slovenian/tree/2.x).

<!-- flarum-lines-stop -->


## Translating

**[Translate to Slovenian on Weblate](https://weblate.rob006.net/languages/sl/flarum/)**

Translations are made on Weblate, no coding or Git knowledge is needed. You can also open a pull request in [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/master) (`master` branch, `translations/sl/` directory). Do not edit translation files in this repository, they are generated and your changes would be overwritten.


## Maintainers

<!-- maintainers-start -->

**This language pack has no maintainer.** Nobody reviews its translations, and new versions are published automatically after about a week.

If you speak this language and want to look after this language pack, write in [this discussion](https://discuss.flarum.org/d/27519-the-flarum-language-project).

<!-- maintainers-stop -->


## Installation

With [Composer](https://getcomposer.org/), in the directory of your forum:

<!-- install-command-start -->

```console
composer require "flarum-lang/slovenian:*"
```

<!-- install-command-stop -->

With [Extension Manager](https://github.com/flarum/extension-manager): find `flarum-lang/slovenian` in the admin panel and install it.

Then enable the language pack in the admin panel. You can make it the default language on the *Basics* page.


## Updating

```console
composer update flarum-lang/slovenian
php flarum cache:clear
```

After updating with Extension Manager, clear the cache in the admin panel: open the *Tools* menu on the dashboard and select *Clear Cache*.


## Unstable version

The unstable version has the newest translations, before they are reviewed and released. Install it with Composer:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/slovenian:1.x-dev|2.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

To go back to stable releases, run the command from [Installation](#installation) and clear the cache.


## Problems and suggestions

Report them in [GitHub issues](https://github.com/flarum-lang/slovenian/issues) or on the [forum](https://discuss.flarum.org/d/40211).


## Translation status

### Flarum core

| Component | Status |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Translation status](https://weblate.rob006.net/widgets/flarum/sl/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/core/sl/) |
| Validation | [![Translation status](https://weblate.rob006.net/widgets/flarum/sl/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/validation/sl/) |

### Official extensions

<!-- flarum-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Translation status](https://weblate.rob006.net/widgets/flarum/sl/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-approval/sl/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Translation status](https://weblate.rob006.net/widgets/flarum/sl/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-bbcode/sl/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Translation status](https://weblate.rob006.net/widgets/flarum/sl/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-emoji/sl/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/sl/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-flags/sl/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Translation status](https://weblate.rob006.net/widgets/flarum/sl/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-likes/sl/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Translation status](https://weblate.rob006.net/widgets/flarum/sl/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-lock/sl/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Translation status](https://weblate.rob006.net/widgets/flarum/sl/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-markdown/sl/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/sl/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-mentions/sl/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Translation status](https://weblate.rob006.net/widgets/flarum/sl/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-nicknames/sl/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Translation status](https://weblate.rob006.net/widgets/flarum/sl/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-sticky/sl/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/sl/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-subscriptions/sl/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/sl/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-tags/sl/) |

<!-- flarum-extensions-list-stop -->

### Friends of Flarum extensions

<!-- fof-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Translation status](https://weblate.rob006.net/widgets/flarum/sl/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-byobu/sl/) |
| [`fof/discussion-views`](https://github.com/FriendsOfFlarum/discussion-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum/sl/fof-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-views/sl/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Translation status](https://weblate.rob006.net/widgets/flarum/sl/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-upload/sl/) |

<!-- fof-extensions-list-stop -->

### Community extensions

<!-- various-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`clarkwinkelmann/flarum-ext-composer-page`](https://github.com/clarkwinkelmann/flarum-ext-composer-page) | [![Translation status](https://weblate.rob006.net/widgets/flarum/sl/clarkwinkelmann-composer-page/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-composer-page/sl/) |
| [`littlecxm/flarum-reply-to-see`](https://github.com/littlecxm/flarum-reply-to-see) | [![Translation status](https://weblate.rob006.net/widgets/flarum/sl/littlecxm-reply-to-see/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/littlecxm-reply-to-see/sl/) |
| [`malago/flarum-ads`](https://github.com/malago86/flarum-ads) | [![Translation status](https://weblate.rob006.net/widgets/flarum/sl/malago-ads/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/malago-ads/sl/) |
| [`malago/flarum-ext-fancybox`](https://github.com/malago86/flarum-ext-fancybox) | [![Translation status](https://weblate.rob006.net/widgets/flarum/sl/malago-fancybox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/malago-fancybox/sl/) |
| [`michaelbelgium/flarum-profile-views`](https://github.com/MichaelBelgium/flarum-profile-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum/sl/michaelbelgium-profile-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/michaelbelgium-profile-views/sl/) |
| [`nearata/flarum-ext-signup-confirm-password`](https://github.com/Nearata/flarum-ext-signup-confirm-password) | [![Translation status](https://weblate.rob006.net/widgets/flarum/sl/nearata-signup-confirm-password/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-signup-confirm-password/sl/) |

<!-- various-extensions-list-stop -->

### Premium extensions

<!-- premium-extensions-list-start -->

| Extension | Status |
| --- | --- |

<!-- premium-extensions-list-stop -->


## Credits

This language pack is part of the [Flarum translations collective](https://github.com/rob006-software/flarum-translations).

Translations of dates come from [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/sl.js).
