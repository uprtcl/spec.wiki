**Requirements**: no special UI framework or library is required to integrate the _Prtcl into a web application. 

1. Install the needed node_modules in your web application. Run:
```bash
$ npm install @uprtcl/cortex @uprtcl/common @uprtcl/documents
```

2. In a JS file, configure the providers for your application.

```javascript
const uprtclProvider = new UprtclHolochain({
  host: 'ws://localhost:8888',
  instance: 'test-instance'
});

const documentsProvider = new DocumentsHolochain({
  host: 'ws://localhost:8888',
  instance: 'test-instance'
});

const knownSources = new KnownSourcesHolochain({
  host: 'ws://localhost:8888',
  instance: 'test-instance'
});

const localKnownSources = new KnownSourcesDexie();
const cacheService = new CacheDexie();
```

3. In a JavaScript file, configure and load the appropriate modules.

```javascript
const uprtclModule = new UprtclModule({ source: uprtclProvider, knownSources: knownSources });

const documentsModule = new DocumentsModule({
  source: documentsProvider,
  knownSources: knownSources
});
const storeModule = new StoreModule();
const patternRegistryModule = new PatternRegistryModule();
const discoveryModule = new DiscoveryModule(cacheService, localKnownSources);
const lensesModule = new LensesModule();
const entitiesReducerModule = entitiesReduxModule();


orchestrator
  .loadModules(
    storeModule,
    entitiesReducerModule,
    patternRegistryModule,
    discoveryModule,
    lensesModule,
    uprtclModule,
    documentsModule
  )
```

4. Instantiate the `pattern-renderer` element with a newly created hash.

```html
<pattern-renderer hash="HASH"></pattern-renderer>
```