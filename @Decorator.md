### Example

```JavaScript
import {Decorator, NgElement} from 'core/core.js';

@Decorator({
    selector: '[myDec]'
})
class MyDec {
    constructor(element: NgElement) {
        element.domElement.style.color = '#0099ff';
    }
}
```

```HTML
<div my-dec></div>
```

### selector
(required)

See [[@Component#selector|@Component#selector]]

### bind 
(optional)

See [[@Component#bind|@Component#bind]]

### observe
(optional)

See [[@Component#observe|@Component#observe]]

### controllerAs
(optional. defaults to `'ctrl'`)

See [[@Component#controllerAs|@Component#controllerAs]]