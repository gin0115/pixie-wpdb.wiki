
# Pixie WPDB
*A port of the Pixie Query Builder for WordPress/WPDB*

[![GitHub issues](https://img.shields.io/github/release/gin0115/pixie-wpdb)](https://github.com/gin0115/pixie-wpdb/releases)
[![codecov](https://codecov.io/gh/gin0115/pixie-wpdb/branch/master/graph/badge.svg?token=4yEceIaSFP)](https://codecov.io/gh/gin0115/pixie-wpdb)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/gin0115/pixie-wpdb/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/gin0115/pixie-wpdb/?branch=master)
[![GitHub issues](https://img.shields.io/github/issues/gin0115/pixie-wpdb)](https://github.com/gin0115/pixie-wpdb/issues)
[![Open Source Love](https://badges.frapsoft.com/os/mit/mit.svg?v=102)]()
![](https://github.com/gin0115/pixie-wpdb/workflows/GitHub_CI/badge.svg " ")

A lightweight, expressive, query builder for WordPRess it can also be referred as a Database Abstraction Layer. Pixie WPDB supports WPDB ONLY and it takes care of query sanitization, table prefixing and many other things with a unified API.

> **Pixie WPDB** is an adaption of `pixie` originally written by [usmanhalalit](https://github.com/usmanhalalit). [Pixie](https://github.com/usmanhalalit/pixie) is no longer under active development.

## Features

* Fluent API
* Nested Queries
* Multiple Connections
* Sub Queries
* JSON Support
* Model Hydration
* Custom Alias Facade
* Raw SQL Expressions
* Value Type Binding

```php
$thing = QB::table('someTable')->where('something','=', 'something else')->first();
```

## Install

### Perquisites

* WordPress 5.7+
* PHP 7.1+
* MySql 5.7+ or MariaDB 10.2
* Composer (optional)

### Using [Composer](http://getcomposer.org/doc/00-intro.md#installation-nix)

The easiest way to include Pixie in your project is to use [composer](http://getcomposer.org/doc/00-intro.md#installation-nix). 

```bash
composer require gin0115/pixie-wpdb
```

### Static Loader

If you are planning to just inlcude Pixie direct in your plugin, you can extract the `src` directory and add this to your `functions.php` or similar.

```php 
require_once '/path/to/src/loader.php';
```
> Each class is checked if already loaded, to avoid conflicts if used on multiple plugins.

## Setup

If you are only planning on having a single connection, you will only need to configure the connection once. 

```php
# Basic setup

global $wpdb;

$config = [Connection::PREFIX => 'gin0115_'];

new Connection( $wpdb, $config, 'Gin0115\\DB' );
```
This would then give access to an instance of the QueryBuilder using this connection, via the alias defined `Gin0115\DB`
```php
$foos = Gin0115\DB::table('foo')->where('column', 'red')->get();

// Query "SELECT * FROM gin0115_foo WHERE column = 'red';"
```