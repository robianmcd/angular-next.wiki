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

See [[@Component|@Component#selector]]