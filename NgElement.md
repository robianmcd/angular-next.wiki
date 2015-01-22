NgElement can be injected into a [[@Component|@Component]] or [[@Decorator|@Decorator]] constructor. It contains a reference to the raw DOM element for the directive.

### Example

```Javascript
import {Component, TemplateConfig, NgElement} from 'core/core.js';

@Component({
    selector: 'my-comp',
    template: new TemplateConfig({
        inline: '<div>hello</div>'
    })
})
class MyComp {
    constructor(element: NgElement) {
        //Outputs 'hello'
        console.log(element.domElement.textContent);
    }
}
```