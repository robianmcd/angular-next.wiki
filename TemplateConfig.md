TemplateConfig is used to store information about the template for a [[@Component|@Component]].

### Example

```Javascript
import {TemplateConfig} from 'core/core.js';
import {MyChildComp} from 'somewhere.js';

var remoteTemplate = new TemplateConfig({
    url: 'path/to/myComp.html',
    directives: [MyChildComp]
}
```

```Javascript
import {TemplateConfig} from 'core/core.js';
import {MyDecorator} from 'somewhere.js';
import {MyComp} from 'somewhereElse.js';

var inlineTemplate = new TemplateConfig({
    inline: '<div my-decorator><my-comp></my-comp></div>',
    directives: [MyDecorator, MyComp]
}
```

### url

The url to an HTML template. You must specify or either `url` or `inline`.

### inline

A string representing a literal inline template. You must specify or either `url` or `inline`.

### directives

An array of directives that are used in the template. This allows the directives to be registered with Angular.

Angular 1.x | Angular 2.0
--- | ---
`app.directive('myComp', MyComp)` | `directives: [MyComp]`