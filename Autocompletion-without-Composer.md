Note that the only officially supported way of managing the package is Composer, but as mentioned in [ticket #10](https://github.com/Gert-dev/php-integrator-base/issues/10), is not strictly required. In theory all you need is a script that is capable of loading (`require`-ing or `include`-ing) the right files when a specific class needs to be loaded. Who or what generates this file does not matter, as for php-integrator, all that is required is that the class be available so it can be inspected using `Reflection`.

If you have another dependency management system or a custom autoloading script, feeding that into the configuration of the package *should* work. It should even be possible to not use autoloading at all, as long as you ensure that your classes can be made available to the package, for example:

```php
// In main.php
<?php

class Test
{
     public function test()
     {
        $this-> // Autocompletion here works.
     }
}

return 0;
```

```php
// In autoload.php
<?php

// This file will be included by the package, because the file is now included, it no
// longer needs to autoload 'Test' and can fetch information about it.
require_once 'main.php';
```