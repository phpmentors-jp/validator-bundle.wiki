# PHPMentorsValidatorBundle

Validation enhancements for Symfony applications

[![Total Downloads](https://poser.pugx.org/phpmentors/validator-bundle/downloads.png)](https://packagist.org/packages/phpmentors/validator-bundle)
[![Latest Stable Version](https://poser.pugx.org/phpmentors/validator-bundle/v/stable.png)](https://packagist.org/packages/phpmentors/validator-bundle)
[![Latest Unstable Version](https://poser.pugx.org/phpmentors/validator-bundle/v/unstable.png)](https://packagist.org/packages/phpmentors/validator-bundle)

## Features

* Namespace alias configuration
* Constraints
  * AtLeastOneOf
  * Range
  * ServiceCallback

## Requirements

* PHP `5.3.9` or greater
* [Doctrine Annotations](http://doctrine-common.readthedocs.org/en/latest/reference/annotations.html) `1.0` or greater
* [Symfony Config component](http://symfony.com/doc/current/components/config/index.html) `2.8.0` or greater
* [Symfony DependencyInjection component](http://symfony.com/doc/current/components/dependency_injection/index.html) `2.8.0` or greater
* [Symfony HttpKernel component](http://symfony.com/doc/current/components/http_kernel/index.html) `2.8.0` or greater
* [Symfony Validator component](https://github.com/symfony/Validator) `2.8.0` or greater

## Installation

`PHPMentorsValidatorBundle` can be installed using [Composer](http://getcomposer.org/).

First, add the dependency to `phpmentors/validator-bundle` into your `composer.json` file as the following:

**Stable version**:

```
composer require phpmentors/validator-bundle "1.3.*"
```

**Development version**:

```
composer require phpmentors/validator-bundle "~1.4@dev"
```

Second, add `PHPMentorsValidatorBundle` into your bundles to register in `AppKernel::registerBundles()` as the following:

```php
...
class AppKernel extends Kernel
{
    public function registerBundles()
    {
        $bundles = array(
            ...
            new PHPMentors\ValidatorBundle\PHPMentorsValidatorBundle(),
        );
        ...
```

## Documentation

* [Release Notes](https://github.com/phpmentors-jp/validator-bundle/releases)

### Namespace alias configuration

This feature allows you to add namespace aliases with configuration. To use this feature add any alias and namespace pair to `phpmentors_validator.constraint.namespaces` as the following:

`app/config/config.yml`:

```yaml
...
phpmentors_validator:
    constraint:
        namespaces:
            App: "AppBundle\\Validator\\Constraints\\"
...
```

### ServiceCallback constraint

The `ServiceCallback` constraint and `ServiceCallbackValidator` enable to validate a value using a method of a service registered in Symfony's service container.

```php
/**
 * @ServiceCallback(service="mydomain.specification.email_limit",method="isSatisfiedBy", message="email limit error.", errorPath="emailMax", groups={"user_check"})
 */
class User
{

```

```php
/**
 * @DI\Service("mydomain.specification.email_limit")
 */
class EmailLimit
{
    public function isSatisfiedBy($target)
    {
        return $target->getEmailsCount() > 5;  // Sometimes exceed the limit.
    }
}
```

#### Return value and validation result

* When the service method returns `false`, the validation fails.
* When any other, the validation passes.

#### Options

| Option               | Description                                                         |
| -------------------- |---------------------------------------------------------------------|
| service              | Specify service name                                                |
| method               | Specify method name to be called                                    |
| message              | (Optional) Error message                                            |
| errorPath            | (Optional) PropertyPath for which error message displayed in        |

## Source

### Browse Source Code

[Browse Source Code](https://github.com/phpmentors-jp/validator-bundle)

### Git Access

```console
git clone https://github.com/phpmentors-jp/validator-bundle.git
```

## Support

If you find a bug or have a question, or want to request a feature, create an issue or pull request for it on [Issues](https://github.com/phpmentors-jp/validator-bundle/issues).

## Copyright

Copyright (c) 2014-2016, 2018 GOTO Hidenori, KUBO Atsuhiro, and [contributors](https://github.com/phpmentors-jp/validator-bundle/wiki/Contributors), All rights reserved.

## License

[The BSD 2-Clause License](http://opensource.org/licenses/BSD-2-Clause)
