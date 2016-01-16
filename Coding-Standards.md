## PHP
Jane's Walk follows the accepted standards outlined by the PHP Framework Interop Group in their [PSR guidelines](http://www.php-fig.org/psr/).

Jane's Walk is built on the [concrete5 CMS](http://concrete5.org), which includes symfony2, doctrine, zend, and composer -- all member projects of php-fig. For consistency in style (especially namespacing), it makes sense for Jane's Walk to adopt the same standards. The PSRs also are (in this writer's opinion) simpler and more modern than the more popular Pear style guide, and while perhaps not as comprehensive, are nicely written and easier to understand. It focuses more prominently on newer syntax like namespace, implements, etc.

### String Literals and Concatenation

For consistency, strings should be represented using single quotes (`'`) when meant to represent literals. The main exception is when escape characters are needed, though it's preferred to concatenate them from outside the string literal. Double quotes (and heredoc) have special behaviour for substituting variables, so using them implies "template strings". In other words, since double-quotes can substitute strings, when another developer reads double quotes they might look for variables inside, so don't use them unless there's something to find.

For double-quoted strings and heredoc, try to use curly-braces around variables. You MAY use variables without curly-braces if the implementation is trivial, but they're always a nice-to-read and should prevent future updates from accidentally breaking your templates. Curly braces must surround the `$`.

If a string is being displayed to the end user directly, use [translation functions](http://www.concrete5.org/documentation/how-tos/developers/internationalization-and-the-t-functions-family/), unless you're 100% certain that string will never need to be translated (e.g. it's a string displayed only in English-language contexts, the string is someone's name, etc.).

If `echo`ing out a string, commas `,` are an accepted alternative to concatenation `.`. Commas stream the string out directly, which can avoid building new strings in-memory. However, this should only be done to separate variables, as the PHP engine will interpret concatenated string literals as one long literal, but does not optimize for commas. e.g. `'Hello ', $name` makes sense, but `'Hello ', 'Denise'` does not; `'Hello ' . 'Denise'` is correct.

```php
<?php
$fullName = "${firstName} ${lastName}"; // Bad
$fullName = "{$firstName} {$lastName}"; // Good
$fullName = $firstName . ' ' . $lastName; // Good
?>
<h1><?= 'Hello ', $full-name, ', and welcome to Jane\'s Walk!' ?></h1><!-- Okay -->
<h1><?= t('Hello %s, and welcome to Jane\'s Walk!', $full-name) ?></h1><!-- Best -->
```

### Templating
Templating should favour ReactJS wherever possible. When templating must happen server-side, output must be sanitized (typically by `htmlspecialchars`) whenever you're returning user input.

Take a compositional approach to templating - that is, don't ever write out a whole page, then start filling it up with control-flow logic (if, else, and for loops). Instead, think about how you can break apart the complex parts of your page into simple "components" that something more complicated is "composed" of. Composition is not only an excellent approach to templating, but it eases the transition immensely should your template ever be migrated to another template (like XHP or React), or simply returned as JSON.

Heredoc syntax is a handy way to represent compositional templates, as it can be used similarly to how XHP templates are built.

[Immutable.php](http://github.com/jkoudys/immutable.php) and its ImmArray datastructure are an excellent way to compose templates, as you can use it similarly to the datastructures in Hack, or simple javascript Arrays. It also plays nicely inside of heredoc.

e.g.
```php
// A typical, but bad template in mixed PHP/html, using control logic
<h3><?= $c->getCollectionName() ?></h3>
<ul>
  <?php foreach ($items as $item) { ?>
  <li><a href="<?= $nh->getCollectionURL($item) ?>"><?= $item->getCollectionName() ?></a></li>
  <?php } unset($item); ?>
</ul>
<?php if ($rssFeed): ?>
<div><i class="fa fa-rss"></i></div>
<?php endif ?>
```
versus:
```php
$name = htmlspecialchars($c->getCollectionName());

// Compose our items
$itemList = $items->map(function($item) use ($nh) {
  $url = $nh->getCollectionURL($item);
  $name = htmlspecialchars($item->getCollectionName());

  return <<< EOT
<a href="{$url}">
  {$name}
</a>
EOT;
});

if ($rssFeed) {
  $rss = '<div><i class="fa fa-rss"></i></div>';
}

echo <<< EOT
<h3>{$name}</h3>
<ul>
  {$itemList->join('<li>', '</li>')}
</ul>
{$rss}
EOT;
```
It's hard to show in a simplified example (especially the sort of confusing, heavily branching, multiple levels of if/else control flow that happens in 1000+ line templates), but even from this composed example you can see some advantages. The variables are much safer (since the htmlspecialchars is applied), the actual page template itself is simple and minimal, and `$itemList` is now re-usable: if we wanted to use that same HTML for item lists elsewhere, it could be moved into its own file. The above could also be rewritten to render as JSON instead of HTML with minimal effort:

```php
echo json_encode([
  'name' => $c->getCollectionName(),
  'items' => $items->map(function($item) use ($nh) {
    return ['name' => $item->getCollectionName, 'url' => $nh->getCollectionURL($item)];
  }),
  'rss' => $rssFeed
]);
```
The main disadvantage is that mixed php/html will stream the output, since you're simply doing an `echo` of everything, but heredoc/json components need to be fully rendered before they're sent back. Considering the very cacheable nature of Jane's Walk pages, this will rarely apply since most pages are served from the cache already. Eventually this approach will even render the pages faster (and appear to load smoother) than streaming it back, because the whole page layout can be built in React with static JavaScript served from the CDN, and all the server will do is build some JSON.

### PHPDoc

While only a proposed standard, so we can't follow it religiously, the PSR-5 outlined here gives the rule-of-thumb approach to [PHPDoc syntax](https://github.com/phpDocumentor/fig-standards/blob/master/proposed/phpdoc.md).

### Unset / empty returns

When a return value is intended to be functionally empty or unset, a `null` value MUST be returned from the function (either explicitly or implicitly), not a `false`, `0`, `''`, etc. This is based on the requirements set in Facebook's hacklang, which specifies a type hint prefix `?` to indicate that a value is optionally null. For consistency, avoiding mixing types on returns, and potential migration to hack, `null` should always be used to indicate that something is not set.

```
function getFullName()
{
    if ($this->firstName || $this->lastName) {
        return trim($this->firstName . ' ' . $this->lastName);
    } else {
        // bad - the name isn't "untrue", it doesn't exist
        return false;
    }
}
```

### Named Parameters / Multiple Returns

Use array shorthand wherever possible for both. It's expected in PHP, and quite readable. Take care to properly PHPDoc the input array and return. Use `list` to assign return vars. If you wish to ignore certain return variables in your `list()`, follow the convention of other languages with an underscore var `$_`.

e.g.
```
/**
 * @param Array $user
 *              $user['first-name'] User's first name
 *              $user['last-name']  User's last name
 *              $user['role']       User's role
 * @return Array [full-name, title]
 */
function fullName($user)
{
    $full-name = trim($user['first-name'] . ' ' . $user['last-name']);
    $title = ($user['role'] === 'admin') ? 'Administrator' : 'Walk Leader';
    return [$full-name, $title];
}

list($name, $title) = fullName($myUser);
list($_, $title) = fullName($otherUser); // We only want to get their title.
```

## ECMAScript (JavaScript)
Also following in concrete5's footsteps, we use the [AirBNB coding standards for JavaScript](https://github.com/airbnb/javascript). I've found their style doc to be very logical; unlike PHP, many of these decisions are based on the JSPerf results for various approaches (and share my love of Array.prototype.slice), and they keep up-to-date based on browser compatibility.

For Strings longer than 80 char which are concatenated, we're already using uglifyjs for minification, which automatically changes `'foo' + 'bar'` into `'foobar'`, so there's no performance consideration here.

## ES6
ECMAScript 6 features are heavily used in conjunction with React. The follow features specifically: Destructuring, Spread, Arrow Functions, Import/Export.

### Globals

The easiest violation to make, based on this being a CMS, is the implicit global variable declaration. Scripts are often included from block PHP simply to push up json to the JanesWalk object. Make sure to explicitly set this as a property of `window`.

### Indentation

AirBNB uses a 2-space indentation; I personally prefer this, but PSR-2 uses a 4-space indent, as does jslint, so js files MAY USE a 4-space indent, though 2-spaces are preferred. Above all else, it's most important that the indentation be consistent throughout one file.

### Strict Mode

`'use strict'` shall be placed at the top of all new files. As we follow the CommonJS standard, this implies that only the file you're working on will be set to strict mode. While you may wish to add `'use 'strict'` on existing files, do not do so unless you can thoroughly test said file. Going through and automatically putting every single file in strict mode is bound to cause more harm than good.

### JSX and React

React is now being used for client-side templating. All source files must be transpiled from JSX to JS on the server-side before deploying. In order to integrate nicely with concrete5, root components of a `React.render()` shall be initialized with properties typically passed from the `window.JanesWalk` global object. Load these attributes from the router code, so that they can be referenced as a React class property, rather than referencing them directly from the global object.

e.g.
```
// Bad
var MyClass = React.createClass({
  render: function() {
    return <h1>Welcome to {window.JanesWalk.city.name}</h1>;
  }
});

// Good:
// from the router:
React.render(<MyClass city={window.JanesWalk.city} />, document.body);

// In the class definition:
var MyClass = React.createClass({
  render: function() {
    return <h1>Welcome to {this.props.city.name}!</h1>;
  }
});
```

In the above example, you'll see how this gives us a one-way data binding from the router into our class, rather than relying on a global object. The `window.JanesWalk` object exists only so that we can pass back data from a concrete5 view, but none of the React views should be aware of its existence. We may want to drop `window.JanesWalk` completely in the future, or create other views which load those data from ajax requests to service endpoints. This will all become much more important after moving to c5.7.

##Flux
Managing data flow via flux is heavily recommended as a starting point when creating multiple components for a single page to reduce complexity at the component level.

##Stateless Components
Use of stateless components has been introduced to reduce complexity of components where stateless components are generated via parents passing down properties.

## JSON

Use [Google's JSON coding style](https://google-styleguide.googlecode.com/svn/trunk/jsoncstyleguide.xml). Their style guide is good, though most of the examples seem to be fairly abstract. For more concrete examples, [schema.org](http://schema.org/Thing) is a good resource. JSON will most often be generated server-side by `json_encode()`ing PHP arrays. 

### Examples

Use camelCase for property names

```
{
  // Bad
  "first-name": "Joshua",
  "last_name": "Koudys",

  // Good
  "jobTitle": "programmer"
}
```

Links are "url"s, most objects have "name"s, objects have an `Integer` "id" if they refer to a file/page/user in concrete5 (and never if it's the top-level object, as that's a reserved property). We had previously used "uri" for links, however "url" is preferred by schema.org, and since that property is really defining something which would be applicable as a web-link (e.g. an href) "url" is a better fit.

```
{
  // Bad
  "walk": {"id": "walk-number-123", "href": "http://janeswalk.org/mywalk", "title": "My Walk"},
  // Good
  "walk": {"id": 123, "url": "http://janeswalk.org/mywalk", "name": "My Walk"}
}
```

Arrays should always be used to refer to a group organized by sequence, and objects with number properties specifically when order is not important, but the number uniquely identifies its object.

```
{
  // A route is defined by the points on the route being in order, and its
  // index has no other meaning (e.g. the 4th point doesn't remain
  // identified by 4 if moved to the end), so use an Array
  "routePoints": [{"lat": 41.123, "lng": -72.456}, {"lat": 42.345, "lng": -72.457}],

  // A country is a concrete5 page, so it's uniquely identified by its ID,
  // which has no relationship with where other country pages exist in order
  // around it, so use an Object
  "countries": {"12": {"name": "Canada"}, "54": {"name": "Japan"}, "51": {"name": "Israel"}}
}
```

## CSS / LESS

Use [Google's CSS coding style](https://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml).

For LESS, this site makes liberal use of Twitter Bootstrap, but we have worked very hard to avoid all that backwards layout-inside-your-semantic-HTML type of enormous class-lists that grid layouts often encourage. The only acceptable use of Bootstrap classes defining layout is if they're inserted by a javascript function. PHP-generated HTML must never include these.

### Examples

Instead of:

```
<ul id="reviews">
  <li class="col-md-4">This walk was great!</div>
</ul>
```

Use a LESS mixin:

```
<ul id="reviews">
  <li>This walk was great!</li>
</ul>

#reviews {
  li {
    .make-md-column(4);
  }
}
```

It's especially useful for removing absurdly redundant, meaningless semantics that just name an existing element, e.g. `.nav` or `.table` classes. Simply use the LESS `:extend` pseudoclass instead.

```
<section id="foo">
  <table class="table"><!-- Silly -->
  </table>
</section>

<section id="foo">
  <table><!-- Good -->
  </table>
</section>

#foo {
  table:extend(.table) {}
}
```

###Development Environment(s)
Rapid development is done with the use of Webpack-Dev-Server allowing livereload. Individual components can be created and tested outside of the concrete/PHP environment. Even styling can be live reloaded by requiring/importing style.less files into the component .jsx file. [View repository](https://github.com/r-bansal/jw-components).

### Advantages

This style is especially important, possibly the most important in this guide, since it not only makes the code much more maintainable by keeping semantics and layout separate, but improves functionality. Especially in a CMS like concrete5, it's important that blocks render HTML that can be used in many places. While block templates may be used (and they're great), templates should be used explicitly for controlling which data the block displays.

Before making use of Bootstrap LESS mixins + `:extend`s, there was some pretty ugly code that would do things like `class="col-md-<?= $fullPage ? 3 : 4 ?>"`, which is ugly, clunky, and fragile. By not putting semantics in the HTML and layout in the CSS, both layout and semantics ended up bleeding into the PHP, and even the c5 user's configuration (if they had to choose different templates based on minor layout requirements). A wise application of LESS with Bootstrap should let you, for example, drop a blog entry list into any area on any page, and have it look good without needing any extra work.

By not requiring blocks to render with different HTML for different layouts, we can also improve performance via block caching. The same block could be cached and displayed on two entirely different pages with completely different layouts, something not possible with grid-layout classes.