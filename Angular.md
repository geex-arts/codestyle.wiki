## Module

```typescript
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { RouterModule } from '@angular/router';
import { ScrollityModule } from 'scrollity';

import { routes } from './galleries.routes';
import { GalleriesComponent } from './components/galleries/galleries.component';
import { CoreModule } from '../core/core.module';
import { GalleryService } from './services/gallery';
import { PhotoGalleryComponent } from './components/photo-gallery/photo-gallery.component';

@NgModule({
  imports: [
    CommonModule,
    CoreModule,
    ScrollityModule,
    RouterModule.forChild(routes),
  ],
  providers: [
    GalleryService
  ],
  declarations: [
    GalleriesComponent,
    PhotoGalleryComponent
  ]
})
export class GalleriesModule {
}
```

## Component

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import * as _ from 'lodash';

import { ContactsService } from './services/contacts.service';

@Component({
  templateUrl: 'contacts.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class ContactsComponent {
  
  @Input() title: string;
  @ViewChild('element_id') selectorLeft: ElementRef;
  @ViewChildren('elements_id') images = new QueryList<ElementRef>();

  private dragging = false;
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

  get decoratedTitle() {
    return this.title.toLowerCase();
  }

  onDrag(e) {
    if (!this.dragging) {
      return;
    }

    e.preventDefault();
  }

  onDragEnd() {
    if (!this.dragging) {
      return;
    }

    this.dragging = false;
  }
}
```

## Model

```typescript

export class Gallery {
  public title: string;

  deserialize(data: Object) {
    this.title = data['title'];

    return this;
  }
}
```