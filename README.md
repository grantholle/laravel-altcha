# Laravel Altcha

[![Latest Version on Packagist](https://img.shields.io/packagist/v/grantholle/laravel-altcha.svg?style=flat-square)](https://packagist.org/packages/grantholle/laravel-altcha)
[![GitHub Tests Action Status](https://img.shields.io/github/actions/workflow/status/grantholle/laravel-altcha/run-tests.yml?branch=main&label=tests&style=flat-square)](https://github.com/grantholle/laravel-altcha/actions?query=workflow%3Arun-tests+branch%3Amain)
[![GitHub Code Style Action Status](https://img.shields.io/github/actions/workflow/status/grantholle/laravel-altcha/fix-php-code-style-issues.yml?branch=main&label=code%20style&style=flat-square)](https://github.com/grantholle/laravel-altcha/actions?query=workflow%3A"Fix+PHP+code+style+issues"+branch%3Amain)
[![Total Downloads](https://img.shields.io/packagist/dt/grantholle/laravel-altcha.svg?style=flat-square)](https://packagist.org/packages/grantholle/laravel-altcha)

This is a Laravel implementation for the server-side of [Altcha](https://altcha.org/), a proof-of-work captcha that does not require any third-party service.

## Installation

You can install the package via composer:

```bash
composer require grantholle/laravel-altcha
```

Optionally, publish the config file with:

```bash
php artisan vendor:publish --tag="altcha-config"
```

## Usage

In `.env` (or published config file), set the following variables:

```dotenv
# Required, sort of like a password
ALTCHA_HMAC_KEY=
# Optional, defaults to SHA-256. Can be SHA-1 or SHA-512
# ALTCHA_ALGORITHM="SHA-256"
# Optional, reject a solution that was already used once. Use a cache store shared by
# all app servers with an atomic add (redis, memcached, database, dynamodb).
# Without ALTCHA_EXPIRES a used solution is remembered for a year, so set both
# ALTCHA_SINGLE_USE=true
```

### Upgrading to altcha-org/altcha v2

The package now requires `altcha-org/altcha` v2 and keeps the same challenge protocol through its `V1` namespace, so existing widgets keep working. If you published `config/altcha.php` and it references `AltchaOrg\Altcha\ChallengeOptions`, replace that with `AltchaOrg\Altcha\V1\ChallengeOptions` or a plain value such as `1_000_000`.

Out of the box, the package registers a `/altcha-challenge` endpoint to use you on your frontend. 

## Frontend

Following the [frontend integration](https://altcha.org/docs/integration/widget/), use the following snippet to get a challenge:

```html
<altcha-widget challenge="/altcha-challenge"></altcha-widget>
```

The examples here are for v3 of the `altcha` npm package. On v1 or v2, use `challengeurl` instead of `challenge`.

Implementation will be different given your frontend, but here's an example Vue component to use:

```vue
<template>
  <altcha-widget challenge="/altcha-challenge" @statechange="stateChanged"></altcha-widget>
</template>

<script setup>
import 'altcha'

const emit = defineEmits(['update:modelValue'])
const stateChanged = ev => {
  if (ev.detail.state === 'verified') {
    emit('update:modelValue', ev.detail.payload)
  }
}
</script>
```

In an Inertja.js form, you could use this component like so:

```vue
<template>
  <form @submit.prevent="form.post('/login')">
    <label for="email">Email</label>
    <input type="email" name="email" v-model="form.email">
    
    <label for="password">Password</label>
    <input type="password" name="password" v-model="form.password">
    
    <Altcha v-model="form.token" />
    
    <button type="submit">Submit</button>
  </form>
</template>

<script setup>
import { useForm } from '@inertiajs/inertia-vue3'
// This is the component we made above
import Altcha from '@/components/forms/Altcha.vue'

const form = useForm({
  email: null,
  password: null,
  token: null,
})
</script>
```

## Backend validation

To validate the frontend-generated token/payload, there's a `ValidAltcha` rule you can use, assuming the token is passed as `token` in the request:

```php
use GrantHolle\Altcha\Rules\ValidAltcha;

$request->validate([
    'email' => ['required', 'email'],
    'password' => ['required'],
    'token' => ['required', new ValidAltcha],
]);
```

# Bypass validation in tests

To successfully test routes protected by Altcha you can optionally set a `testing_bypass` value in `config/altcha.php`, or dynmaclly set it in applicable tests. For example a typical setup might be:

```xml
<!-- phpunit.xml -->

<!-- (optionally set a value for all tests) -->
<env name="ALTCHA_TESTING_BYPASS" value="valid"/>
```

```php
// tests/demoTest.php

it('validates Altcha challenge', function() {
  
    // a "valid" value passes
    $this->post('store-something', [
      'altcha' => config('altcha.testing_bypass')
    ])->assertSessionHasNoErrors();
    
    // but an "invalid" value fails
    $this->post('store-something', [
        'altcha' => 'not valid'
    ])->assertSessionHasErrors('altcha');
    
    // or dynamically set a value for specific tests
    config(['altcha.testing_bypass' => null]);
    
    // still fails because we removed the bypass
    $this->post('store-something', [
        'altcha' => 'valid'
    ])->assertSessionHasErrors('altcha');

});
```

## Testing

```bash
composer test
```

## Changelog

Please see [CHANGELOG](CHANGELOG.md) for more information on what has changed recently.

## Contributing

Please see [CONTRIBUTING](CONTRIBUTING.md) for details.

## Security Vulnerabilities

Please review [our security policy](../../security/policy) on how to report security vulnerabilities.

## Credits

- [Grant Holle](https://github.com/grantholle)
- [All Contributors](../../contributors)

## License

The MIT License (MIT). Please see [License File](LICENSE.md) for more information.
