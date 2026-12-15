# expcomponents-mail

The component allows you construct and/or parse Mail messages conforming to  the mail standard. It has support for attachments, multipart messages and HTML  mail. It also interfaces with SMTP to send mail or IMAP, POP3 or mbox to  retrieve e-mail.

This is the Exponential Components fork of [zetacomponents/Mail](https://github.com/zetacomponents/Mail),
maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else
who uses the Zeta Components Mail component on current PHP versions. All credit for the
component goes to the Zeta Components authors listed in `composer.json` and `CREDITS`;
the upstream copyright notices (`NOTICE`) and the Apache License 2.0 (`LICENSE.txt`)
are kept unchanged.

## What is different from upstream

- The package is `se7enxweb/expcomponents-mail` and replaces `zetacomponents/mail`,
  so a project that requires the upstream package gets this one in its place.
- It requires the Exponential forks of the components it builds on (`se7enxweb/expcomponents-base`),
  which replace their upstream packages in the same way.
- The class names (`ezc*`) and the API are unchanged.
- Changes made in this fork are listed in `ChangeLog`.

## Installation

```bash
composer require se7enxweb/expcomponents-mail
```

## Tests

```bash
composer update
vendor/bin/phpunit
```

The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4, 8.5 and 8.6.

## PHP 8.6 compatibility

The component runs on PHP 8.6 without deprecations from its own code.

### What was checked

- The test suite ran on PHP 8.6 with `error_reporting=-1`, `display_errors=1` and
  PHPUnit's `convertDeprecationsToExceptions="true"`, so any deprecation, notice or
  warning raised by the component fails the test that triggered it. The same run on
  PHP 8.5 gave the same result.
- Every file in `src/` and `tests/` passed `php -l` on PHP 7.4 (the oldest version
  the CI covers), 8.0 and 8.6.
- `src/` was searched for the constructs PHP 8.5 deprecated and 8.6 keeps
  deprecated: the backtick operator, the non-canonical casts `(boolean)`,
  `(integer)`, `(double)` and `(binary)`, `__sleep()`/`__wakeup()`, `case` labels
  ending in a semicolon, and the no-op resource closers (`curl_close()`,
  `xml_parser_free()`, `finfo_close()`, `imagedestroy()`).
- The repository configures no static analysis (PHPStan or PHPCompatibility).

### What changed

Only a helper script needed a change: `tests/transports/data/parse-script.php`
registered its autoloader with `__autoload()`, which PHP 8.0 removed; it now uses
`spl_autoload_register()`. The one closer in `src/`, `finfo_close()` in
`ezcMailFileDisk`, has been called only before PHP 8.5 since an earlier release.

### PHP 8.6 changes relevant to this component

- `finfo_close()` is deprecated since PHP 8.5 (the object is freed when it goes out of
  scope); the component skips the call on 8.5 and later.
- Implicitly nullable parameters, dynamic properties and passing null to non-nullable
  internal parameters (deprecated in 8.4, 8.2 and 8.1) do not occur in the tested
  paths.

### Where problems could still come up

- Code paths the tests do not reach, including deprecated functions kept behind a
  PHP version check and properties set dynamically by calling code.
- The IMAP and POP3 transports are not covered: their tests (`tests/transports`)
  need live servers and are excluded from the suite, as in CI. The SMTP transport is
  covered through the fake SMTP server in `tests/local_smtp`, including STARTTLS.
- Behaviour of the `iconv`, `mbstring`, `openssl` and `fileinfo` extensions (charset
  conversion, TLS negotiation, MIME detection) can differ between PHP builds and
  platforms.
- Two tests, `testAddAttachmentUnreadable` and `testMailHtmlWithImagesUnreadable`,
  fail when the suite runs as root, because root can read a file with mode 0000.
  This is the same on every PHP version; run the suite as an ordinary user.
- Third-party dependencies, including `se7enxweb/expcomponents-base`, are checked
  in their own repositories.

### Detecting problems

Run with all errors shown (`error_reporting=E_ALL`, `display_errors=1` or a log that
records deprecations), and run the component's tests on the PHP version in use:

```bash
composer update
php -d error_reporting=-1 -d display_errors=1 vendor/bin/phpunit
```

### Reporting issues

Report problems at https://github.com/se7enxweb/expcomponents-mail/issues with the PHP
version, the platform and the full message.

## License

Apache License 2.0, see `LICENSE.txt` and `NOTICE`.
