# Proper Documentation And Type Hinting
As PHP is a dynamically typed language, it might not always be possible to know the type of an element during static analysis. For example:

```php
function foo($bar)
{
    $bar->method();
}
```

What type does `$bar` have? This may be obvious to the programmer writing the software as he may ensure that he never passes anything but an instance of, say, the `Bar` class. For the analyzer, however, the incoming variable could be of any type. Because of this, there will be no way to provide the programmer with code assistance, such as autocompletion. Writing type hints and proper documentation helps you, even during development, by letting static analysis and, as a result, code assistance kick in. As a side benefit, it is useful for colleagues as well as your maintaining self (possibly at a much later date).

## Type Hinting
Type hinting is the simplest way of indicating the type of elements:

```php
function foo(Bar $bar): Iterator
{
    $bar->method();
}

$someIterator = foo($someBar);
```

It is also, conveniently, entirely natively built-in to PHP and provides native type checking. In fact, there are seemingly few reasons not to use it all the time. In doing so, the analyzer can now successfully determine that `$bar` is of type `Bar` and autocompletion after `$bar->` can be provided as well as other useful functionalities, such as linting if the method actually exists or call tips.

Similarly to function and method parameter type hints, since PHP 7 you can also type hint return types. These are also supported and you will notice that `$someIterator` is correctly identified as being of type `Iterator`.

## Docblocks
Docblocks are another way of specifying the types of function or method parameters. Even with the advent of PHP's type hinting, they haven't been made superfluous as sometimes parameters can have multiple types that can't otherwise be documented natively:

```php
/**
 * @param Bar $bar
 *
 * @return Iterator
 */
function foo($bar)
{
    $bar->method();
}

$someIterator = foo($someBar);
```

This code will have the exact same result as using type hinting (at least for the analyzer).

Unfortunately, there currently is no standard for writing docblocks in PHP. There are only a couple of implementations and a draft specification from PHP-FIG. php-integrator follows a combination of [PSR-5](https://github.com/php-fig/fig-standards/pull/169) and [phpDocumentor](https://phpdoc.org/). To be more precise, the latter is almost entirely supported, but some items that are deprecated or changed (for the better) by PSR-5 follow the former.

## Type Override Annotations
A final way to indicate types is to use local type override annotations. These are part of the code and allow specifying or overriding the type of elements:

```php
function foo($bar)
{
    /** @var Bar $bar */
    $bar->method();
}

/** @var Iterator $someIterator */
$someIterator = foo($someBar);
```

The example posted above, however, *is not a very good example*. Type override annotations are aggressive and should only be used in situations where it is impossible for the analyzer to determine the correct type or to override the default detection. A concrete example:

```php 
/** @var FooService $fooService */
$fooService = $serviceLocator->get('foo');
```

Here, the `get` method from the service locator will usually return something like an `object` or `mixed` type. This is because the return type depends on the service it is fetching. In such a situation, you can tell the analyzer to ignore the return type and use the specified one instead.

Note that the syntax for these annotations is exactly the same as the syntax for the `@var` tag used for property docblocks. This is the same syntax used by IDE's such as PHPStorm and is consistent with docblocks. 

Here, php-integrator also has basic support for the reverse syntax `/** @var $someIterator Iterator */` used by some IDE's, but it is discouraged as it is inconsistent with the original docblock syntax and mixing different styles prevents other developers from using the tools they like.

## Analysis Order
What happens when all of these are specified at the same time? All items are processed and examined, but they have different priority levels. From most important to least important:

1. Type override annotations (local)
2. Docblock parameters
3. Type hints from parameters

The reason that doblock parameters take precedence over type hints is because they can be more specific. A good example is an array of `DateTime` objects:

```php
/**
 * @param DateTime[] $foo
 */
function foo(array $foo)
{

}
```

This way, you have all the benefits of type checking from PHP's type hinting but can still narrow down the type. Finally, type hints are used as a fall back if the type can't be determined from any other expression.