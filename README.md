![](https://heatbadger.now.sh/github/readme/contributte/database/)

<p align=center>
	<a href="https://github.com/contributte/database/actions"><img src="https://badgen.net/github/checks/contributte/database/master"></a>
	<a href="https://coveralls.io/r/contributte/database"><img src="https://badgen.net/coveralls/c/github/contributte/database"></a>
	<a href="https://packagist.org/packages/contributte/database"><img src="https://badgen.net/packagist/dm/contributte/database"></a>
	<a href="https://packagist.org/packages/contributte/database"><img src="https://badgen.net/packagist/v/contributte/database"></a>
</p>
<p align=center>
	<a href="https://packagist.org/packages/contributte/database"><img src="https://badgen.net/packagist/php/contributte/database"></a>
	<a href="https://github.com/contributte/database"><img src="https://badgen.net/github/license/contributte/database"></a>
	<a href="https://bit.ly/ctteg"><img src="https://badgen.net/badge/support/gitter/cyan"></a>
	<a href="https://bit.ly/cttfo"><img src="https://badgen.net/badge/support/forum/yellow"></a>
	<a href="https://contributte.org/partners.html"><img src="https://badgen.net/badge/sponsor/donations/F96854"></a>
</p>

<p align=center>
Website 🚀 <a href="https://contributte.org">contributte.org</a> | Contact 👨🏻‍💻 <a href="https://f3l1x.io">f3l1x.io</a> | Twitter 🐦 <a href="https://twitter.com/contributte">@contributte</a>
</p>

Nested database transaction helpers for Nette Database, including savepoint-based transactions and promise-style callbacks.

## Versions

| State  | Branch | Version | PHP     |
|--------|--------|---------|---------|
| dev    | master | `^0.5`  | `>=8.2` |
| stable | master | `^0.4`  | `>=8.2` |

## Installation

To install the latest version of `contributte/database` use [Composer](https://getcomposer.org).

```bash
composer require contributte/database
```

## Resources

Inspired by these articles:

* http://www.yiiframework.com/wiki/38/how-to-use-nested-db-transactions-mysql-5-postgresql/
* http://www.kennynet.co.uk/2008/12/02/php-pdo-nested-transactions/
* https://gist.github.com/neoascetic/5269127

## Transaction

Provides nested transactions via savepoints.

**Support**

* MySQL / MySQLi
* PostgreSQL
* SQLite

### Extension Registration

As with any other extension, you need to register it.

```neon
extensions:
	ntdb: Contributte\Database\DI\TransactionExtension
```

That's all. You can now let `nette/di` autowire it to your services/presenters.

### NEON

Register it as a service in your config file.

```neon
services:
	- Contributte\Database\Transaction\Transaction
```

On multiple connections you have to specify which one to use.

```neon
services:
	- Contributte\Database\Transaction\Transaction(@nette.database.one.connection)
	# or
	- Contributte\Database\Transaction\Transaction(@nette.database.two.connection)
```

### API

* `$t->begin`
* `$t->commit`
* `$t->rollback`
* **`$t->transaction`** or **`$t->t`**
* `$t->promise`

### Begin

Starts a transaction.

```php
$t = new Transaction(new Connection(...));
$t->begin();
```

### Commit

Commits changes in a transaction.

```php
$t = new Transaction(new Connection(...));
$t->begin();
// some changes..
$t->commit();
```

### Rollback

Reverts changes in a transaction.

```php
$t = new Transaction(new Connection(...));

$t->begin();
try {
	// some changes..
	$t->commit();
} catch (Exception $e) {
	$t->rollback();
}
```

### Transaction Callback

Combines begin, commit and rollback to one method.

On success it commits changes, if an exception is thrown it rolls back changes.

```php
$t = new Transaction(new Connection(...));

$t->transaction(function() {
	// some changes..
});

// or alias

$t->t(function() {
	// some changes..
});
```

### Promise

Another approach to transactions.

```php
$t = new Transaction(new Connection(...));

$t->promise()->then(
	function() {
		// Logic.. (save/update/remove some data)
	},
	function () {
		// Success.. (after commit)
	},
	function() {
		// Failed.. (after rollback)
	}
);
```

### UnresolvedTransactionException

Logs unresolved transaction.

Idea by Ondrej Mirtes (https://ondrej.mirtes.cz/detekce-neuzavrenych-transakci).

```php
$t = new Transaction(new Connection(...));
$t->onUnresolved[] = function($exception) {
	Tracy\Debugger::log($exception);
};
```

### Repository Usage

```php
use Contributte\Database\Transaction\Transaction;

class MyRepository {

	function __construct(Connection $connection) {
		$this->transaction = new Transaction($connection);
	}

	// OR

	function __construct(Context $context) {
		$this->transaction = new Transaction($context->getConnection());
	}
}

class MyPresenter {

	public function processSomething() {
		$transaction->transaction(function() {
			// Save one..

			// Make other..

			// Delete from this..

			// Update everything..
		});
	}
}
```

## Development

See [how to contribute](https://contributte.org/contributing.html) to this package. This package is currently maintained by these authors.

<a href="https://github.com/f3l1x">
  <img width="80" height="80" src="https://avatars2.githubusercontent.com/u/538058?v=3&s=80">
</a>

-----

Consider to [support](https://contributte.org/partners.html) **contributte** development team.
Also thank you for using this package.
