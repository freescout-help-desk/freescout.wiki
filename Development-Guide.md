## General Guidelines

  * Feel free to impelement and push any **HelpScout** functionality which is not implemented yet.
  * Please stick to the HelpScout design and functionality, no need to reinvent the wheel. **FreeScout** provides all the HelpScout features out of the box plus several [most needed extra features](https://feedback.userreport.com/25a3cb5f-e4bd-4470-b6f3-79fcfaa8e90f/#ideas/popular). Additional features are added by developing [plugins](https://github.com/freescout-helpdesk/freescout/wiki/FreeScout-Plugins-Development) for FreeScout.
  * FreeScout API must be completely equal to [HelpScout's API](https://developer.helpscout.com/help-desk-api/)
  * All strings must be translatable.
  * Design must be mobile friendly.
  * Always use `User::dateFormat($date, $format)` function to display dates to take user's timezone and time format into account.
  * User only [Bootstrap Icons](https://glyphicons.bootstrapcheatsheets.com/).
  * Always specify length for strings in migrations.
  * In `composer.json` make sure to specify only exact versions of packages (example: 1.0.2)
  * `/vendor` directory is committed to make installation process super easy (read more <a href="https://www.codeenigma.com/build/blog/do-you-really-need-composer-production">here</a> and <a href="https://getcomposer.org/doc/faqs/should-i-commit-the-dependencies-in-my-vendor-directory.md">here</a>).
  * Do not use `--no-dev` flag when running `composer update`, all packages including dev packages must be always present and committed.

## Contributing

1. Make sure that the feature you are going to develop is not being developed by someone else by checking [issues](https://github.com/freescout-helpdesk/freescout/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+label%3A%22contributing%22) with `contributing` label.
1. Create an [issue](https://github.com/freescout-helpdesk/freescout/issues) to let others know that you are developing this or that feature to avoid developing the same feature by different programmers. Make sure to assign `contributing` label the issue.
1. Create a personal fork of the project on Github.
1. Clone the fork on your local machine, your remote repo on Github is called `origin`.
1. Add the original repository as a remote called `upstream`.
1. Pull upstream changes into your local repository.
1. Create a new branch to work on from `master`.
1. Implement/fix your feature (comment your code, follow the code style of the project).
1. Write or adapt tests as needed.
1. Squash your commits into a single commit with git's interactive rebase. Create a new branch if necessary.
1. Push your branch to your fork on Github, the remote origin.
1. From your fork open a pull request in the `master` branch.

## Useful Links

* [Laravel 5.5 Docs](https://laravel.com/docs/5.5/)
* [Bootstrap 3.3.7](https://getbootstrap.com/docs/3.3/)
* [Bootstrap Icons](https://glyphicons.bootstrapcheatsheets.com/)

## Testing

### Sending Emails
You may use a service like [Mailtrap](https://mailtrap.io/register/signup) and the SMTP as sending method to send email messages to a ["dummy" mailbox](https://mailtrap.io/inboxes) where you may view them in a true email client. 