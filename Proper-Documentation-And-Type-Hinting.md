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
TODO

## Type Override Annotations
TODO

## Analysis Order
TODO