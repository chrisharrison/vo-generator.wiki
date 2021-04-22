Value objects can be enriched with PHP traits.

Create a folder in the root of your project called `enrichments`. You can configure the location of your enrichments folder using a [[configuration file|Configuration]].

Place PHP traits within your enrichments folder. Then use PHP 8 attributes to link them to your value objects. For example, if you had a value object called `MyValueObject` you can enrich is like this:

```
<?php

declare(strict_types=1);

namespace MyProject\Enrichments;

use ChrisHarrison\VoGenerator\Attributes\Enriches;

#[Enriches('MyValueObject')]
trait MyValueObjectEnrichment
{
    public function full(): string
    {
        return "{$this->root()->toNative()}/{$this->name()->toNative()}";
    }
}
```

When you regenerate your value objects (`vendor/bin/vogen`), the `full` method provided by the trait will be available in your `MyValueObject`.