## Component

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';

@Component({
  templateUrl: 'contacts.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class ContactsComponent {
  
  @Input() title: string;
  @ViewChild('element_id') selectorLeft: ElementRef;
  @ViewChildren('elements_id') images = new QueryList<ElementRef>();

  private mouseMoveListener;
  private mouseUpListener;

  constructor(private zone: NgZone,
              private changeDetector: ChangeDetectorRef) { }

  ngOnInit(): void {
    this.mouseMoveListener = e => this.onDrag(e);
    this.mouseUpListener = () => this.onDragEnd();

    this.zone.runOutsideAngular(() => {
      window.addEventListener('mousemove', this.mouseMoveListener);
      window.addEventListener('mouseup', this.mouseUpListener);
    });
  }
}
```