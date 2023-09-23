[« FreeScout Security](https://github.com/freescout-helpdesk/freescout/wiki/FreeScout-Security)

You can read how FreeScout Team ensures dependencies security [here](https://github.com/freescout-helpdesk/freescout/wiki/Development-Guide#maintaining-security-and-laravel-no-upgrade-policy).

Below is the list of known security issues in dependencies along with the information on patches fixing them in FreeScout.

## laravel/framework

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
