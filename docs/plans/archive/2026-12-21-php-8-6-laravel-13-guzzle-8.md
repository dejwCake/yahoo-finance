# PHP 8.6, Laravel 13, Guzzle 8

## Goal

- Dev/QA Docker images and CI tooling on PHP 8.6 (`dejwcake/php8.6:1`, `dejwcake/phpqa8.6:1`).
- CI tests on PHP 8.2, 8.3, 8.4, 8.5 and 8.6; coverage on 8.6.
- Allow Laravel 13 (`illuminate/*` `^13.0`), Guzzle 8 (`^8.0`) and PHPUnit 13 (`^13.0`).
- Keep existing lower bounds so PHP 8.2 / Laravel 10 / Guzzle 7 consumers still install (widening only → minor version).

## Code impact

- Guzzle 8 (PSR-7 3.x) rejects non-string header values: cast `X-API-KEY` to string in
  `YahooFinanceServiceProvider` (an unset `YAHOO_FINANCE_API_KEY` is `null`).

## Done when

- `composer update` resolves to Laravel 13 / Guzzle 8 / PHPUnit 13 on 8.6.
- phpcs, phpcs compatibility, phpstan, phpmd and phpunit green on 8.6.
- phpunit green on 8.2–8.5 with `composer update` (lowest PHP-compatible resolution per image).
