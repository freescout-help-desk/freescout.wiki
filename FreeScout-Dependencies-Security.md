[« FreeScout Security](https://github.com/freescout-helpdesk/freescout/wiki/FreeScout-Security)

You can read how FreeScout Team ensures dependencies security [here](https://github.com/freescout-helpdesk/freescout/wiki/Development-Guide#maintaining-security-and-laravel-no-upgrade-policy).

Below is the list of known security issues in dependencies along with the information on patches fixing them in FreeScout.

***
> `nesbot/carbon` **Carbon: CarbonInterval::fromString() takes quadratic time in the number of parts (CPU exhaustion from a long duration string)**
>
> https://github.com/advisories/GHSA-5m4p-gmwq-gpww
> 
> _Fix: [ea046d5ad](https://github.com/freescout-help-desk/freescout/commit/ea046d5ad)_

***
> `laravel/framework` **Laravel: Nested sometimes validation rules skipped when value is __missing__**
>
> https://github.com/advisories/GHSA-f3ph-5p6j-34xr
> 
> _Fix: [97b23622b](https://github.com/freescout-help-desk/freescout/commit/97b23622b)_

***
> `laravel/framework` **Laravel: SQL Injection in Laravel PostgreSQL Query Grammar**
>
> https://github.com/advisories/GHSA-hmj2-jgmw-v4m4
> 
> _Fix: [1f9dc56a5](https://github.com/freescout-help-desk/freescout/commit/1f9dc56a5)_

***
> `laravel/framework` **Laravel: Empty array key validation bypass**
>
> https://github.com/advisories/GHSA-cq3g-fj94-c8p3
> 
> _Fix: [249ab8569](https://github.com/freescout-help-desk/freescout/commit/249ab8569)_

***
> `laravel/framework` **Laravel: `in` / `Rule::in` validation rule bypass via loose comparison**
>
> https://github.com/advisories/GHSA-h2hg-mfj4-rg7q
> 
> _Fix: [781870dca](https://github.com/freescout-help-desk/freescout/commit/781870dca)_

***
> `laravel/framework` **Laravel: Validation exists rule can be bypassed with integer or boolean input on MySQL/MariaDB**
>
> https://github.com/advisories/GHSA-wwq3-m3j5-wv66
> 
> _Fix: [430bf52e9](https://github.com/freescout-help-desk/freescout/commit/430bf52e9)_

***
> `symfony/http-kernel` **Symfony: Inline Fragments Let Untrusted Forwarded Headers Set the Host, Scheme and Port of the URLs Generated for the Main Request**
>
> https://github.com/advisories/GHSA-wg5q-m2ww-f3c9
> 
> _Fix: [7cdd52105](https://github.com/freescout-help-desk/freescout/commit/7cdd52105)_

***
> `laravel/framework` **Laravel TokenGuard authentication bypass through non-string API credentials**
>
> https://github.com/advisories/GHSA-f9x3-7vq9-cph6
> 
> _Fix: [1df4b8b](https://github.com/freescout-help-desk/freescout/commit/1df4b8b)_

***
> `league/flysystem` **Flysystem: WhitespacePathNormalizer's control-character (CorruptedPathDetected) check is bypassed by malformed UTF-8 in the path, affecting every adapter**
>
> https://github.com/advisories/GHSA-cxf4-7mrp-vvpr
> 
> _Fix: [9dab31f](https://github.com/freescout-help-desk/freescout/commit/9dab31fc9fe5b812f107d8efd40a2180f61a60fc)_

***
> `laravel/framework` **Laravel Framework: CRLF injection in default email rule**
>
> https://github.com/advisories/GHSA-5vg9-5847-vvmq
> 
> _Fix: [5f2925ef](https://github.com/freescout-help-desk/freescout/commit/5f2925ef)_

***
> `symfony/routing` **UrlGenerator Dot-Segment Encoding Skips Every Other Chained `../` or `./` → Generated URL Collapses Off-Route Under RFC 3986 Normalization**
>
> https://github.com/advisories/GHSA-h5x3-xfc9-m39h
> 
> _Fix: [5f2925ef](https://github.com/freescout-help-desk/freescout/commit/5f2925ef)_

***
> `guzzlehttp/guzzle` **GHSA-wpwq-4j6v-78m3: Dot-Only Cookie Domains Match All Hosts**
>
> https://github.com/advisories/GHSA-wpwq-4j6v-78m3
> 
> _Fix: [637fce7d](https://github.com/freescout-help-desk/freescout/commit/637fce7d)_

***
> `guzzlehttp/guzzle` **GHSA-cwxw-98qj-8qjx: Dot-Only Cookie Domains Match All Hosts**
>
> https://github.com/advisories/GHSA-cwxw-98qj-8qjx
> 
> _Fix: [e188765c](https://github.com/freescout-help-desk/freescout/commit/e188765c)_

***
> `guzzlehttp/psr7` **GHSA-34xg-wgjx-8xph: guzzlehttp/psr7 has Host Confusion via Authority Reinterpretation**
>
> https://github.com/advisories/GHSA-34xg-wgjx-8xph
> 
> _Fix: [5b5ce88a](https://github.com/freescout-help-desk/freescout/commit/5b5ce88a)_

***
> `guzzlehttp/psr7` **GHSA-hq7v-mx3g-29hw: Reject control and whitespace characters in URI host components**
>
> https://github.com/advisories/GHSA-hq7v-mx3g-29hw
> 
> _Fix: [7337879a](https://github.com/freescout-help-desk/freescout/commit/7337879a)_

***
> `guzzlehttp/psr7` **GHSA-vm85-hxw5-5432: Mitigate CRLF Injection in HTTP Start-Line Serialization**
>
> https://github.com/advisories/GHSA-vm85-hxw5-5432
> 
> _Fix: [adec0de3](https://github.com/freescout-help-desk/freescout/commit/adec0de3)_

***
> `symfony/routing` **CVE-2026-45065: Symfony has a UrlGenerator Route-Requirement Bypass via Unanchored Regex Alternation → Off-Site //host URL Injection**
>
> https://github.com/advisories/GHSA-72xp-p242-47p9
> 
> _Fix: [e2b4151](https://github.com/freescout-help-desk/freescout/commit/e2b4151e788cb0c0a6fcf0c157379202f77b7363)_

> `phpunit/phpunit` **GHSA-qrr6-mg7r-m243: PHPUnit has Argument injection via newline in PHP INI values that are forwarded to child processes**
>
> https://github.com/advisories/GHSA-qrr6-mg7r-m243
> 
> _Fix: [25edceb](https://github.com/freescout-help-desk/freescout/commit/25edcebd770aa92285c7689736138fcc31a6f355)_

> `psy/psysh` **CVE-2026-25129: PsySH has Local Privilege Escalation via CWD .psysh.php auto-load**
>
> https://github.com/freescout-help-desk/freescout/security/dependabot/96
> 
> _Fix: [e76b683](https://github.com/freescout-help-desk/freescout/commit/e76b683d8516fde524dfe22e1cb4e466a73108cd)_

> `symfony/process` **CVE-2026-24739: Symfony's incorrect argument escaping under MSYS2/Git Bash can lead to destructive file operations on Windows**
>
> https://github.com/freescout-help-desk/freescout/security/dependabot/95
> 
> _Fix: [2919365](https://github.com/freescout-help-desk/freescout/commit/2919365ca0ba194b5dc470e57646705a0899b80b)_

> `phpunit/phpunit` **CVE-2026-24765: PHPUnit Vulnerable to Unsafe Deserialization in PHPT Code Coverage Handling**
>
> https://github.com/freescout-help-desk/freescout/security/dependabot/94
> 
> _Fix: [c862181](https://github.com/freescout-help-desk/freescout/commit/c8621813b8ee179c184023067de1f9653e02c2e9)_

> `symfony/http-foundation` **CVE-2025-64500: Symfony's incorrect parsing of PATH_INFO can lead to limited authorization bypass**
>
> https://github.com/freescout-help-desk/freescout/security/dependabot/93
> 
> _Fix: [4b67a88](https://github.com/freescout-help-desk/freescout/commit/4b67a88227bb61248efcae9e89dfca28d32229b3)_


_Before November 20225:_
***

#### laravel/framework

```
Laravel environment manipulation via query string
https://github.com/advisories/GHSA-gv7v-rgg6-548h
```
_Fix: [f411f8c](https://github.com/freescout-help-desk/freescout/commit/f411f8cf5a5f60b4dad71900560072ac62997a66)_

```
RCE vulnerability in "cookie" session driver
https://blog.laravel.com/laravel-cookie-security-releases
```
_Fix: [822fb85](https://github.com/freescout-helpdesk/freescout/commit/822fb85f1c534131a02274971a19dd50a2109c8b)_


***


```
CVE-2021-43808: Possible cross-site scripting (XSS) vulnerability in the Blade templating engine
https://github.com/laravel/framework/security/advisories/GHSA-66hf-2p6w-jqfw
```
_Fix: [1e871813](https://github.com/freescout-helpdesk/freescout/commit/1e871813)_

***


```
Guard bypass in Eloquent models
https://blog.laravel.com/security-release-laravel-61834-7232
```
_Fix: [21d86327](https://github.com/freescout-helpdesk/freescout/commit/21d86327)_

***

```
GHSA-6jvx-8ch9-j2jr: Laravel Cookie serialization vulnerability
https://github.com/advisories/GHSA-6jvx-8ch9-j2jr
```
_Fix: [83636503](https://github.com/freescout-helpdesk/freescout/commit/83636503)_

***

```
CVE-2018-15133: Laravel Framework RCE Vulnerability 
https://github.com/advisories/GHSA-qvqm-h22r-4cp9

GHSA-qm5c-m76r-2hfr: Laravel RCE vulnerability in "cookie" session driver
https://github.com/advisories/GHSA-qm5c-m76r-2hfr
```
_Fix: [83636503](https://github.com/freescout-helpdesk/freescout/commit/83636503)_

***

```
CVE-2020-19316: OS Command Injection in Laravel Framework 
https://github.com/advisories/GHSA-w2pm-r78h-4m7v  
```
_Fix: [cf072514](https://github.com/freescout-helpdesk/freescout/commit/cf072514)_

***

```
CVE-2020-24941: Improper Input Validation in Laravel
https://github.com/advisories/GHSA-w68r-5p45-5rqp  
```
_Fix: [21d86327](https://github.com/freescout-helpdesk/freescout/commit/21d86327)_

#### symfony/http-foundation

```
CVE-2019-10913: Reject invalid HTTP method overrides
https://symfony.com/cve-2019-10913
```
_Fix: [ba8296ef](https://github.com/freescout-helpdesk/freescout/commit/ba8296ef)_

***


```
CVE-2019-18888: CVE-2019-18888: Prevent argument injection in a MimeTypeGuesser
https://symfony.com/cve-2019-18888
```
_Fix: [c6b50b2c](https://github.com/freescout-helpdesk/freescout/commit/c6b50b2c)_

#### symfony/http-kernel

```
CVE-2022-24894: CVE-2022-24894: Prevent storing cookie headers in HttpCache
https://symfony.com/cve-2022-2489
```
_Fix: [9c1c1806](https://github.com/freescout-helpdesk/freescout/commit/9c1c1806)_

***


```
CVE-2019-18887: CVE-2019-18887: Use constant time comparison in UriSigner
https://symfony.com/cve-2019-18887
```
_Fix: [6bb91df7](https://github.com/freescout-helpdesk/freescout/commit/6bb91df7)_

#### barryvdh/laravel-translation-manager

```
Stored XSS in Laravel Translation Manager
https://github.com/barryvdh/laravel-translation-manager/security/advisories/GHSA-j226-63j7-qrqh
```
_Fix: [570e3b9](https://github.com/freescout-help-desk/freescout/commit/570e3b9)_

```
Possibility for Denial of Service by overwriting PHP files with language export
https://github.com/advisories/GHSA-w68r-5p45-5rqp
```
_Fix: [61335476](https://github.com/freescout-helpdesk/freescout/commit/61335476)_

#### webklex/laravel-imap

```
CVE-2023-35169: php-imap vulnerable to RCE through a directory traversal vulnerability
https://github.com/advisories/GHSA-47p7-xfcc-4pv9
```
_Fix: [d62bf49e](https://github.com/freescout-helpdesk/freescout/commit/d62bf49e)_

#### webklex/php-imap

```
CVE-2023-35169: php-imap vulnerable to RCE through a directory traversal vulnerability
https://github.com/advisories/GHSA-47p7-xfcc-4pv9
```
_Fix: [d62bf49e](https://github.com/freescout-helpdesk/freescout/commit/d62bf49e)_

***