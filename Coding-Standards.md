## PHP
Jane's Walk follows the accepted standards outlined by the PHP Framework Interop Group in their [PSR guidelines](http://www.php-fig.org/psr/).

Jane's Walk is built on the [concrete5 CMS](http://concrete5.org), which includes symfony2, doctrine, zend, and composer -- all member projects of php-fig. For consistency in style (especially namespacing), it makes sense for Jane's Walk to adopt the same standards. The PSRs also are (in this writer's opinion) simpler and more modern than the more popular Pear style guide, and while perhaps not as comprehensive are more nicely written and easier to understand. It focuses more prominently on things like namespace, use, implements, etc.

### PHPDoc

While only a proposed standard, so we can't follow it religiously, the PSR-5 outlined here gives the rule-of-thumb approach to [PHPDoc syntax](https://github.com/phpDocumentor/fig-standards/blob/master/proposed/phpdoc.md).

### Unset / empty returns

When a return value is intended to be functionally empty or unset, a `null` value MUST be returned from the function (either explicitly or implicitly), not a `false`, `0`, `''`, etc. This is based on the requirements set in Facebook's hacklang, which specifies a type hint prefix `?` to indicate that a value is optionally null. For consistency and potential migration to hack, `null` should always be used to indicate that something is not set. Any empty array/stdclass is appropriate to indicate successful lookup which simply did not retrieve any results, e.g.:

```
function getFullName()
{
    if ($this->firstName || $this->lastName) {
        return trim($this->firstName . $this->lastName);
    } else {
        // bad - the name isn't "untrue", it doesn't exist
        return false;
    }
}
```

## ECMAScript (JavaScript)
Also following in concrete5's footsteps, we use the [AirBNB coding standards for JavaScript](https://github.com/airbnb/javascript). I've found their style doc to be very logical; unlike PHP, many of these decisions are based on the JSPerf results for various approaches (and share my love of Array.prototype.slice), and they keep up-to-date based on browser compatibility.

For Strings longer than 80 char which are concatenated, we're using uglifyjs for minification already, which automatically changes `'foo' + 'bar'` into `'foobar'` already, so there's no performance consideration here.

### Globals

The easiest violation to make, based on this being a CMS, is the implicit global variable declaration. Scripts are often included from block PHP simply to push up json to the JanesWalk object. Make sure to explicitly set this as a property of `window`.

### Indentation

AirBNB uses a 2-space indentation; I personally prefer this, but PSR-2 uses a 4-space indent, as does jslint, so js files MAY USE a 4-space indent. Above all else, it's most important that the indentation be consistent throughout one file.

### Naming Conventions

We're using a simple `extend.js`'s `Class` class for declaring classes. While it may appear with object syntax, PascalCase MUST be used for declaring such classes, not camelCase as suggested. 